<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[← Previous: Full Initialization Sequence](06-full-initialization.md) | [Index](README.md#reading-order-and-contents) | [Next: Mailbox & Streaming Protocol →](08-mailbox-and-streaming.md)

# PHY training behavior

## Scope and confidence

This document describes the behavioral model required to understand and replace LPDDR5 PHY training: what is swept, what depends on what, how centers and margins are represented, and how success should be decided.

The stage names, message-block controls, output units, and selected diagnostics are observed interface facts. The detailed candidate ordering, exact pass/fail statistics, internal retry decisions, and numeric acceptance thresholds of the reference firmware are **not fully known**. Statements about a general sweep/center algorithm are a functional model, not a promise that every reference stage uses the same implementation.

Training runs on the PHY PMU. The host supplies a validated message block and initial PHY state, then services the mailbox without accessing training CSRs.

## Training domain

Training is constrained by:

- enabled P-state and data rate (`Pstate`, `DRAMFreq`, `PllBypassEn`, `DfiFreqRatio`);
- channel/rank population (`CsPresentChA/B`), device organization (`X8Mode`), and DQ counts (`EnabledDQsChA/B`);
- initial mode-register values and electrical overrides;
- enabled stages (`SequenceCtrl`) and CA/CS options (`CATrainOpt`);
- per-point comparison count (`BitTimeControl`);
- pattern selection, VREF ranges/steps, delay-scan shifts, and 2D optimization controls;
- initial calibrated state supplied by the pre-training tables.

DQ-related work is per channel, rank, byte/lane, and potentially bit. CA/CS work is per command group/channel/rank. Absent ranks and disabled DQs must not contribute results or failures.

The main adjustable dimensions are:

| Dimension | Typical target | Result units |
|---|---|---|
| Write-clock/write-data timing | PHY transmit path and DRAM sampling | PHY delay taps |
| Read-gate/read-DQS timing | PHY receive sampling | PHY delay taps |
| RX voltage reference | PHY receiver | PHY DAC codes/steps |
| TX/device voltage reference | DRAM receiver | DRAM DAC codes/steps |
| Duty cycle | DRAM, PHY RX, or PHY TX | DCA codes |
| DRAM transmit equalization | DRAM transmitter | DFE fields/coefficients |
| Command/address and CS timing | CA/CS groups | PHY delay taps and MR values |
| Maximum read latency | DFI read path | DFI clocks |

Tap-to-time and DAC-code-to-voltage conversions are PHY/DRAM-specific and are not established by this specification.

## Dependency model and execution order

In full training, the PMU firmware dispatches enabled stages in bit-aligned passes with conditional retraining and 2D refinement loops:

1. **Device/PHY initialization (`SequenceCtrl[0]`, `0x0001`)** establishes reset, clocking, basic MR state, and a working command interface. All later stages depend on it. If `SequenceCtrl[12]` (`LPCA`, `0x1000`) is set, CA/CS group `0x03` configuration runs inside the `DevInit` tail before final mode-register updates.
2. **Write leveling (`SequenceCtrl[1]`, `0x0002`)** sweeps per-(dbyte, rank) transmit timing in lane broadcast to align WCK/CK.
3. **Read gate / receive enable (`SequenceCtrl[2]`, `0x0004`)** finds the read-data capture gate window and commits per-rank/per-lane gate delays.
4. **Read DQS 1D (`SequenceCtrl[3]`, `0x0008`)** refines 1D read timing (`CSR[0x01<r><l>4e/4f]`). (Note: `SequenceCtrl = 0x0008` is `RdDQS` alone; `0x0009` enables `DevInit + RdDQS`.)
5. **DRAM DCA (`SequenceCtrl[6]`, `0x0040`), PHY Read DCA (`SequenceCtrl[7]`, `0x0080`), and DRAM TX DFE (`SequenceCtrl[10]`, `0x0400`)** run sequentially. Unless suppressed by `DisableTrainingLoop` (`byte[0x80000102]`: bit 0 suppresses post-DCA retraining; bit 1 clears `CSR[0x01f009]` / post-bit-7 `RdDQS` coupling; bit 3 skips the secondary retraining pass), each completed DCA stage triggers a fixed one-shot retraining pass of earlier read/leveling stages. There is **no** dynamic retry counter in the PMU firmware—each enabled stage mode executes a fixed pass schedule, and `DisableTrainingLoop` acts purely as a stage-skip bitmask.
6. **Write DQ 1D (`SequenceCtrl[4]`, `0x0010`) and PHY Write DCA (`SequenceCtrl[8]`, `0x0100`)** refine write DQ eyes and transmit duty cycle; `DisableTrainingLoop` bit `2` controls post-bit-8 `WrDq` retraining. When `SequenceCtrl[4] == 0` and `SequenceCtrl != 1`, a non-sweeping fallback derives default `WrDq` delays from the `WrLvl` result (`+0x20`).
7. **2D refinement (`WrDq 2D` under `SequenceCtrl[4]`, then `RdDQS 2D` under `SequenceCtrl[3]`)** executes two-pass 2D delay/VREF optimization (unless disabled by `Disable2D`), selecting optimal `(Y_opt, X_opt)` centers (inscribed-diamond margin optimizer when `Train2DMisc[10] == 0`, or weighted centroid when `Train2DMisc[10] == 1`) and accumulating minimum vertical/horizontal margins.
8. **Maximum read latency (`SequenceCtrl[9]`, `0x0200`)** measures and sets the DFI read latency path (`DFIMRLMargin` safety increment).

Consequently, a simple one-pass dependency graph is not a complete execution trace: DCA/DFE stages revisit earlier timing stages once per enabled dependency unless skipped via `DisableTrainingLoop`, while any outer retry policy on training failure belongs to the host loader rather than the PMU firmware.

### Measured per-stage execution time and CSR footprint (`SequenceCtrl` sweep)

Sweeping `SequenceCtrl` bit by bit on the reference 6400 MT/s dual-rank x16 platform reveals the exact execution duration and CSR write footprint of each stage (relative to a `SequenceCtrl = 0x0000` baseline):

| `SequenceCtrl` | Enabled stages | Duration (ms) | Incremental `phypara` entries changed vs. `0x0000` | Primary CSR / message-block effects |
|---|---|---:|---:|---|
| `0x0000` | None (PMU framework only) | 8 | 0 (baseline) | Enters and exits cleanly without touching `0x02xxxx` calibration CSRs |
| `0x0001` | `DevInit` | 15 | 68 (507 total CSR write ops) | Executes 6-phase PHY/DRAM initialization (507 CSR writes across groups `0x00`–`0x09`), calibrates group `0x02` master clock period (`0x02000a`, `0x020017`, `0x020012`, `0x020186`, `0x020187`, `0x020011`), reads back `QBPll*` (`0x80000130`–`0x8000013c`), masks `0x09080b`/`0x09080c` (`& 0xff9f` → `0x000f`), and transitions hardware status `0x0c0086` (`0x0003`) |
| `0x0007` | `+ WrLvl + RxEn` | 28 | 165 | Writes per-lane write-leveling and receive-enable coarse/fine CSRs (`0x01000c/0d = 0x009a/0x009b`, `0x010026 = 0x00ba`, etc.) |
| `0x000f` | `+ RdDQS` | 3,567 | 559 | **63% of total runtime (~3.54 s):** trains `CSR[0x4e]` and `CSR[0x4f]` across all 36 lanes (`4 dbytes × 9 lanes`) and populates `RxClkDly_Margin` / `VrefDac_Margin` |
| `0x001f` | `+ WrDq` | 4,413 | 598 | **~846 ms:** trains write DQ eye delays (`0x01<d><l>10..13`, `0x01<d><l>be`) and populates `TxDqDly_Margin`, `DeviceVref_Margin`, and trained `MR14`/`MR15` |
| `0x005f` | `+ DRAM DCA` | 5,611 | 484 | **~1.20 s:** adjusts per-bit transmit delays (`0x01<d><l>68..6f` shifted by ~+4 taps) and updates `MR30` |
| `0x025f` | `+ MxRdLat` | 5,613 | 503 | **~2 ms:** updates DFI maximum read latency CSRs (`0x070011`, `0x070060..63`) and `0x090813` |
| `0x125f` | `+ LPCA` (default reference mask) | 5,624 | 587 | **~11 ms:** trains CA VREF (`MR12`) and LP5 CS timing (`0x030001 = 0x0004`); leaves `CSR[0x01<d>062..65]` at resting `0x0366` |
| `0x12df` | `+ PHY RdDCA` (`bit 7 = 1`) | 6,935 | — | **~1.31 s** (`6,924 ms` at `0x10df` without `MxRdLat`): calibrates the 16 per-dbyte/per-rank read duty-cycle CSRs `CSR[0x01<d>0<0x62+r>]` and `CSR[0x01<d>0<0x64+r>]` (`d = 0..3`, `r = 0..1`) from resting `0x0366` to `0x0339`–`0x0393` |

Note that running `SequenceCtrl = 0x0009` (`DevInit + RdDQS` only) completes in ~3.55 s and produces `CSR[0x4e]`/`CSR[0x4f]` values within 1–2 taps of a full `0x125f` run because `1D RdDQS` uses `RDC` (reading DRAM `MR31`–`MR34` without DRAM writes); however, neither the host pre-training tables nor `DevInit`/`LPCA` populate nominal write-leveling or receive-enable values (`0x01<d>00c/00d`, `0x01<d>015/016`, `0x01<d>020/21`, `0x01<d>02a/2b`, `0x01<d><l>26..29` all reset to `0` and remain `0` until their respective stage runs), so `0x0009` alone is insufficient for cold DRAM writes or dual-rank memory tests.

### `DevInit` master clock-period calibration (`0x02xxxx`)

Before invoking the master clock-period calibration routine during `DevInit` (`SequenceCtrl[0]`), four hardware preconditions must hold:

1. **DPLL locked and DFI clock running** (configured by the host before releasing the PMU);
2. **Pre-`DevInit` PMU startup, hardware IP version decode (`CSR[0x0c00ee]`), signature canary, and pre-reset CSR setup**: Before Phase 1 begins, top-level PMU startup initializes `CSR[0x020090] = 1` (`ARC 0x90040120`), decodes the hardware PHY IP version from `CSR[0x0c00ee]` (`ARC 0x901801dc`) into `phy_ver` (`8`–`10` on K3 hardware), verifies the 32-bit PHY signature canary `0x00f26745` at 16-bit registers `CSR[0x09002e]`/`0x09002f` against the expected words `0x6745` and `0x00f2`, computes `num_channels = 2`, `num_slices = 4`, sets `init_scale_en = 1`, `freq_mult = (DRAMFreq + DfiFreqRatio * 220 - 1) / (DfiFreqRatio * 220)` (`8` at 6400 MT/s with `DfiFreqRatio = 4`), and active slice bounds `slice_first/last_{A,B}`, and at the start of Phase 3 writes `CSR[0x02006e] = 0x0001`, `CSR[0x070060] = 0x0000`, and `CSR[0x070011] = 0x0000`;
3. **PHY block-enable, clock-shift setup, DQ block reset, DRAM/PLL reset (`400 µs` stabilization wait), and per-rank DQ calibration (`Step 3.6`) completed** (`CSR[0x0200a2]` and `CSR[0x0200f8]` configured, `shift` initialized from `CSR[0x0c0080]`, and `Step 3.4`–`Step 3.6` completed; see below);
4. **`CSR[0x020011]` (`ARC 0x90040022`) bits `[6:5]` cleared during `DevInit` and restored in the global post-training epilogue**: The host pre-training table initializes `CSR[0x020011]` to **`0x006f`**. When `Quickboot == 0` (`byte[0x80000019] == 0`), at `Step 3.3` the PMU saves the original value (`0x006f`) and writes `0x006f & 0xff9f = 0x000f` to `CSR[0x020011]`. **`CSR[0x020011]` remains `0x000f` throughout every training stage** (`LPCA`, `WrLvl`, `RxEn`, `RdDQS`, `WrDq`, `MxRdLat`); 2D `WrDq` (bit 5) and 2D `RdDQS` (bit 6) test the **saved pre-training copy (`0x006f`)**, not the live register. Only in the **global post-training epilogue** (after all enabled training stages finish, also gated on `Quickboot == 0`) does the PMU restore `CSR[0x020011]` from the saved copy back to **`0x006f`** (matching all clean USB/FDL full-training captures; see [14-validation-and-current-status.md](14-validation-and-current-status.md) for why the factory SPI envelope holds `0x000f` via an earlier/quickboot snapshot without that restore active).

Once those preconditions hold, the PMU calibrates the clock period and frequency-bucket CSRs using the following sequence:

1. **3-step period-counter strobe with bit 10 falling-edge latch (`CSR[0x0200e5]` and `CSR[0x0200e3]`)**:
   - The period counters at `CSR[0x0300bf]` (`ARC 0x9006017e`) and `CSR[0x0100e0]` (`ARC 0x900201c0`) do **not** latch on a single level write. Simply writing `CSR[0x0200e3] = old_e3 | 0x0c00` without subsequently clearing bit 10 back to `0` leaves both registers at their unlatched reset/pre-training state `0x0240` (`0x0240 & 0x01ff = 0x0040`).
   - Instead, the hardware requires clearing bits `[4:0]` of `CSR[0x0200e5]` (`ARC 0x900401ca`) **before** pulsing bit 10 (`0x0400`) of `CSR[0x0200e3]` (`ARC 0x900401c6`) high and then low while bit 11 (`0x0800`) remains asserted:
     1. Read and save `old_e3 = CSR[0x0200e3]` (`ARC 0x900401c6`) and `old_e5 = CSR[0x0200e5]` (`ARC 0x900401ca`). Neither `0x0200e3` nor `0x0200e5` is in `phypara`, and both are restored in step 4 so their net change is zero.
     2. Write `CSR[0x0200e5] = old_e5 & ~0x001f` (`old_e5 & 0xffe0`, clearing bits `[4:0]`).
     3. Write `CSR[0x0200e3] = old_e3 | 0x0800` (assert bit 11 = counter enable, with bit 10 = `0`).
     4. Write `CSR[0x0200e3] = old_e3 | 0x0c00` (assert bit 10 = `1` while keeping bit 11 = `1`).
2. **Short measurement delay (`delay_dfi_clks(10)`) and falling-edge latch**:
   - Invoke the direct DFI-clock delay helper `delay_dfi_clks(10)` (`n = 0x0a`).
   - **Zero-RTC-wait scaled delay behavior:** `delay_dfi_clks(n)` uses a 1-bit `shift` initialized during Phase 2 from `CSR[0x0c0080]` (`UCCLK_HCLK_ENABLES`, `ARC 0x90180100`) as `shift = 1 & ~(CSR[0x0c0080] >> 2)` (`shift = 1` when `0x0c0080 == 3`, or `shift = 0` when `0x0c0080 == 7`), and computes `rtc_ticks = (n + 1) >> shift`. Only when `rtc_ticks >= 0x10` (`16`) does the helper poll the 64-bit hardware RTC (`AUX 0x103`–`0x105`). When `rtc_ticks < 16` (for `n = 10`, `rtc_ticks` is `5` or `11`), it performs **one 16-bit dummy read of `CSR[0x020024]` (`ARC 0x90040048`) and returns immediately** without touching the RTC.
   - Immediately after `delay_dfi_clks(10)`, write **`CSR[0x0200e3] = old_e3 | 0x0800`** (clearing bit 10 back to `0` while keeping bit 11 = `1`). **This `1 -> 0` falling edge on bit 10 synchronously latches the period counters.**
3. **Read 9-bit period counters and program `CSR[0x02000a + pstate]` and `CSR[0x020017 + pstate]`**:
   - Read CA period counter `T_ca = CSR[0x0300bf] & 0x01ff` (`ARC 0x9006017e`) and write `T_ca` to `CSR[0x02000a + pstate]` (`ARC 0x90040014 + 2 * pstate`).
   - Read DQ period counter `T_dq = CSR[0x0100e0] & 0x01ff` (`ARC 0x900201c0`) and write `T_dq` to `CSR[0x020017 + pstate]` (`ARC 0x9004002e + 2 * pstate`).
   - **Reference values, bit 9 (`0x0200`), and saturation (`0x17ff` / `0x01ff`) interpretation:** The host pre-training table initializes `CSR[0x02000a]`, `CSR[0x020017]`, and `CSR[0x020187]` to `0x0040`. Because the PMU masks `0x0300bf` and `0x0100e0` with `& 0x01ff` (9 bits), upper status bits (`0x0200`, `0x1000`, `0x0400`) are discarded:
     - Reading raw **`0x0240`** (`0x0240 & 0x01ff = 0x0040`) indicates the counter **never latched** (missing bit 10 falling edge on `CSR[0x0200e3]`).
     - Reading raw **`0x17ff`** (`0x17ff & 0x01ff = 0x01ff = 511`) indicates the counter **enabled and latched**, but **saturated at full scale (`0x01ff`)** because the target clock was stopped or unstable during measurement (for example, when the pre-reset CSR setup was skipped, the `400 µs` PLL stabilization wait in `Step 3.5.12` was shortened to `12.5 µs` because `32×` `min_clks` scaling (`init_scale_en`, `freq_mult`) was not enabled, or `Step 3.6` was omitted).
     - On the reference 6400 MT/s board, when the PHY PLL and `Step 3.5`–`3.6` complete normally, `CSR[0x02000a]` latches **`0x0082`** (`130`, or **`0x0086`** = `134` in a `SequenceCtrl = 0x0001` `DevInit`-only capture), whereas `CSR[0x020017]` remains **`0x0040`** (`pre-unchanged`).
4. **Restore counter control registers**:
   - Write `CSR[0x0200e3] = old_e3` and `CSR[0x0200e5] = old_e5`.
5. **Compute frequency buckets from `DRAMFreq` and `DfiFreqRatio` and program `CSR[0x020012]`, `CSR[0x020186]`, `CSR[0x020187]`, and per-rank `CSR[0x01<r>0d9]`**:
   - The frequency-bucket fields in `CSR[0x020012]` (`ARC 0x90040024`) and `CSR[0x020186]` (`ARC 0x9004030c`) are **deterministic functions of the message-block fields `DRAMFreq` (`0x80000006`, 16-bit) and `DfiFreqRatio` (`0x80000008`, 8-bit)**—they do **not** depend on the live counter `T_ca`.
   - Specifically, the PMU computes two scaled frequency values `f_lo` and `f_hi` using unsigned integer division (`divu`):
     ```text
     f    = DRAMFreq / DfiFreqRatio
     f_lo = (DfiFreqRatio == 2) ? (2 * f) : f
     f_hi = f * 6
     ```
   - Both `f_lo` and `f_hi` are classified against the five strict `>` thresholds (`331` = `0x014b`, `531` = `0x0213`, `799` = `0x031f`, `1799` = `0x0707`, `2199` = `0x0897`):
     - `f_lo` determines `coarse` (bits `[7:4]` of `0x020012`) and `fine_lo` (bits `[3:0]` of `0x020012`);
     - `f_hi` determines `bucket3` (bits `[15:12]` of `0x020012` and bits `[7:4]` of `0x020186`) and `fine_hi` (bits `[11:8]` of `0x020012` and bits `[3:0]` of `0x020186`):

     | Interval for `x` (`f_lo` or `f_hi`) | `coarse` (`x = f_lo`, bits `[7:4]`) | `fine_lo` (`x = f_lo`, bits `[3:0]`) | `bucket3` (`x = f_hi`, bits `[15:12]` / `[7:4]`) | `fine_hi` (`x = f_hi`, bits `[11:8]` / `[3:0]`) |
     |---|---:|---:|---:|---:|
     | `x <= 331` (`<= 0x014b`) | `0x20` | `0` | `2` | `0` |
     | `332 <= x <= 531` (`0x014c..0x0213`) | `0x30` | `1` | `3` | `1` |
     | `532 <= x <= 799` (`0x0214..0x031f`) | `0x40` | `2` | `4` | `2` |
     | `800 <= x <= 1799` (`0x0320..0x0707`) | `0x50` | `3` | `5` | `3` |
     | `1800 <= x <= 2199` (`0x0708..0x0897`) | `0x60` | `3` | `6` | `3` |
     | `x > 2199` (`> 0x0897`) | `0x70` | `3` | `7` | `3` |

   - Assemble and write the three P-state-indexed registers (`pstate = byte[0x80000004] & 0x0f`, which is `0` on the reference profile):
     ```text
     CSR[0x020012 + pstate] = (bucket3 << 12) | (fine_hi << 8) | coarse | fine_lo   (ARC 0x90040024, pre-training 0xa1a1)
     CSR[0x020186 + pstate] = (bucket3 << 4)  | fine_hi                             (ARC 0x9004030c, pre-training 0x00a1)
     CSR[0x020187 + pstate] = CSR[0x0100d5]                                         (ARC 0x9004030e, copied unmasked from 0x900201aa)
     ```
   - Immediately after writing `CSR[0x020187 + pstate]`, loop over each active rank `r = 0 .. num_ranks - 1` (`4` ranks across ChA + ChB on the reference board) and write **`0x009c`** (`156`) to `CSR[0x01<r>0d9]` (`ARC 0x900201b2 + r * 0x2000`, which is the third `phypara` halfword `156` observed in the reference dump).
   - **Worked example at 6400 MT/s (`DRAMFreq = 6400`, `DfiFreqRatio = 4`)**:
     - `f = 6400 / 4 = 1600`;
     - `f_lo = 1600` (`800 <= 1600 <= 1799`) → `coarse = 0x50`, `fine_lo = 3`;
     - `f_hi = 1600 * 6 = 9600` (`> 2199`) → `bucket3 = 7`, `fine_hi = 3`;
     - `CSR[0x020012] = (7 << 12) | (3 << 8) | 0x50 | 3 = 0x7353` (exact match to reference `phypara` `0x7353`, updated from pre-training `0xa1a1`);
     - `CSR[0x020186] = (7 << 4) | 3 = 0x0073` (exact match to reference `phypara` `0x0073`, updated from pre-training `0x00a1`);
     - `CSR[0x020187] = CSR[0x0100d5] = 0x0041` (exact match to reference `phypara` `0x0041`, updated from pre-training `0x0040`).
   - *(Diagnostic note on `0x3221` / `0x4332` artifacts: If a custom implementation mistakenly classifies `2 * T_ca` instead of `f = DRAMFreq / DfiFreqRatio` for both `f_lo` and `f_hi`, then whenever `T_ca` hovers around `399`–`400` (`0x018f`–`0x0190`), `2 * T_ca = 798..800` straddles the single common threshold `799`, causing all four nibbles to jump by `+1` simultaneously between `0x4242` / `0x5353` or `0x3221` / `0x4332` (`0x4332 - 0x3221 = 0x1111`). Using `DRAMFreq / DfiFreqRatio` eliminates that sensitivity completely.)*

### Two-tier PMU hardware delay model (`delay_dfi_clks` vs. `delay_ps_or_clks`)

The PMU firmware implements **two** delay entry points on top of the 64-bit ARCv2 auxiliary RTC counter (`AUX 0x103`–`0x105`, clocked at **`400 MHz` = `2.5 ns/tick`**):

1. **`delay_dfi_clks(n)` — Direct DFI-clock delay**:
   - Takes `n` in **DFI clock cycles** (`800 MHz` = `1.25 ns/cycle` at 6400 MT/s with `DfiFreqRatio = 4`).
   - Uses `shift = 1 & ~(CSR[0x0c0080] >> 2)` ( which is **`1`** when `CSR[0x0c0080] == 3`, or `0` when `0x0c0080 == 7`) and computes:
     ```text
     rtc_ticks = (n + 1) >> shift
     ```
   - **Short-delay fast path (`rtc_ticks < 16`)**: Performs **one 16-bit dummy read of `CSR[0x020024]` (`ARC 0x90040048`)** and returns immediately without touching `AUX 0x103`–`0x105`.
   - **Hardware RTC polling path (`rtc_ticks >= 16`)**: Checks `AUX 0x103` (if bit 0 is `0`, writes `2` then `1` to `AUX 0x103`), reads the 64-bit start count from `AUX 0x104` (low) and `AUX 0x105` (high), and polls until **`rtc_ticks` raw 400 MHz RTC ticks** (`1` RTC tick = `2.5 ns` per scaled unit) have elapsed. There is no secondary multiplier or divisor inside `delay_dfi_clks(n)`.

2. **`delay_ps_or_clks(ps, min_clks)` — Picosecond and minimum-clock conversion wrapper**:
   - Takes a physical duration `ps` in **picoseconds** (`10^-12 s`) and a minimum cycle floor `min_clks`, converts both into DFI clock cycles, and delegates to `delay_dfi_clks(n)`:
     1. Reads `DRAMFreq` (`halfword[0x80000006]` = `6400`) and `DfiFreqRatio` (`byte[0x80000008]` = `4`), converts `ps` into CK cycles `v = (ps * DRAMFreq) / 2,000,000` (using 64-bit fixed-point reciprocal multiplication `0x431bde83 >> 51` when `ps <= 200,000`, or `((ps >> 5) * 0x0a7c5ac5 >> 39) * DRAMFreq / 20` when `ps > 200,000` to prevent 32-bit overflow), and divides by `DfiFreqRatio`:
        ```text
        dfi_clks = (v + DfiFreqRatio + 1) / DfiFreqRatio
        ```
     2. Converts `min_clks` into DFI clock cycles `c`: when `init_scale_en != 0` (set at PMU startup), `(byte[0x80000001] & 8) == 0`, and `freq_mult != 0`, it scales `min_clks` by `freq_mult * 4` (`8 * 4 = 32` at 6400 MT/s):
        ```text
        c = min_clks * freq_mult * 4     // 32 * min_clks when init_scale_en == 1
        ```
        Otherwise (if `init_scale_en == 0`), `c = min_clks + 1`.
     3. Calls `delay_dfi_clks(max(dfi_clks, c))`.

This two-tier structure explains why large integer arguments such as `130,000,000` (`130,000,000 ps = 130 µs`) and `10,000,000` (`10,000,000 ps = 10 µs`) complete in microseconds rather than hundreds of milliseconds, while `delay_ps_or_clks(0, 10000)` in `Step 3.5.12` waits `10,000 * 32 = 320,000` DFI clocks (`160,000` RTC ticks = **`400 µs`**) for PHY PLL stabilization:

| `DevInit` call site | Helper and arguments | `dfi_clks` (`n`) at 6400/4 | `rtc_ticks` (`shift = 1`) | Wall-clock duration (`400 MHz` RTC) |
|---|---|---:|---:|---:|
| Phase 1 enable wait | `delay_dfi_clks(4)` then `delay_dfi_clks(0x1f)` | `4`, `31` | `2` (dummy read), `16` | `< 10 ns`, **`40 ns`** |
| Step 3.4 DQ block reset (`Phase 4`) | `delay_ps_or_clks(130000000, 0)` (`130 ms` in ps = `130 µs`) | `104,001` | `52,001` | **`130.0 µs`** |
| Step 3.5.1 pre-PLL delay | `delay_dfi_clks(4)` | `4` | `2` (dummy read) | `< 10 ns` |
| Step 3.5.8 `0x0200e2 = 3` hold | `delay_ps_or_clks(1000000, 0)` (`1,000,000 ps`) | `801` | `401` | **`1.0 µs`** |
| Step 3.5.9 `0x0200e2 = 2` hold | `delay_ps_or_clks(500000, 0)` (`500,000 ps`) | `401` | `201` | **`0.5 µs`** |
| Step 3.5.10 `0x0200e2 = 0` hold | `delay_ps_or_clks(10000000, 0)` (`10,000,000 ps`) | `8,001` | `4,001` | **`10.0 µs`** |
| Step 3.5.11 `0x020078 = 1` reset assert | `delay_dfi_clks(6)` | `6` | `3` (dummy read) | `< 10 ns` |
| Step 3.5.12 `0x020078 = 2`, `0x0200a2 = 2` **PLL lock wait** | `delay_ps_or_clks(0, 10000)` (`init_scale_en == 1`) | `320,000` | `160,000` | **`400.0 µs`** (`12.5 µs` if `init_scale_en == 0`) |
| Step 3.5.13 `0x020078 = 0` settle | `delay_ps_or_clks(0, 0x20)` (`init_scale_en == 1`) | `1,024` | `512` | **`1.28 µs`** (`42.5 ns` if `init_scale_en == 0`) |
| Step 3.6 per-rank DQ calibration setup | `delay_dfi_clks(0x3000)` | `12,288` | `6,144` | **`15.36 µs`** |
| Step 3.7 period-counter gate window | `delay_dfi_clks(10)` | `10` | `5` (dummy read) | `< 10 ns` |
| Step 6.2 `tINIT3` before `0x020060 = 3` (`byte[0x80000001] & 2` set / clear) | `delay_ps_or_clks(2000000, 0)` / `(200000000, 0)` | `1,601` / `160,001` | `801` / `80,001` | **`2.0 µs`** / **`200.0 µs`** |
| Step 6.2 `tINIT4`/`tINIT5` after `0x020060 = 3` (`byte[0x80000001] & 2` set / clear) | `delay_ps_or_clks(2000000, 0)` / `(2000000000, 0)` | `1,601` / `1,600,001` | `801` / `800,001` | **`2.0 µs`** / **`2.0 ms`** |
| Step 6.2 quickboot/skip-MRW hold | `delay_ps_or_clks(2125, 4)` | `128` | `64` | **`160 ns`** |
| Step 6.2 post-ZQ `MPC` settle | `delay_ps_or_clks(30000, 0x1e)` | `960` | `480` | **`1.20 µs`** |

### Complete `DevInit` (`SequenceCtrl[0]`) hardware initialization sequence

While comparing a `SequenceCtrl = 0x0001` capture against `0x0000` shows **68 changed `phypara` entries** (50 in group `0x01`—namely `0x01<r><l>50` and `0x51` across all 36 lanes plus `0x01<r>0a3` and `0x0100d5`—along with 16 in group `0x02` and `0x09080b`/`0x09080c`), the complete `DevInit` stage actually executes **507 CSR write operations** across six ordered hardware phases (`Phase 1`: 3 writes; `Phase 2`: 3 writes; `Phase 3` + `Step 3.6` + `Step 3.7`: 77 writes; `Phase 4` / `Step 3.4`: 10 writes; `Phase 5` / `Step 3.5`: 56 writes; `Phase 6`: 218 writes; plus ~40 three-write commit strobe triads). Many of those writes target dynamic control, reset, and strobe registers outside the 69 `phypara` serialization segments.

#### Broadcast alias `0x01f0xx` (`ARC 0x9003e0xx`), configuration commit strobe triad (`0x020028`, `0x02f0a5`, `0x02f077`), and channel-commit pulse (`0x02f0a0`)

- **All-rank write broadcast (`CSR[0x01f0xx]` / `ARC 0x9003e000 + 2 * xx`)**: Within group `0x01`, rank index `0xf` (`0x01f0xx`, or `0x01f<l>xx`) is a **write-only hardware broadcast alias** that simultaneously updates all four ranks `r = 0..3` (`CSR[0x01<r>0xx]`, `ARC 0x90020000 + r * 0x2000 + 2 * xx`). Because `0x01f0xx` is write-only, the PMU always reads the current value from rank 0 (`CSR[0x0100xx]`) or rank `r` (`CSR[0x0100xx + r]`), modifies the target bitfield, and writes the result to `CSR[0x01f0xx]`.
- **Configuration commit strobe triad (`0x020028`, `0x02f0a5`, `0x02f077`)**: Whenever the PMU finishes configuring a logical initialization step or functional CSR block and needs to latch/commit the configuration into the hardware state machine, it issues this three-write strobe sequence (~40 times across `DevInit`, always at the end of a logical step—not per individual serialization segment):
  ```text
  CSR[0x020028] = 1    (ARC 0x90040050 = 1)
  CSR[0x02f0a5] = 1    (ARC 0x9005e14a = 1)
  CSR[0x02f077] = 0    (ARC 0x9005e0ee = 0)
  ```
  The write order **`0x020028` → `0x02f0a5` → `0x02f077`** is strict, with **no delay between the three consecutive stores** (any required settle `delay()` runs *after* the triad completes). Note that `CSR[0x020077]` (`ARC 0x900400ee`) is **never written directly by the PMU**; its `1 -> 0` transition observed in `phypara` is driven by the PHY hardware when `CSR[0x02f077] = 0` is strobed.
- **Channel/rank timing commit pulse (`CSR[0x02f0a0]` / `ARC 0x9005e140`)**: Whenever the PMU finishes updating per-channel/per-rank ACSM muxing or lane timing registers (called from 12 sites across `Step 6.2`, `Step 6.3`, and subsequent training stages), it pulses `CSR[0x02f0a0]`:
  ```text
  CSR[0x02f0a0] = 1    (ARC 0x9005e140 = 1)
  delay_dfi_clks(0x20)
  CSR[0x02f0a0] = 0    (ARC 0x9005e140 = 0)
  ```

#### Ordered `DevInit` phases

0. **Phase 0 — Pre-`DevInit` top-level PMU startup**:
   - Write `CSR[0x020090] = 1` (`ARC 0x90040120`).
   - Test bit 0 of **`MsgMisc` (`byte[0x80000001] & 1`)** (note that message-block offset `0x00` at `byte[0x80000000]` is `Reserved00 = 0x00`, whereas **offset `0x01` at `byte[0x80000001]` is `MsgMisc = 0x01`** on the reference profile, matching [05-message-block.md](05-message-block.md)). Because `(byte[0x80000001] & 1) != 0` (`MsgMisc[0] == 1`, `MTESTEnable`), this branch **is taken on the reference board**: write `0` to `CSR[0x03f01a]` (`ARC 0x9007e034`), `0` to `CSR[0x01f01a]` (`ARC 0x9003e034`), `0` to `CSR[0x02001a]` (`ARC 0x90040034`), `0` to `CSR[0x0200aa]` (`ARC 0x90040154`), and `3` to `CSR[0x02001a]` (`ARC 0x90040034`).
   - Issue the configuration commit strobe triad (`CSR[0x020028] = 1`, `CSR[0x02f0a5] = 1`, `CSR[0x02f077] = 0`); because `(byte[0x80000001] & 1) != 0` (`MsgMisc[0] == 1`), also pulse `CSR[0x02f052]` (`ARC 0x9005e0a4`: `1 -> delay_dfi_clks(10) -> 0`).
   - **Decode hardware PHY IP version from `CSR[0x0c00ee]` (`ARC 0x901801dc`) into `phy_ver`**: Read `CSR[0x0c00ee]` (`ARC 0x901801dc`) and `byte[0x80000002]` (`0` before `PmuRevision` is written). Because `byte[0x80000002] == 0`, decode `ver = CSR[0x0c00ee] & 0x0fff` (`0x0101..0x0105` → `2..6`, `0x0110` → `7`, `0x0200` → `8`, `0x0240` → `9`, else `10`) and keep the resulting version code `phy_ver` (**`8`–`10` on K3 hardware**) in firmware state.
   - **Verify the 32-bit PHY signature canary (`0x00f26745`)**: Because `phy_ver` is now non-zero (`8`–`10`), the PMU **always selects the 16-bit register pair `CSR[0x09002e]` and `CSR[0x09002f]` (`ARC 0x9012005c` and `0x9012005e`, at the start of `phypara` Segment 48)**—never `CSR[0x090029]`/`0x09002a` (`ARC 0x90120052`/`0x90120054`, which is a 9-bit register that truncates `0x6745` to `0x6745 & 0x01ff = 0x0145` if `phy_ver` is left at `0`). It writes `0x6745` to `CSR[0x09002e]` and `0x00f2` to `CSR[0x09002f]`, reads them back, and compares them against the expected canary words `0x6745` and `0x00f2`; if either halfword mismatches, it aborts with fatal mailbox code `0x000000ff`.
   - Write `PmuRevision = 0x2409` to message-block offset `0x80000002`.
1. **Phase 1 — PHY block enable (`CSR[0x0200a2]`, `CSR[0x0200f8]`, and `CSR[0x020060]`)**:
   - Read-modify-write `CSR[0x0200a2]` (`ARC 0x90040144`): `CSR[0x0200a2] = (CSR[0x0200a2] & 0xfffc) | 0x0001` (set clock-select bits `[1:0] = 1`, selecting the reference/bypass clock before PLL bring-up).
   - Call `delay_dfi_clks(4)` (one dummy read of `CSR[0x020024]`), then `delay_dfi_clks(0x1f)` (`16` RTC ticks = `40 ns`).
   - Write `CSR[0x0200f8] = 1` (`ARC 0x900401f0`).
   - If `Quickboot == 0` (`byte[0x80000019] == 0`) and `MsgMisc[7] == 0` (`(byte[0x80000001] & 0x80) == 0`), write `CSR[0x020060] = 2` (`ARC 0x900400c0`, pre-reset `MemResetL` state).
2. **Phase 2 — Topology counts (`num_slices`), clock-shift initialization (`shift`), and rank bounds (`slice_first/last_{A,B}`)**:
   - Compute the active channel and slice counts: `num_channels = 2` and `num_slices = 4` (`4` total dbyte slices across ChA + ChB when `CsPresentChB != 0`, or halved to `2` when `CsPresentChB == 0`), and enable pre-`tINIT` delay scaling (`init_scale_en = 1`).
   - Read `CSR[0x0c0080]` (`ARC 0x90180100`), compute `shift = 1 & ~(CSR[0x0c0080] >> 2)`, and keep `shift` in firmware state. *(Note: this single `ldh` is the **only** access to `CSR[0x0c0080]` in the entire PMU firmware; the PMU never writes `0x0c0080`. The `2 -> 3 -> 7` clock-enable sequence on `0x0c0080` is executed exclusively by the host SPL.)*
   - Issue the configuration commit strobe triad (`CSR[0x020028] = 1`, `CSR[0x02f0a5] = 1`, `CSR[0x02f077] = 0`).
   - Initialize the active lane range (`lane_first = 0`, `lane_last = 8`), the frequency-derived cycle multipliers `freq_mult = (DRAMFreq + DfiFreqRatio * 220 - 1) / (DfiFreqRatio * 220)` (`8` at 6400/4) and `4 = 4`, and the active rank index ranges `slice_first/last_{A,B}` from `EnabledDQsChA` (`byte[0x80000024]` = `16`), `EnabledDQsChB` (`byte[0x8000003f]` = `16`), `CsPresentChB` (`byte[0x80000040]` = `3`), and `num_slices` (`4`):
     ```text
     nA = (EnabledDQsChA + 7) >> 3                       // (16 + 7) >> 3 = 2 on x16
     slice_first_A = 0                                // ChA first rank = 0
     slice_last_A = nA - 1                           // ChA last rank  = 1
     if (CsPresentChB == 0) {
         slice_first_B = nA                           // 2 (empty range: start > end)
         slice_last_B = nA - 1                       // 1
     } else {
         u = num_slices >> 1                       // 4 >> 1 = 2
         slice_first_B = u                            // ChB first rank = 2
         slice_last_B = ((EnabledDQsChB + 7) >> 3) + u - 1   // ChB last rank = 3
     }
     ```
3. **Phase 3 — `QBPll*` read-back, pre-reset CSR setup, topology setup, DQ block reset (`Phase 4`), DRAM reset (`Phase 5`), per-rank DQ sweep, and master clock-period calibration**:
   - **Step 3.1 (`QBPll*` read-back and pre-reset CSR setup)**:
     - Test bit 5 of **`Pstate` (`byte[0x80000004] & 0x20`)**—not `DfiFreqRatio` (`0x80000008`). When `(byte[0x80000004] & 0x20) != 0` (`Pstate == 0x30` on the reference profile), copy the seven `QBPll*` CSRs (`CSR[0x020088]`, `0x020089`, `0x02008a`, `0x02008c`, `0x02004a`, `0x02004b`, `0x02004c`) to message-block offsets `0x80000130`–`0x8000013c` (see [05-message-block.md](05-message-block.md)).
     - Apply the three pre-reset CSR initialization writes:
       ```text
       CSR[0x02006e] = 0x0001    (ARC 0x900400dc = 1)
       CSR[0x070060] = 0x0000    (ARC 0x900e00c0 = 0)
       CSR[0x070011] = 0x0000    (ARC 0x900e0022 = 0)
       ```
   - **Step 3.2 (`CSR[0x02008b]`, `CSR[0x020072]`, `CSR[0x020073]`)**:
     - Read **`Pstate` (`byte[0x80000004]`)** and write `CSR[0x02008b]` (`ARC 0x90040116`) = `(byte[0x80000004] & 0x80) ? 0 : (byte[0x80000004] & 1)` (`0` when `Pstate == 0x30`).
     - Write `CSR[0x020072]` (`ARC 0x900400e4`) = `CsPresentChA` (`byte[0x80000025]`, `0x0003` on dual-rank).
     - Write `CSR[0x020073]` (`ARC 0x900400e6`) = `CsPresentChB` (`byte[0x80000040]`, `0x0003` on dual-rank).
   - **Step 3.3 (`CSR[0x020011]` mask and `CSR[0x01<r>0a3]` save/mask)**:
     - If `Quickboot == 0` (`byte[0x80000019] == 0`):
       1. Save `CSR[0x020011]` (`0x006f`) as `saved_020011` and write `CSR[0x020011] &= 0xff9f` (`0x000f`).
       2. Save each populated rank's `CSR[0x01<r>0a3]` (`ARC 0x90020146 + r * 0x2000`, initialized to `0x0b33` by the host pre-training table) as **`saved_0a3[r]`** (`r = 0..3`).
       3. Immediately after saving, loop across `r = 0 .. num_slices - 1` (`4` ranks) and mask `CSR[0x01<r>0a3] &= 0x000c` (keeping only bits `[3:2]`; the saved `0x0b33` values are restored from `saved_0a3[r]` in Phase 6 `Step 6.3`).
   - **Step 3.4 (Phase 4 — DQ block reset sequence on `CSR[0x020303]`..`0x020320`)**:
     1. Read and save `old_303 = CSR[0x020303]` (`ARC 0x90040606`);
     2. Write `CSR[0x020310] = 1` (`ARC 0x90040620`);
     3. Write `CSR[0x020303] = (old_303 & 0x00ef) | 0x0010` (set bit 4);
     4. Write `CSR[0x020310] = 0`;
     5. Write `CSR[0x02030d] = 1` (`ARC 0x9004061a`), then `CSR[0x02030d] = 0`;
     6. Write `CSR[0x020311] = 1` (`ARC 0x90040622`);
     7. Call **`delay_ps_or_clks(130000000, 0)`** (`130,000,000 ps = 130.0 µs`, i.e. `104,001` DFI clocks = `52,001` RTC ticks at 6400/4);
     8. Write `CSR[0x020311] = 0`;
     9. Write `CSR[0x020320] = 0` (`ARC 0x90040640`), then `CSR[0x020320] = 1`, then `CSR[0x020320] = 0`;
     10. Restore `CSR[0x020303] = old_303 & 0x00ff` (clear bit 4).
   - **Step 3.5 (Phase 5 — DRAM reset and PHY PLL/reset sequencing)**:
     - **Register roles in `Step 3.5`**: `CSR[0x0200a2]` (`ARC 0x90040144`) bits `[1:0]` select the active PHY clock mux (`0` = clock gated/off during reset transitions, `1` = reference/bypass clock, `2` = PHY PLL clock), and `CSR[0x020078]` (`ARC 0x900400f0`) controls the PHY PLL reset state (`1` = assert PLL reset while clocks are gated, `2` = release PLL reset and allow lock during the `400 µs` stabilization wait, `0` = normal operating state). The PMU **never** polls `CSR[0x0200c9]` or any other PLL lock status register; it relies exclusively on the timed wait in step 12 below.
     1. Read `old_0f = CSR[0x01000f + pstate]` (`ARC 0x9002001e`) and write `(old_0f & 0xff78) | 0x0006` to broadcast `CSR[0x01f00f + pstate]` (`ARC 0x9003e01e`).
     2. Write `CSR[0x020061] = 1` (`ARC 0x900400c2`).
     3. Branch on `PllBypassEn` (`byte[0x80000005]`):
        - **Normal PLL mode (`PllBypassEn == 0`)**:
          1. `delay_dfi_clks(4)` (dummy read of `CSR[0x020024]`);
          2. Write `CSR[0x020049] = 0x01f0` (`ARC 0x90040092 = 496`);
          3. Write `CSR[0x020061] = 0` (`ARC 0x900400c2`);
          4. Write `CSR[0x0200e1] = 0` (`ARC 0x900401c2`);
          5. Write `CSR[0x020310] = 0` (`ARC 0x90040620`);
          6. Write `CSR[0x0200e0] = 0` (`ARC 0x900401c0`);
          7. Write `CSR[0x0200c3] = 0` (`ARC 0x90040186`);
          8. Write `CSR[0x0200e2] = 3` (`ARC 0x900401c4`), then call **`delay_ps_or_clks(1000000, 0)`** (`1.0 µs` = `401` RTC ticks);
          9. Write `CSR[0x0200e2] = 2`, then call **`delay_ps_or_clks(500000, 0)`** (`0.5 µs` = `201` RTC ticks);
          10. Write `CSR[0x0200e2] = 0`, then call **`delay_ps_or_clks(10000000, 0)`** (`10.0 µs` = `4,001` RTC ticks);
          11. Write `CSR[0x020078] = 1` (`ARC 0x900400f0`), `CSR[0x020200] = 0x0033` (`ARC 0x90040400`), `CSR[0x0200a2] = 0` (`ARC 0x90040144`), then `delay_dfi_clks(6)`;
          12. Write `CSR[0x020078] = 2`, `CSR[0x0200a2] = 2`, then call **`delay_ps_or_clks(0, 10000)`** (which scales `10,000 * 8 * 4 = 320,000` DFI clocks = `160,000` RTC ticks = **`400.0 µs`** when `init_scale_en == 1`);
          13. Write `CSR[0x020078] = 0`, `CSR[0x0200a2] = 0`, `CSR[0x020200] = 0`, then call **`delay_ps_or_clks(0, 0x20)`** (`1,024` DFI clocks = `512` RTC ticks = **`1.28 µs`**);
          14. Write `CSR[0x0200f8] = 0` (`ARC 0x900401f0`) and `CSR[0x0200a2] = 2` (`ARC 0x90040144`).
        - **PLL bypass mode (`PllBypassEn != 0`)**:
          1. `delay_dfi_clks(4)`, then write `CSR[0x020061] = 0`, `CSR[0x0200e1] = 1`, `CSR[0x0200e0] = 1`, `CSR[0x020310] = 0`, `CSR[0x0200c3] = 0`, and call `delay_ps_or_clks(10000000, 0)` (`10.0 µs`);
          2. Write `CSR[0x020078] = 1`, `CSR[0x020200] = 0x0033`, `CSR[0x0200a2] = 0`, then `delay_ps_or_clks(0, 0x20)`;
          3. Write `CSR[0x020078] = 2`, `CSR[0x0200a2] = 2`, then `delay_ps_or_clks(0, 1024)`;
          4. Execute steps 13 and 14 of the normal branch (`0x020078 = 0`, `0x0200a2 = 0`, `0x020200 = 0`, `delay_ps_or_clks(0, 0x20)`, `0x0200f8 = 0`, `0x0200a2 = 2`).
   - **Step 3.6 (Per-rank DQ calibration loop when `DRAMFreq >= 1600`)**:
     - If `DRAMFreq < 1600` (`halfword[0x80000006] < 0x0640`), skip directly to Step 3.7.
     - **Important — Per-rank only (`r = 0..3`), NO lane loop (`l = 0..8`)**: `Step 3.6` iterates **exclusively over the active ranks `r`** (`slice_first_A..slice_last_A` = `0..1` on Channel A, then `slice_first_B..slice_last_B` = `2..3` on Channel B) and **never loops over lanes `l = 0..8`**. The step-capture registers `CSR[0x01<r>0d0..d5]` (`ARC 0x900201a0..0x900201aa + r * 0x2000`), the latch strobe `CSR[0x01<r>0ac]` (`ARC 0x90020158 + r * 0x2000`), the step-selection result register `CSR[0x01<r>0ad]` (`ARC 0x9002015a + r * 0x2000`), and the companion calibration copy `CSR[0x01<r>0d6]` → `CSR[0x01<r>0af]` (`ARC 0x900201ac` → `0x9002015e + r * 0x2000`) are **per-rank registers located only at sub-block `0` of each rank `r`**. If a custom implementation mistakenly adds an inner lane loop `l = 0..8` at `+ l * 0x200`, `l = 0` reads `d[0..4] = {0, 0, 0x41, 0x85, 0xca}` and selects `k = 2`, and then `l = 1..8` read unimplemented zeros (`d[0..4] = {0, 0, 0, 0, 0}`) and overwrite `CSR[0x01<r>0ad]` with the fallback `k = 5`.
     - **Three-stage `Step 3.6` register sequence**:
       1. **Broadcast setup before the rank loop**:
          - Select the rank-calibration gate register and bit mask from `phy_ver` (set to `8`–`10` from `CSR[0x0c00ee]` at startup): when `phy_ver >= 4`, the gate register offset is **`0x0057 + pstate`** (`CSR[0x01<r>057 + pstate]` at `ARC 0x900200ae + r * 0x2000` / broadcast `CSR[0x01f057 + pstate]` at `ARC 0x9003e0ae`) and `bit_mask = 1` (bit 0) (for `< 2`, offset `0x0014 + pstate` with `bit_mask = 2`; for `2..3`, offset `0x0056` with `bit_mask = 2`).
          - Write `CSR[0x01f0d9] = 0x1000` (`ARC 0x9003e1b2`).
          - Read `CSR[0x01000f + pstate]` (`ARC 0x9002001e`) and write `(CSR[0x01000f + pstate] & 0xfff8) | 0x0006` to broadcast `CSR[0x01f00f + pstate]` (`ARC 0x9003e01e`).
          - Read `CSR[0x010057 + pstate]` (`ARC 0x900200ae`) and write `CSR[0x010057 + pstate] & ~0x0001` to broadcast **`CSR[0x01f057 + pstate]` (`ARC 0x9003e0ae`)**.
          - Read `CSR[0x0100ac]` (`ARC 0x90020158`) and write `CSR[0x0100ac] & ~0x0001` to broadcast `CSR[0x01f0ac]` (`ARC 0x9003e158`).
          - Write `CSR[0x01f00f + pstate] = CSR[0x01000f + pstate] | 0x0005`, wait **`delay_dfi_clks(0x3000)`** (`12,288` DFI clocks = `6,144` RTC ticks = **`15.36 µs`**), and write `CSR[0x01f00f + pstate] = (CSR[0x01000f + pstate] & ~0x0005) | 0x0004`.
       2. **Per-rank calibration loop (`r = 0, 1` on Channel A, then `r = 2, 3` on Channel B — executed once per rank)**:
          - Read the five rank-level step capture registers **`d[0..4] = CSR[0x01<r>0d0..d4]`** (`ARC 0x900201a0..0x900201a8 + r * 0x2000`), with sentinel `d[5] = 0x03ff`.
          - Pulse **`CSR[0x01<r>0ac]`** (`ARC 0x90020158 + r * 0x2000`) bit 0 (`write old | 1` → `write old & ~1`).
          - **After** pulsing `0x01<r>0ac`, read the rank-level calibration reference **`d5 = CSR[0x01<r>0d5]`** (`ARC 0x900201aa + r * 0x2000`). Reading `d5` after the `0x01<r>0ac` pulse is why `CSR[0x0100d5]` transitions from its pre-pulse value (`0x019a`–`0x01bf` = `410`–`447`) to **`0x0041`–`0x0043` (`65`–`67`)** during `Step 3.6`, which `Step 3.7` then copies into `CSR[0x020187]`.
          - Compute the **14% acceptance tolerance** `tol = (d5 * 14) / 100` (`9` when `d5 = 0x0041..0x0043`). Across `k = 0..4` (with `d[5] = 0x03ff`), evaluate the adjacent step delta `delta_k = d[k + 1] - d[k]`: select the first `k` where `2 * d[k] >= d5` (non-zero step floor) and `|delta_k - d5| <= tol`. If no step satisfies both conditions, use the fallback value **`k = 5`**.
          - *(Worked example on the reference board: for `d[0..4] = {0x0000, 0x0000, 0x0041, 0x0085, 0x00ca}` and `d5 = 0x0041..0x0043` (`65..67`, `tol = 9`), `k = 0` and `k = 1` fail `2 * d[k] >= d5` (`d[0] = d[1] = 0`), and **`k = 2`** (`2 * 0x0041 = 130 >= 67`, `delta_2 = 0x0085 - 0x0041 = 68`, `|68 - d5| <= 9`) is selected on all four ranks `r = 0..3`.)*
          - Write the selected code `k` (`2` on the reference board, or `5` on fallback) to **`CSR[0x01<r>0ad]`** (`ARC 0x9002015a + r * 0x2000`, serialized in `phypara` Segment 0 as `CSR[0x0100ad] = 0x0002`).
          - Latch the per-rank calibration result and copy `CSR[0x01<r>0d6]` to `CSR[0x01<r>0af]`:
            1. Read and save `old_0f = CSR[0x01<r>00f + pstate]` (`0x1006`) and `old_57 = CSR[0x01<r>057 + pstate]`, then write `CSR[0x01<r>057 + pstate] = old_57 | 0x0001` (`ARC 0x900200ae + r * 0x2000`);
            2. Write `CSR[0x01<r>00f + pstate] = (old_0f & ~0x0003) | 0x0001` (`0x1005` at `ARC 0x9002001e + r * 0x2000`);
            3. Wait `delay_dfi_clks(((CSR[0x01<r>014 + pstate] << 1) & 0x01fe) * 160 + 160)`:
               - **Important — `pstate` here is the parity bank offset `pstate_bank = (Pstate & 0x80) ? 0 : ((Pstate & 1) << 20)` (`0` for even `Pstate = 0x30`), NOT the raw `Pstate` byte `0x30`**: The register read here is `CSR[0x01<r>014]` (`ARC 0x90020028 + r * 0x2000`), which the host pre-training table (`training_table_49`) initializes to **`0x3232`** across all four ranks `r = 0..3` on both controllers (adding `0x30` would erroneously read `CSR[0x01<r>044] = 0x0f0f`).
               - With `CSR[0x01<r>014] = 0x3232`, `((0x3232 << 1) & 0x01fe) = 0x0064 = 100`, giving **`100 * 160 + 160 = 16,160` DFI clocks** (`8,080` RTC ticks = `20.2 µs` when `shift = 1` at `400 MHz` RTC, or `10.1 µs` at `1600 MHz` DFI equivalent);
            4. Restore from the values read **before** item 2 (NOT a live RMW of `0x1005`): write `CSR[0x01<r>057 + pstate] = old_57 & ~0x0001` and **`CSR[0x01<r>00f + pstate] = old_0f & ~0x0001`** (**`0x1006`**, preserving bit 1);
            5. Pulse `CSR[0x01<r>0ac]` bit 0 (`write old | 1` → `write old & ~1`);
            6. Copy **`CSR[0x01<r>0d6]`** (`ARC 0x900201ac + r * 0x2000`) to **`CSR[0x01<r>0af]`** (`ARC 0x9002015e + r * 0x2000`, serialized in `phypara` Segments 14–17: `0x0039`–`0x003b` on `DDR0` and `0x0038`–`0x003b` on `DDR1` in the SPI envelope, or `0x003a`–`0x0040` in USB/FDL runs).
       3. **Broadcast restore after the rank loop and `CSR[0x01<r>00f]` lifecycle (`0x1086 -> 0x1006 -> 0x1089`)**:
          - Write `CSR[0x01f057 + pstate] = CSR[0x010057 + pstate] | 0x0001` (`ARC 0x9003e0ae`);
          - Write `CSR[0x01f00f + pstate] = (CSR[0x01000f + pstate] & ~0x0003) | 0x0001` (`ARC 0x9003e01e`, `0x1005`);
          - Wait `delay_dfi_clks(((CSR[0x010014 + pstate] << 1) & 0x01fe) * 160 + 160)` (**`16,160` DFI clocks** for `CSR[0x010014] = 0x3232`);
          - Write `CSR[0x01f057 + pstate] = CSR[0x010057 + pstate] & ~0x0001`;
          - Write `CSR[0x01f00f + pstate] = old_0f & ~0x0001` (where `old_0f` was read as **`0x1006`** before the `0x1005` pulse, restoring **`0x1006`**).
          - **Lifecycle of `CSR[0x01<r>00f]` (`0x1086 -> 0x1006 -> 0x1089`) and `CSR[0x01<r>057]`**:
            - The host pre-training table initializes `CSR[0x01<r>00f]` (`r = 0..3`) to **`0x1086`** at 6400 MT/s (`0x0c86` at 4800 MT/s).
            - `Step 3.5` masks `old_0f & 0xff78 | 0x0006` (which clears bits `[2:0]` and bit 7 = `0x0080`, then sets bits `[2:1]`), turning `0x1086` into **`0x1006`** across all dbytes via broadcast `CSR[0x01f00f]`.
            - `Step 3.6` reads `old_0f = 0x1006`, pulses `0x1007` (`old_0f | 5`), and writes `(old_0f & ~0x5) | 0x4 = 0x1006` (preserving bit 1); each per-dbyte and final broadcast calibration pulse likewise reads `old_0f = 0x1006`, pulses `0x1005`, and restores `old_0f & ~1 = 0x1006`. Therefore **`CSR[0x01<d>00f]` holds `0x1006` on all active dbytes (`d = 0..3`) at the end of `DevInit` and throughout `WrLvl`, `RxEn`, `RdDQS`, and `WrDq`**. No PMU step re-sets bit 7.
            - Then, **after the PMU halts and before `phypara` is serialized**, the **host post-training table** explicitly writes **`CSR[0x01<r>057] = 0x0001`** and **`CSR[0x01<r>00f] = 0x1089`** across all four ranks `r = 0..3` (`0x0c89` at 4800 MT/s). That host post-training write is why `phypara` records `0x1089`.
          - *(Note: the per-rank channel-bit clear on `CSR[0x01f002 + rank]` at `ARC 0x9003e004 + 2 * rank`—clearing bit 0 for Channel A ranks `0..1` and bit 1 for Channel B ranks `2..3`—and its matching restore `CSR[0x01f002 + rank] = CSR[0x010002 + rank] | chan_mask` are performed by the rank-mux wrapper used around per-rank command/training sweeps.)*
   - **Step 3.7 (Master clock-period calibration)**:
     - Execute the **master clock-period calibration** sequence detailed above (3-step `0x0200e5`/`0x0200e3` strobe with bit 10 falling edge → `CSR[0x02000a]`, `CSR[0x020017]`, `CSR[0x020012] = 0x7353`, `CSR[0x020186] = 0x0073`, `CSR[0x020187] = 0x0041`, and per-rank `CSR[0x01<r>0d9] = 0x009c`).
4. **Phase 6 — ACSM clock divider init, one-shot NOP flush, `MemResetL` release (`CSR[0x020060]`), and initial LPDDR5 MRW + ZQ `MPC` bursts**:
   - **Step 6.1 (ACSM clock divider setup from read-only `CSR[0x020314]`/`0x020315` and one-shot NOP flush)**:
     - **Read-only hardware calibration inputs `CSR[0x020314]` and `CSR[0x020315]`**: Neither the host pre-training tables nor the PMU writes to `CSR[0x020314]` (`ARC 0x90040628`) or `CSR[0x020315]` (`ARC 0x9004062a`). They are **read-only PHY hardware calibration output registers** in the `0x020300`–`0x020320` block: before `Step 3.4` and `Step 3.5` run, they read `0x0000`, and once the DQ block reset (`Step 3.4`) and PHY PLL lock (`Step 3.5`) complete, the hardware automatically populates them (`0x0036`–`0x003b` and `0x007b`–`0x0083` at 6400 MT/s).
     - When `phy_ver >= 8` (set from `CSR[0x0c00ee]` at startup), read `CSR[0x020314]` and `CSR[0x020315]` and initialize the ACSM clock/control registers: write `CSR[0x090808] = (CSR[0x020314] << 8) | 1` (`0x3601`–`0x3b01` at `ARC 0x90121010`), write `CSR[0x090813] = (CSR[0x020315] << 8) | 1` (`0x7b01`–`0x8301` at `ARC 0x90121026`), and mask `CSR[0x09080b] &= 0xff9f` and `CSR[0x09080c] &= 0xff9f` (`ARC 0x90121016`/`0x90121018` from `0x002f`/`0x006f` to `0x000f`/`0x000f`).
     - Reset the ACSM instruction pointers (`CSR[0x020022 + pstate] = 0` at `ARC 0x90040044`, `CSR[0x020023 + pstate] = 0` at `ARC 0x90040046`, `acsm_cursor = 0`), queue a 4-cycle NOP instruction in ACSM SRAM (`0x41000`), and execute it in **one-shot mode** (`CSR[0x020031]` remains `0`): write `CSR[0x020027] = 0`, `delay_dfi_clks(6)`, `CSR[0x020023 + pstate] = (acsm_cursor >> 2) - 1`, `CSR[0x020020] = 1` → **poll `while (CSR[0x020021] == 0)` (exiting as soon as `CSR[0x020021] != 0`, since `1` = `ACSM_DONE`)** → `CSR[0x020020] = 0` (see the ACSM sequencer subsection below).
     - Wait `delay_dfi_clks(0x1f)` then `delay_dfi_clks(4)`, write `CSR[0x0200f8] = 0` (`ARC 0x900401f0`), and write `CSR[0x0200a2] = (CSR[0x0200a2] & 0xfffc) | 0x0002` (`ARC 0x90040144`).
     - Write `CSR[0x02002a] = 1` (`ARC 0x90040054`).
   - **Step 6.2 (`MemResetL` release, LPDDR5 mode-register initialization burst, and ZQ calibration `MPC` burst)**:
     - Assemble the per-rank mode-register table in DMEM from the **message block** (`0x8000005a`–`0x800000cd`: `MR1`..`MR41` for `A0`, `A1`, `B0`, `B1`).
     - When `Quickboot == 0` (`byte[0x80000019] == 0`) and `MsgMisc[7] == 0` (`(byte[0x80000001] & 0x80) == 0`), execute the DRAM reset-release and mode-register initialization flow:
       1. Write `CSR[0x020041 + pstate] = 0` (`ARC 0x90040082`) and `CSR[0x02002a] = 1` (`ARC 0x90040054`);
       2. Wait for `tINIT3`: test bit 1 of **`MsgMisc` (`byte[0x80000001] & 2`)**, calling **`delay_ps_or_clks(2000000, 0)`** (`2.0 µs` = `801` RTC ticks) if set, or **`delay_ps_or_clks(200000000, 0)`** (`200.0 µs` = `80,001` RTC ticks) if clear. Because `MsgMisc = 0x01` on the reference profile (`0x01 & 2 == 0`), the fast-`tINIT` branch is **not** taken and the reference run waits the full **`200.0 µs`**;
       3. Release `MemResetL`: write **`CSR[0x020060] = 3`** (`ARC 0x900400c0`), wait `tINIT4`/`tINIT5` via **`delay_ps_or_clks(2000000, 0)`** (`2.0 µs` if `(byte[0x80000001] & 2) != 0`) or **`delay_ps_or_clks(2000000000, 0)`** (`2,000,000,000 ps` = **`2.0 ms`** = `800,001` RTC ticks when `(byte[0x80000001] & 2) == 0`, as on the reference profile), and then test **`Misc[0]` (`byte[0x8000000d] & 1`)** in the message block: only if `Misc[0] == 1` does the PMU write `CSR[0x020060] = 1`. **Because `Misc = 0x00` (`Misc[0] == 0`) on the reference profile, `CSR[0x020060] = 1` is never executed by the PMU and no later stage touches `CSR[0x020060]`, so the final value captured in `phypara` (both SPI and FDL) is `0x0003` (`pre = 0x0002`, `trained = 0x0003`)**;
       4. Prepare the ACSM routing registers in exact order (`CSR[0x03f084] = 0` at `ARC 0x9007e108`, `CSR[0x01f00a] = 0` at `ARC 0x9003e014`, `CSR[0x02002a] = 1` at `ARC 0x90040054`, `CSR[0x020041 + pstate] = 1` at `ARC 0x90040082`), reset the ACSM cursor (`acsm_cursor = 0`), queue the entire initial LPDDR5 mode-register write burst (`MR19`, `MR18`, `MR1`, `MR2`, `MR3`, `MR10`, `MR11`, `MR17`, `MR12`, `MR14`, `MR15`, `MR16`, `MR20`, `MR22`, `MR24`, `MR37`, `MR40`, `MR41`, each followed by a `2`-unit `0x2b00` NOP delay) into ACSM SRAM (`0x41000` / `ARC 0x90082000`), and trigger the **ACSM command sequencer once in one-shot mode** (`CSR[0x020027] = 0`, `delay_dfi_clks(6)`, `CSR[0x020023 + pstate] = (cursor >> 2) - 1`, `CSR[0x020020] = 1` → poll `while (CSR[0x020021] == 0)` → `CSR[0x020020] = 0`);
       5. Immediately after the MRW burst, reset the ACSM cursor (`acsm_cursor = 0`), queue the **LPDDR5 ZQ calibration (`MPC`) burst** (on the reference board where `init_scale_en == 1` and `(byte[0x80000001] & 8) == 0`, this is the 48-halfword Variant 1 sequence: a `5`-unit NOP, `cmd = 0x25` + `cmd = 0x26` with `OP = 0x86` and `cs = 0x0f` / `0`, two `16`-unit NOPs, a `1`-unit NOP, and a `10`-unit NOP; see exact halfwords below), execute it via a one-shot ACSM run, restore `CSR[0x020041 + pstate] = 0` and `CSR[0x01f00a] = 0`, and pulse the channel-commit strobe `CSR[0x02f0a0]` (`1 -> delay_dfi_clks(0x20) -> 0`).
   - **Step 6.3 (End of `DevInit` vs. global post-training epilogue)**:
     - **Stays at the end of `DevInit` (before training stages)**: after Step 6.2 (`MemResetL`, initial MRW + ZQ `MPC`, and `LPCA` if `SequenceCtrl[12] == 1`), `DevInit` saves per-dbyte DQ bit-swizzle `CSR[0x01<d>080..87]` and programs identity `0..7` for the training stages. Throughout all training stages (`WrLvl`, `RxEn`, `RdDQS`, `WrDq`, `DCA`, `MxRdLat`), **`CSR[0x020011]` stays `0x000f`**, **`CSR[0x01<r>0a3]` stays at its Step 3.3 masked value (`& 0x000c`)**, **`CSR[0x02006e]` stays `1`**, and `CSR[0x01<d>080..87]` holds `0..7`. (`CSR[0x0000a4] = 1` is written only by the WCK2DQI/WCK2DQO oscillator helper described below, not by `DevInit` itself.)
     - **Global post-training epilogue (runs unconditionally after all enabled stages finish, including after `LPCA` when `SequenceCtrl = 0x1001`)**:
       1. Re-emits final trained MRs **per channel and per rank** (`cs = 1` rank 0, `cs = 2` rank 1) via ACSM: applies `MR19 &= 0xf3`, `MR16 |= 0x45` → `MR16 &= 0xbc`, copies trained `MR12`/`MR14`/`MR15`/`MR24`/`MR30`, emits `MR16` first, then all remaining active MRs from the Step 6.2 list (`MR19, MR18, MR1, MR2, MR3, MR10, MR11, MR17, MR12, MR14, MR15, MR20, MR22, MR24, MR30, MR37, MR40, MR41`); flushes at slot `0` with `CAS(WS_OFF)` (`cycles = 34`, if `!(MR16 & 0x20)`) → `PDE` (`CA = 0x40`, 2 cycles) → `DES/NOP` (`cycles = 30`) one-shot; switches clock mux for exit and writes **`CSR[0x02006e] = 0`** (`ARC 0x900400dc = 0`).
       2. When `Quickboot == 0` (`byte[0x80000019] == 0`): writes `CSR[0x020072] = CsPresentChA` (`0x0003`) and `CSR[0x020073] = CsPresentChB` (`0x0003`), **restores `CSR[0x020011 + pstate]` (`ARC 0x90040022`) from `saved_020011` (`0x006f`)** and **restores `CSR[0x01<r>0a3]` (`0x0b33` / `0x0b3f`) from `saved_0a3[r]`**, and refreshes `CSR[0x090808] = (CSR[0x020314] << 8) | 1` and `CSR[0x090813] = (CSR[0x020315] << 8) | 1`. *(Because this restore runs in the global epilogue, `CSR[0x020011]` is `0x000f` during every stage—while 2D `WrDq` bit 5 and 2D `RdDQS` bit 6 test the saved `0x006f` copy—and finishes at `0x006f` across all clean USB/FDL full-training captures; the factory SPI envelope's `0x000f` reflects an earlier/quickboot snapshot where this restore was skipped — see [14-validation-and-current-status.md](14-validation-and-current-status.md).)*
       3. Clears `CSR[0x01f0b3] = 0`, `CSR[0x01f0b4] = 0`; when `SequenceCtrl != 1 && Quickboot == 0`, updates per-lane `50`/`51` state (`CSR[0x01<r><l>50/51]` remain `0x0035` when `DisableTrainingLoop[1] == 0`); programs final `CSR[0x02007a]`/`0x02007e`, `CSR[0x020042] = freq_mult | 0x0100` (`0x0108`), and `CSR[0x020044]`, and pulses `CSR[0x02f0a0]` (`1 -> delay_dfi_clks(0x20) -> 0`).
       4. Restores saved DQ bit-swizzle `CSR[0x01<d>080..87]` and **`CSR[0x02f009 + pstate]`** (saved once at startup **before** `DevInit` from `CSR[0x020009 + pstate]`; untouched by all stages in between), streams final `CDD_*` bytes, emits major message **`0x07`** (training complete), and halts. (`PmuRevision` is written at startup before `DevInit`; `CsTestFail` is accumulated during failing stages.) *(Note: `CSR[0x0c0086]` at `ARC 0x9018010c` is neither read nor written during full-training `DevInit`, though quickboot Pass 1 restores `0x0c0086` directly from `phypara`.)*

### ACSM command sequencer (`0x41000` / `ARC 0x90082000` and `0x020020`–`0x020031`)

All DRAM mode-register writes (`MRW`), multi-purpose commands (`MPC`), and inter-command NOP delays during `DevInit` and subsequent training stages are transmitted by loading 4-halfword instruction packets into the **Address/Command State Machine (ACSM) SRAM** at host CSR index `0x41000`–`0x41fff` (`ARC 0x90082000`–`0x90083ffe`, with complex training patterns staged through PMU-internal DMEM buffers) and triggering the sequencer via group `0x02` control registers `CSR[0x020020]`–`0x020031` (`ARC 0x90040040`–`0x90040062`). **The PMU firmware never issues LPDDR5 Mode Register Reads (`MRR`)** and contains no `MRR` readback CSR path; only `MRW` and `MPC` bursts are used.

1. **ACSM sequencer control, `CSR[0x020021]` (`ACSM_DONE`) active-high polarity, and one-shot vs. continuous-loop (`CSR[0x020031]`) modes**:
   - `CSR[0x090808]` (`ARC 0x90121010`) and `CSR[0x090813]` (`ARC 0x90121026`): ACSM clock/timing dividers initialized in `Step 6.1` (when `phy_ver >= 8`) from the read-only hardware calibration registers `CSR[0x020314]` (`0x0036`–`0x003b`) and `CSR[0x020315]` (`0x007b`–`0x0083`) as `(val << 8) | 1`, yielding **`0x3b01`** and **`0x8301`** in the reference `phypara`. The adjacent registers `CSR[0x09080b]` (`ARC 0x90121016`, `0x90121010 + 6`) and `CSR[0x09080c]` (`ARC 0x90121018`, `0x90121010 + 8`) are masked with `& 0xff9f` (`0x002f`/`0x006f` → `0x000f`/`0x000f`, matching the `& 0xff9f` mask applied to `CSR[0x020011]`).
   - **`CSR[0x020021]` (`ARC 0x90040042`) — Active-high `ACSM_DONE` status (`1` = done/idle/ready, `0` = busy/running)**:
     - **`CSR[0x020021]` is an active-high completion/ready flag (`1` = done/idle, `0` = busy/running), NOT an active-high busy flag.**
     - Both the one-shot completion poll and the continuous-loop stop routine **loop while `CSR[0x020021] == 0` (`busy`) and exit with success (`return 1`) on the first read where `CSR[0x020021] != 0` (`1` = done)**.
     - Because a short one-shot ACSM sequence (such as the 4-cycle NOP in `Step 6.1`, which executes in ~5 ns) finishes before the ARC core executes its first `ldh` of `CSR[0x020021]`, `CSR[0x020021]` already reads **`1` (`DONE`)** on the very first poll iteration. Waiting for `CSR[0x020021] == 0` inverts the hardware polarity and causes a false 25,000-iteration timeout on an already-completed sequence.
   - **Two distinct ACSM execution modes**:
     1. **One-shot burst mode (used for all `DevInit` bursts in `Step 6.1` and `Step 6.2`)**:
        - Does **not** touch `CSR[0x020031]` (`CSR[0x020031]` remains `0`).
        - For MRW/MPC bursts in `Step 6.2`, first configure the channel/rank ACSM routing registers in exact order:
          ```text
          CSR[0x03f084]        = 0    (ARC 0x9007e108 = 0)
          CSR[0x01f00a]        = 0    (ARC 0x9003e014 = 0)
          CSR[0x02002a]        = 1    (ARC 0x90040054 = 1)
          CSR[0x020041+pstate] = 1    (ARC 0x90040082 = 1)
          ```
        - Reset the ACSM pointers (`CSR[0x020022 + pstate] = 0`, `CSR[0x020023 + pstate] = 0`, `acsm_cursor = 0`) and write the 8-halfword instruction pairs to `0x90082000 + 2 * cursor`.
        - Trigger the one-shot burst and poll for completion:
          1. Write `CSR[0x020027] = 0` (`ARC 0x9004004e = 0`);
          2. Call `delay_dfi_clks(6)`;
          3. Write `CSR[0x020023 + pstate] = (acsm_cursor >> 2) - 1` (`ARC 0x90040046`);
          4. Write `CSR[0x020020] = 1` (`ARC 0x90040040 = 1`);
          5. **Poll `CSR[0x020021]` (`ARC 0x90040042`) while `CSR[0x020021] == 0` (up to `25,000` iterations), succeeding as soon as `CSR[0x020021] != 0` (`1` = done)**;
          6. Write `CSR[0x020020] = 0` (`ARC 0x90040040 = 0`).
     2. **Continuous background loop mode (`CSR[0x020031] = 1`, used only in later read/write training stages, never in `DevInit`)**:
        - Start: write `CSR[0x020022 + pstate] = 300` (`0x012c`), `CSR[0x020023 + pstate] = end_idx` (`0` in the reference configuration), **`CSR[0x020031] = 1`** (`ARC 0x90040062 = 1`, continuous loop enable), `CSR[0x020027] = 0`, `delay_dfi_clks(6)`, and `CSR[0x020020] = 1` (without polling `CSR[0x020021]`, since the pattern loops continuously in the background while `CSR[0x020031] == 1`), then wait `delay_ps_or_clks(50000, 0x0f)`.
        - Stop: write **`CSR[0x020031] = 0`** (disable continuous loop), **poll `CSR[0x020021]` while `CSR[0x020021] == 0` (until `CSR[0x020021] == 1` = done)**, write `CSR[0x020020] = 0`, and wait `delay_ps_or_clks(5000, 0)`.
   - `acsm_cursor` (16-bit firmware state): current ACSM SRAM halfword write cursor (incremented by `8` halfwords per command/delay pair; reset to `0` at the start of each burst).

2. **ACSM 4-halfword instruction format (`hw[0..3]` at `0x90082000 + 2 * cursor`) and single-burst queuing**:
   - Each ACSM instruction occupies **4 consecutive 16-bit halfwords** (`hw[0..3]`), and the helper routines emit instructions in **8-halfword pairs** (`2 instructions = 16 bytes`).
   - **Single-trigger burst execution**: During `Step 6.2`, the firmware does **not** trigger the ACSM once per `MRW`. Instead, it resets `cursor = 0` (`acsm_cursor = 0`), writes the initial 8-halfword NOP slot (`hw[0..7] = 0`), appends all `MRW-1`/`MRW-2` pairs and their trailing `0x2b00` NOP entries sequentially into `0x90082000 + 2 * cursor`, sets `CSR[0x020023] = (cursor >> 2) - 1`, and triggers `CSR[0x020020] = 1` **once for the entire burst**.
   - **Source of mode-register values and chip-select mask (`cs_mask`)**:
     - Every mode-register value in the `Step 6.2` burst is read from the **message block** (`0x8000005a`–`0x800000cd`)—none are hardcoded in the firmware.
     - Channel-common mode registers (`MR19`, `MR18`, `MR1`, `MR2`, `MR3`, `MR10`, `MR11`, `MR16`, `MR20`, `MR22`, `MR37`, `MR40`, `MR41`) are emitted once using **`cs_mask = 3`** (broadcast to both ranks `0` and `1` on the channel, reading the `A0` byte from the message block).
     - Per-rank mode registers (`MR17`, `MR12`, `MR14`, `MR15`, `MR24`, `MR30`) are emitted individually per populated rank `r` using **`cs_mask = 1 << r`** (`cs_mask = 1` for rank 0 from `MR*_A0`, then `cs_mask = 2` for rank 1 from `MR*_A1`).
   - **LPDDR5 CA command entry (`MRW-1` + `MRW-2`)**:
     - An LPDDR5 mode-register write (`MRW`) consists of two back-to-back 4-halfword instructions (`Entry 2k` for `MRW-1` and `Entry 2k+1` for `MRW-2`), where `hw[1] = hw[2] = hw[3] = 0x0000` and `hw[0]` packs the two 7-bit LPDDR5 CA phases (`CA[6:0]` on rising/falling CK edges) plus a 2-bit chip-select mask:
       - **Bits `[6:0]` (rising-edge CA0..CA6)**: `0x58` (`0b1011000`) for `MRW-1`; `0x08 | ((OP & 0x80) >> 1)` (`0x08` when `OP[7] == 0`, or `0x48` when `OP[7] == 1`) for `MRW-2`;
       - **Bits `[13:7]` (falling-edge CA0..CA6)**: `MA[6:0]` (7-bit mode-register address) for `MRW-1`; `OP[6:0]` (low 7 bits of mode-register data) for `MRW-2`;
       - **Bits `[15:14]` (chip-select mask)**: `0b01` (`0x4000`) = rank 0 only, `0b10` (`0x8000`) = rank 1 only, `0b11` (`0xc000`) = broadcast to both ranks.
       ```text
       hw0_mrw1(cs_mask, MA) = ((cs_mask & 3) << 14) | ((MA & 0x7f) << 7) | 0x0058
       hw0_mrw2(cs_mask, OP) = ((cs_mask & 3) << 14) | ((OP & 0x7f) << 7) | ((OP & 0x80) >> 1) | 0x0008
       ```
   - **8-halfword NOP / cycle-delay pair (`hw[0..7]`, 8-bit repeat count split across `hw[3]` and `hw[7]`)**:
     - Every NOP delay entry emitted into ACSM SRAM occupies an **8-halfword pair (`hw[0..7]`, 16 bytes)** and encodes an 8-bit repeat count `r = ceil(cycles / divisor) - 1` (`0..255`), where `divisor = 1` when `raw_mode == 1` (used for the explicit `4`-, `5`-, `10`-, `16`-, and `1`-unit NOPs in `Step 6.1` and `Step 6.2.5`) or `divisor = 8` when `raw_mode == 0` (used for the `cycles = 17` inter-MRW spacing in `Step 6.2.4`, where `ceil(17 / 8) - 1 = 2`).
     - When `r == 0` (`1` unit total): all 8 halfwords `hw[0..7]` are `0x0000`.
     - When `1 <= r <= 255`: the **low 3 bits `r[2:0]`** are placed in **`hw[3]` bits `[14:12]`** with opcode `0x0b00`, and the **upper 5 bits `r[7:3]`** are placed in **`hw[7]` bits `[14:10]`** (`(r & 0xf8) << 7`):
       ```text
       hw[0..2] = 0x0000
       hw[3]    = ((r & 0x07) << 12) | 0x0b00
       hw[4..6] = 0x0000
       hw[7]    = (r & 0xf8) << 7
       ```
       *(If `r >= 256`, the helper emits maximal 255-unit pairs `hw[3] = 0x7b00, hw[7] = 0x7c00` in a loop, subtracting `255` each iteration.)*
     - Concrete 8-halfword NOP pairs emitted during `Step 6.1` and `Step 6.2`:

       | NOP call site | `cycles` | `raw_mode` (`divisor`) | Repeat count `r` | `hw[3]` | `hw[7]` | Complete 8-halfword pair (`hw[0..7]`) |
       |---|---:|---:|---:|---:|---:|---|
       | `1`-unit NOP (`Step 6.2.5`) | `1` | `1` (`1`) | `0` (`0x00`) | `0x0000` | `0x0000` | `0000 0000 0000 0000 0000 0000 0000 0000` |
       | Inter-MRW spacing (`Step 6.2.4`) | `17` | `0` (`8`) | `2` (`0x02`) | `0x2b00` | `0x0000` | `0000 0000 0000 2b00 0000 0000 0000 0000` |
       | `4`-unit NOP (`Step 6.1` flush) | `4` | `1` (`1`) | `3` (`0x03`) | `0x3b00` | `0x0000` | `0000 0000 0000 3b00 0000 0000 0000 0000` |
       | `5`-unit NOP (`Step 6.2.5` pre-MPC) | `5` | `1` (`1`) | `4` (`0x04`) | `0x4b00` | `0x0000` | `0000 0000 0000 4b00 0000 0000 0000 0000` |
       | `10`-unit NOP (`Step 6.2.5` post-MPC) | `10` | `1` (`1`) | `9` (`0x09`) | `0x1b00` | `0x0400` | `0000 0000 0000 1b00 0000 0000 0000 0400` |
       | `16`-unit NOP (`Step 6.2.5` post-MPC) | `16` | `1` (`1`) | `15` (`0x0f`) | `0x7b00` | `0x0400` | `0000 0000 0000 7b00 0000 0000 0000 0400` |

   - **LPDDR5 ZQ Calibration (`MPC`) burst encoding in `Step 6.2.5`**:
     - **Variant selection condition**: `Step 6.2.5` evaluates `mode = init_scale_en && ((byte[0x80000001] & 8) == 0)`. Because `init_scale_en == 1` (set in Phase 2) and `MsgMisc = byte[0x80000001] = 0x01` (`MsgMisc[3] == 0`), **the reference board always executes Variant 1 (`mode = 1`)**.
     - **How `cs_mask = 0x0f` fits the 2-bit chip-select field**: The ACSM command encoder masks `cs_mask` with **`cs_mask & 3`** when packing bits `[15:14]` of `hw[0]` (`0x0f & 3 = 3` → `0xc000`), and tests bit 1 of `cs_mask` (`(cs_mask & 2) != 0`) to set bit 4 (`0x0010`) of `hw[3]`.
     - **Variant 1 (`mode = 1`, active on the reference board — 48 halfwords = `6 × 8` halfwords, `CSR[0x020023] = (48 >> 2) - 1 = 11`)**:
       - Emits a `5`-unit NOP, followed by an 8-halfword ZQ `MPC` command pair (`cmd = 0x25` with `OP = 0x86`, `cs_mask = 0x0f` in `hw[0..3]`, and `cmd = 0x26` with `OP = 0x86`, `cs_mask = 0` in `hw[4..7]`), followed by two `16`-unit NOPs, a `1`-unit NOP, and a `10`-unit NOP:
         ```text
         hw0_cmd25(cs_mask, OP) = ((cs_mask & 3) << 14) | ((((OP >> 1) & 0x40) | 0x30) << 7) | (((OP >> 1) & 0x40) | 0x30)
                                = 0xc000 | (0x70 << 7) | 0x0070 = 0xf870   (for cs_mask = 0x0f, OP = 0x86)
         hw3_cmd25(cs_mask)     = (cs_mask & 2) ? 0x0010 : 0x0000 = 0x0010
         hw4_cmd26(cs_mask, OP) = ((cs_mask & 3) << 14) | ((OP & 0x7f) << 7) | (OP & 0x7f)
                                = 0x0000 | (0x06 << 7) | 0x0006 = 0x0306   (for cs_mask = 0, OP = 0x86)
         ```
       - Complete 48-halfword ACSM SRAM image written at `0x41000` (`ARC 0x90082000`) for Variant 1:

         | Halfword offset (`0x41000 + off`) | Raw halfwords (`hw[0..7]`) | Decoded ZQ `MPC` burst instruction (`mode = 1`) |
         |---:|---|---|
         | `0..7` | `0000 0000 0000 4b00 0000 0000 0000 0000` | Pre-MPC `5`-unit NOP delay (`r = 4`) |
         | `8..15` | `f870 0000 0000 0010 0306 0000 0000 0000` | LPDDR5 `MPC(ZQCAL LATCH)` (`OP = 0x86`): `cmd = 0x25` (`cs = 0x0f & 3 = 3`, `hw[0] = 0xf870`, `hw[3] = 0x0010`) + `cmd = 0x26` (`cs = 0`, `hw[4] = 0x0306`) |
         | `16..23` | `0000 0000 0000 7b00 0000 0000 0000 0400` | Post-MPC `16`-unit NOP delay (`r = 15 = 0x0f`) |
         | `24..31` | `0000 0000 0000 7b00 0000 0000 0000 0400` | Post-MPC `16`-unit NOP delay (`r = 15 = 0x0f`) |
         | `32..39` | `0000 0000 0000 0000 0000 0000 0000 0000` | Post-MPC `1`-unit NOP delay (`r = 0`) |
         | `40..47` | `0000 0000 0000 1b00 0000 0000 0000 0400` | Post-MPC `10`-unit NOP delay (`r = 9 = 0x09`) |

     - **Variant 0 (`mode = 0`, used only when `init_scale_en == 0` or `MsgMisc[3] == 1`)**:
       - Emits a single 8-halfword packet (`cmd = 0x19` with `OP = 0x86`, `cs_mask = 3`):
         ```text
         hw[0] = ((cs_mask & 3) << 14) | ((OP & 0x7f) << 7) | ((OP & 0x80) >> 1) | 0x0030 = 0xc370
         hw[3] = (cs_mask & 2) ? 0x0010 : 0x0000 = 0x0010
         ```
         (`c370 0000 0000 0010 0000 0000 0000 0000`, `CSR[0x020023] = 1`), triggers a one-shot ACSM run, and waits `delay_ps_or_clks(30000, 0x1e)` (`1.20 µs`).
   - **Verification against the reference ACSM capture (`training_envelope.bin`)**:
     - Decoding the first non-zero halfwords of the reference 6400 MT/s ACSM snapshot reproduces the exact initial message-block mode-register values:

     | Halfword offset (`0x41000 + off`) | Raw halfwords (`hw[0..3]`) | Message-block source | Decoded ACSM instruction |
     |---:|---|---|---|
     | `0..7` | `0000 0000 0000 0000` × 2 | — | Initial 2-instruction NOP slot (`cursor = 0..7`) |
     | `8..11` | `c9d8 0000 0000 0000` | `MR19_A0` (`0x8a`) | `MRW-1`: `cs = 3` (both ranks), `MA = 0x13` (**`MR19`**) (`51672` decimal in reference sample) |
     | `12..15` | `c808 0000 0000 0000` | `MR19_A0 = 0x10` | `MRW-2`: `cs = 3`, **`OP = 0x10`** (`MR19 = 0x10`) |
     | `16..23` | `0000 0000 0000 2b00` + `0000...` | Fixed (`2` units) | Inter-command NOP delay (`2` units) |
     | `24..31` | `c958 ...` / `c688 ...` | `MR18_A0 = 0x0d` (`0x86`) | `cs = 3`, **`MR18 = 0x0d`** (`MA = 0x12`, `OP = 0x0d`) |
     | `40..47` | `c0d8 ...` / `d848 ...` | `MR1_A0 = 0xb0` (`0x5a`) | `cs = 3`, **`MR1 = 0xb0`** (`MA = 0x01`, `OP = 0xb0`) |
     | `56..63` | `c158 ...` / `ddc8 ...` | `MR2_A0 = 0xbb` (`0x5e`) | `cs = 3`, **`MR2 = 0xbb`** (`MA = 0x02`, `OP = 0xbb`) |
     | `72..79` | `c1d8 ...` / `c088 ...` | `MR3_A0 = 0x01` (`0x62`) | `cs = 3`, **`MR3 = 0x01`** (`MA = 0x03`, `OP = 0x01`) |
     | `88..95` | `c558 ...` / `ec08 ...` | `MR10_A0 = 0x58` (`0x66`) | `cs = 3`, **`MR10 = 0x58`** (`MA = 0x0a`, `OP = 0x58`) |
     | `104..111` | `c5d8 ...` / `f188 ...` | `MR11_A0 = 0x63` (`0x6a`) | `cs = 3`, **`MR11 = 0x63`** (`MA = 0x0b`, `OP = 0x63`) |
     | `120..127` | `48d8 ...` / `5748 ...` | `MR17_A0 = 0xae` (`0x82`) | `cs = 1` (rank 0), **`MR17 = 0xae`** (`MA = 0x11`, `OP = 0xae`) |
     | `136..143` | `88d8 ...` / `9748 ...` | `MR17_A1 = 0xae` (`0x83`) | `cs = 2` (rank 1), **`MR17 = 0xae`** (`MA = 0x11`, `OP = 0xae`) |

3. **General 16-byte (`8`-halfword) ACSM descriptor (`hw[0..7]`), SRAM packing (`S0..S7`), and training burst at entry `200` (`CSR[0x041320..]`)**:
   - **Logical 8-halfword descriptor (`hw[0..7]`, identical in full-training and quickboot)**:
     - **`hw[0]` (`+0x0`) — end-of-sequence flag**: `1` when neither continuation flag is set (`0` otherwise); maps into bit `4` (`0x0010`) of SRAM word `S3`.
     - **`hw[1]` (`+0x2`) — reserved (`0`)**: always cleared to `0` by the descriptor builder.
     - **`hw[2]` (`+0x4`) — secondary phase flag**: `1` when bit `15` (`0x8000`) of the builder flags is set, else `0`.
     - **`hw[3]` (`+0x6`) — primary command code (`CA[6:0]` rising edge + bit 7 ACSM flag)**: low 7 bits follow **JEDEC JESD209-5** LPDDR5 command encodings:
       - `0x00`: `DES` / `NOP` (`hw[3] = 0x0b00 | (((n - 1) << 12) & 0x7000)` when encoding an `n`-cycle wait);
       - `0x01`: `RD`, `0x02`: `MWR`, `0x03`: `ACT-2`, `0x04`: `WR32`, `0x05`: `RD32`, `0x06`: `WR`, `0x07`: `ACT-1`;
       - `0x08`: `MRW-2` (also `0x08 | ((arg >> 1) & 0x40)` when `OP[6]` is carried on `CA6`);
       - `0x0c`: `CAS` (`WS = 0`), with WCK-sync modifiers `0x1c` = `CAS(WS_WR)`, `0x2c` = `CAS(WS_RD)`, and `0x4c` = `CAS(WS_FS)`;
       - `0x18`: `MRR` (present in the command dispatch table, though not invoked during K3 training);
       - `0x20`: `RFF` (Read FIFO) and `0x60`: `WFF` (Write FIFO)—used by the ACSM training burst to stream repeated read/write FIFO patterns without row activation;
       - `0x28`: `SRX` (Self-Refresh Exit), `0x30`: `MPC`, `0x38`: `REF` (Refresh), `0x40`: `PDE` (Power-Down Entry), `0x50`: `RDC` (Read DQ Calibration), `0x58`: `MRW-1`, `0x68`: `SRE` (Self-Refresh Entry), `0x78`: `PRE` (Precharge);
       - bit `7` (`0x80`) is an internal ACSM control flag rather than a JEDEC `CA` pin (`0x80` = `NOP` + ACSM flag, `0xd0` = `RDC` `0x50` + ACSM flag).
     - **`hw[4]` (`+0x8`) — primary CA / payload**: mode-register address (`MA`) or `OP` bits for `MRW`, bank/row/column bits for array commands, or `0` for `RFF`/`WFF`/`SRX`/`PDE`.
     - **`hw[5]` (`+0xA`) — 2-bit chip-select / condition (`0..3`)**: `1` = Rank 0, `2` = Rank 1, `3` = broadcast to both ranks, or `0` when suppressed (`NOP` / `PDE` exit).
     - **`hw[6]` (`+0xC`) — loop / branch control**: `0`, `1`, `2`, or `4` (plus `| 3` on loop-repeat flags and `| 8` on branch enable).
     - **`hw[7]` (`+0xE`) — 16-bit secondary command and duration control word**: `[7:0]` carries a paired second-subcycle command (`0x0d` = `CAS + DC0`, `0xd0` = `RDC` + ACSM bit 7, `0x08` = `MRW-2`, `0x80` = `NOP` + ACSM bit 7, or `0x00`), `[15:8]` carries either a second-slot `0x0d00` command or duration flags (`0x0100`, `0x0200`, `0x0400`) plus optional `+0x1000` second-cycle enable; wait descriptors pack `((n - 1) << 7) & 0x7c00` into `hw[7]`.
   - **8-halfword SRAM packing (`S0..S7` at `CSR[0x041000 + 8 * entry]`, `ARC 0x90082000 + 16 * entry`)**:
     - Descriptors are packed (not copied raw) into 8 16-bit SRAM halfwords per entry: `S0` encodes `(hw[5] << 14) | (hw[3] & 0x7f)` ORed with falling-edge CA bits from `hw[4]`, `S1 = (hw[7] << 4) | (hw[6] & 3)`, `S2 = hw[7] & 0x1fff`, `S3` encodes sequence-control bits including bit `4` = `hw[0]` (`0x0010` end marker) and repeat counts in `[14:12]`, and `S4..S7` encode the companion subcycle slot (for example, `SRX` with `cs = 3`, `cmd = 0x28`, `end = 1` packs to `c028 0000 0000 0010 0000 0000 0000 0000`).
   - **Data-eye training burst (`ACSM entry 200`, halfword offset `800`, `CSR[0x041320..]`)**:
     - Instead of running from entry `0`, candidate sweeps compile the training read/write burst **once** starting at ACSM entry **`200`** (`CSR[0x020022 + pstate] = 200`) and store `end_idx = entries_used - 1` (`CSR[0x020023 + pstate] = end_idx`, e.g., entry `219` at `0x4136c` in the `E1` capture).
     - Before building/arming the burst, ensure the PHY clock is already in PLL mode (`CSR[0x0200f8] = 0`, `CSR[0x0200a2] = (CSR[0x0200a2] & 0xfffc) | 0x0002`—established during `DevInit` and **not** part of `phypara`) and per-lane `CSR[0x01<dbyte><lane>80]` (`0..7`) was cleared during post-`LPCA` `DevInit` setup. Configure active channels (`CSR[0x020072] = CsPresentChA`, `CSR[0x020073] = CsPresentChB`, `CSR[0x02007a] = 0`, `CSR[0x02007e] = 0`, plus a `CSR[0x02f0a0]` channel-commit pulse), clear `CSR[0x02006e] = 0`, set `CSR[0x01f056] = 1` and `CSR[0x01f0a7] = 0`, keep **`CSR[0x0200c0] = 0` and `CSR[0x0200c1] = 0`** (required on K3 LPDDR5 where `CSR[0x010009] == 0x0000`; non-zero `0x0008` settings do not apply to K3 LPDDR5), leave **`CSR[0x020042] = 0` and `CSR[0x020044] = 0`** (mandatory before the one-shot: on K3 these are `0` in the reference state at the RDC one-shot, and leaving either non-zero — e.g. the `0x0188` / `2` values used transiently during `WrLvl` — stretches the per-slot ACSM playback and makes the `CSR[0x020021]` completion poll take many times longer without changing the slot count or the result), set `CSR[0x020079] = 0x0040`, and set `CSR[0x01f0b3] = 1`, `CSR[0x01f0b4] = 1`, `CSR[0x01f0b1] = 1`, `CSR[0x01f0b0] = (DfiFreqRatio == 4) ? 0x34 : 0x30`, then branch on the configured `Pattern`:
       - **Pattern in `{0, 2, 8}`** (used in 2D `RdDQS` and `WrDq` sweeps with `Pattern = 0`): emits a per-rank **write-FIFO-then-read-FIFO** burst (`CAS(WS_WR)` `0x001c` + `WFF` `0x0060` write phase, turnaround spacers, then `CAS(WS_RD)` `0x002c` + `RFF` `0x0020` read phase), matching `E1` ACSM entries `200..219` (`0x41320..0x4136c`) and verified identically in post-training hardware dumps across `0x125f`, `0x10df`, and `0x12df` (`801c 00d0 0000 0010` followed by `8060 0084 0000 7f10`).
       - **Pattern in `{4, 7}`** (used in 1D `RdDQS`): emits the 1D read-calibration burst variant (`DES/NOP` `0x0000` spacers, `CAS` `0x000c`, `RDC` `0x0050`, trailing `DES/NOP` flushes).

#### Summary of `DevInit`-written CSRs outside `phypara`

The following CSRs are written by `DevInit` to sequence hardware state machines, resets, and the ACSM sequencer, and are **not** part of the 5,170-entry `phypara` table:

- **Group `0x00`**: `0x0000a4 = 1` (`ARC 0x90000148`; never written `0`);
- **Group `0x01` broadcast (`0x01fxxx`)**: `0x01f002`–`0x01f005` (`0x9003e004`–`0x9003e00a`, per-rank channel-bit clear/restore), `0x01f00a` (`0x9003e014`), `0x01f00f` (`0x9003e01e`), `0x01f01a` (`0x9003e034`), `0x01f057` (`0x9003e0ae`, `Step 3.6` rank-calibration gate bit 0), `0x01f0ac` (`0x9003e158`), and `0x01f0d9` (`0x9003e1b2`). *(Note: the `Step 3.6` result registers `CSR[0x01<r>0ad]` at `ARC 0x9002015a + r * 0x2000` and `CSR[0x01<r>0af]` at `ARC 0x9002015e + r * 0x2000` **are** part of `phypara` Segment 0, where `CSR[0x0100ad] = 0x0002`.)*
- **Group `0x02` and `0x03` control/reset/ACSM**: `0x02001a`, `0x020020`–`0x020023`, `0x020027` (`= 0`, never `0x8000`), `0x020028`, `0x02002a`, `0x020031` (continuous-loop ACSM enable), `0x020041`, `0x020042`, `0x020044`, `0x020049` (`= 0x01f0`, never `1`), `0x020053`, `0x020060` (`MemResetL`), `0x020061` (`1 -> 0`, never `2`), `0x02006e` (`= 1` at Phase 3 entry), `0x020070`–`0x020073`, `0x020078`, `0x02007a`, `0x02007e`, `0x02008b`, `0x020090` (`= 1`), `0x0200a2`, `0x0200aa`, `0x0200c3`, `0x0200e0`–`0x0200e3`, `0x0200e5`, `0x0200f8`, `0x02011c` (`0x90040238` terminal status pulse), `0x020200`, `0x020303`, `0x02030d`, `0x020310`, `0x020311`, `0x020320`, `0x02f052`, `0x02f077`, `0x02f0a0` (`0x9005e140`: `1 -> delay(0x20) -> 0`), `0x02f0a5`, `0x03f01a` (`0x9007e034`), and `0x03f084` (`0x9007e108`).

By contrast, in the `0x0200c0`–`0x0200cf` range, `CSR[0x0200c3]` (`0x0001`), `CSR[0x0200c6]` (`0x0010`), and `CSR[0x0200cd]` (`0x0001`) hold hardware power-on reset values that are never read by the PMU (`0x0200c5`, `0x0200c7`, `0x0200ca`, and `0x0200cc` are unimplemented and read as `0`), `CSR[0x0200cf]` reads `0x001f` at idle/reset (sampled live into `CSR[0x02004e + pstate]` while `CSR[0x02f0e0] == 1` during DLL recalibration before returning to `0x001f` once `0x02f0e0` clears to `0`), `CSR[0x0200c9]` is never polled by the PMU, and `CSR[0x020314]` / `CSR[0x020315]` (`ARC 0x90040628` / `0x9004062a`) are read-only hardware calibration output registers read by `Step 6.1`. In groups `0x0c` and `0x0d`, **the PMU never writes to `CSR[0x0c0080]` (`ARC 0x90180100`, read once in Phase 2), `CSR[0x0c0086]` (`ARC 0x9018010c`, unused during full training), or `CSR[0x0c00ee]` (`ARC 0x901801dc`, read once at startup to derive `phy_ver = 8..10`)**; the `2 -> 3 -> 7` transitions on `0x0c0080` are performed exclusively by the host SPL, and `0x0c0086` reflects hardware/host status. Neither `CSR[0x0d0036]` nor P-state SRAM (`CSR[0x0a0000]`, `ARC 0x90140000`) is accessed during `DevInit`; P-state SRAM (`4` halfwords per P-state at `0x90140000 + 2 * Pstate`) is populated later in full training **only** when frequency-change ACSM pointers `FCDfi0AcsmStart` (`0x800000e8`) or `FCDfi1AcsmStart` (`0x800000ea`) are non-zero (unused on K3's single-P-state configuration and never accessed during quickboot).

## Candidate evaluation, hardware transfer-and-compare, and eye construction

### Hardware transfer-and-compare primitive

Data comparison during eye sweeps is performed **entirely in PHY hardware**—the PMU never reads DQ words back to compare them in software:

1. **Pattern and mode-register configuration (`Pattern = 0` reference case)**:
   - **PHY pattern generator**: configures `CSR[0x07f065] = 0x0000`, `CSR[0x07f061..64] = 0xffff` (overwriting resting `0x77aa`/`0x007e` values during the burst), per-lane `CSR[0x07<lane>024..2b] = 0x5a3c` (or inverted `0xa5c3` when enabled; this write temporarily sets `CSR[0x070065] = 0x01ff`, which is then explicitly cleared below), **`CSR[0x07f065] = 0x0000`**, **`CSR[0x07f0d6] = 0x0100` and `CSR[0x07f0d7] = 0x0100`** (specific to `Pattern = 0`), and the per-pass timing/control pair:
     - **2D Pass 1**: **`CSR[0x07f011] = 0x0016`** (`22`) and **`CSR[0x07f060] = (DfiFreqRatio == 4) ? 0x0088 : 0x0008`**;
     - **2D Pass 2**: **`CSR[0x07f011] = 0x0010`** (`16`) and **`CSR[0x07f060] = (DfiFreqRatio == 4) ? 0x008c : 0x000c`** (matching the resting post-training values `0x0010` / `0x008c` at `6400/4`).
   - **DRAM pattern mode registers (`Pattern` in `{1, 3, 4, 5, 6, 7}` only)**: executed **before** each per-rank candidate sweep when using `RDC` (`1D RdDQS` / `RxEn`): preserves `MR20[5:0]` from runtime storage and writes **`MR33 = 0x3c`**, **`MR34 = 0x5a`** (from the `0x5a3c` seed), and **`MR31 = MR32 = 0x00`** on pass `0` (or custom byte `byte[0x800000e6]`, defaulting to `0xaa` if zero, on non-zero passes) via ACSM `MRW` bursts. For **`Pattern = 0`** (`2D RdDQS` / `WrDq`), `MR31`–`MR34` are **not** written because the entry-`200` burst writes the pattern into the DRAM Write-FIFO (`WFF`) and reads it back (`RFF`)—both the write and the read must reach the DRAM.
   - **ACSM burst compilation**: compiles the per-rank command sequence once into ACSM SRAM starting at entry **`200`** (`CSR[0x041320..]`, storing `end_idx = entries_used - 1`, e.g., `219`).
2. **Per-point candidate execution (exact ordered sequence verified live on K3 hardware)**:
   - **Critical hardware preconditions (verified live immediately before the first `RdDQS` burst)**:
     - **PLL clock**: `CSR[0x0200f8] = 0x0000`, `CSR[0x0200a2] = (CSR[0x0200a2] & 0xfffc) | 0x0002` (outside `phypara`; must be re-entered after quickboot/direct-clock mode).
     - **Capture & routing enables (do NOT invert these)**:
       - **`CSR[0x0100b9] = 0x0001`** and **`CSR[0x0100ba] = 0x0001`** (hardware RX capture/compare enables — clearing `b9`/`ba` to `0` disables the hardware comparator and forces `b7` to read `0` at every tap);
       - **`CSR[0x02006e] = 0x0001`**, **`CSR[0x02002a] = 0x0001`**, **`CSR[0x020041] = 0x0000`**, **`CSR[0x01000a] = 0x0001`**, **`CSR[0x030084] = 0x0001`**;
       - **`CSR[0x0100be] = 0x0001`** (`0x0101..08be = 0`), `CSR[0x020090] = 1`, `CSR[0x020079] = 0x0040`, `CSR[0x01f056] = 1`, `CSR[0x01f0a7] = 0`, `CSR[0x01f0b0] = 0x0034`, `CSR[0x01f0b1] = 1`, `CSR[0x01f0b2] = 0`, `CSR[0x01f0b3] = 1`, `CSR[0x01f0b4] = 1`, `CSR[0x0200c0/c1] = 0`, `CSR[0x020042/44] = 0`, `CSR[0x020011] = 0x000f`, `CSR[0x01000f] = 0x1006` (during training, before host post-training sets `0x1089`), `CSR[0x020072/73] = 0x0003`, `CSR[0x02007a/7e] = 0`, `CSR[0x01<dbyte><lane>80] = 0`.
     - **Pattern generator state during active bursts**: for `Pattern != 0` (`RDC` / `WrDq` / 1D `RdDQS`), `CSR[0x070011] = 0x0010`, `CSR[0x070060] = 0x0085`, `CSR[0x070061/63] = 0xffff`, `CSR[0x070062/64] = 0x007f`, **`CSR[0x070065] = 0x01ff`** (9-lane PG mask enabled), `CSR[0x070024..2b] = 0x5a3c`, `CSR[0x0700d6/d7] = 0x0100`. For `Pattern = 0` (`2D RdDQS` `WFF`→`RFF`), `CSR[0x07f011] = 0x0016` (Pass 1) / `0x0010` (Pass 2), `CSR[0x07f060] = 0x0088` (Pass 1) / `0x008c` (Pass 2), `CSR[0x07f065] = 0x0000`.
   - **Channel/rank setup & `MR46` polarity**: configure `CSR[0x020072] = CsPresentChA`, `CSR[0x020073] = CsPresentChB`, `CSR[0x02007e] = 0`, `CSR[0x02007a] = 0`, pulse `CSR[0x02f0a0]` (`1 -> delay_dfi_clks(0x20) -> 0`), save the per-lane values of the inner-scan delay registers, write the initial inner-scan delays, and issue one channel-commit pulse `CSR[0x02f0a0]`. **For the main 8-lane `RdDQS` sweep (`lanes 0..7`), clear `CSR[0x01f001] = 0x0000` and keep `MR46 = 0x00`**; the pair `CSR[0x01f001] = 1` + **`MR46 = 0x04`** is asserted **only** for the separate DBI/lane-8 pass (`lane 8`, `CSR[0x01<dbyte>8b7]`), then cleared (`MR46 = 0x00`, `CSR[0x01f001] = 0`) when that pass finishes.
   - **Outer scan (`4e`/`4f`)**: the outer scan loop iterates up to `64` rows (`0..127` with step `2` in 2D contour mode, or step `1` in 1D) writing per-lane **`CSR[0x01<dbyte><lane>4e]`** and **`CSR[0x01<dbyte><lane>4f]`** around initial packed seeds.
   - **Mandatory comparator arming (`CSR[0x01<dbyte>fb5]`)**: before the first burst, write dbyte-broadcast **`CSR[0x01<dbyte>fb5]`** (`ARC 0x90021f6a | (dbyte << 13)`) = **`(vref_4bit << 10) | 0x0001`** on every active dbyte (e.g., `0x1401` observed live on K3; bit `14` / `0x4000` is **not** set on K3 LPDDR5 because `CSR[0x010009] == 0`; fine updates RMW `CSR[0x01<dbyte>0b5]` preserving `& 0xc3ff`). **Bit `0 = 1` in `0x01<dbyte>fb5` arms the per-lane hardware comparator**: because teardown clears `CSR[0x01ffb5] = 0x0000`, omitting this write leaves `CSR[0x01<dbyte><lane>b7]` permanently `0x0000` at every delay tap. Issue the 5-write initial sticky clear **`CSR[0x01f0bb] = 0x0000 -> 0x01ff -> 0x03ff -> 0x01ff -> 0x0000`** before the first burst.
   - **Inner scan & burst trigger**: point the sequencer to the prebuilt burst (`CSR[0x020022 + pstate] = 200` = `0x00c8`, `CSR[0x020023 + pstate] = end_idx`, observed live as `221` = `0x00dd` for the full 22-slot burst). For each inner candidate index (`0..127` step `1` for `RdDQS`, `0..211` for `WrDq`):
     1. Write dbyte lane-broadcast **`CSR[0x01<dbyte>f<reg>]`** (`ARC 0x90021e00 | ...`), where `<reg>` selects **`0x10`/`0x12`** (Rank `0`) or **`0x11`/`0x13`** (Rank `1`) during `RdDQS` (`0x26..0x29` during `WrDq`).
     2. Program the burst-repeat counter **`CSR[0x020027]`** (`ARC 0x9004004e`, encoding `N - 1` extra repetitions so `0` executes `1` burst and `0x000f` executes `16` bursts), wait **`delay_dfi_clks(6)`**, write **`CSR[0x020020] = 1`**, poll **`while (CSR[0x020021] == 0)`** with a finite poll timeout (**measured live on K3 at `6400 MT/s` with `CSR[0x020027] = 0x000f`: exactly `47` polls per one-shot**), and write **`CSR[0x020020] = 0`**.
     3. Read each enabled lane's 16-bit hardware comparison counters: **`CSR[0x01<dbyte><lane>b7]`** (`ARC 0x9002016e | ...`) and **`CSR[0x01<dbyte><lane>b8]`** (`ARC 0x90020170 | ...`) are **always per-lane UI-beat counters** (there is no flag-vs-counter mode CSR):
        - **`CSR[0x01<dbyte><lane>b7]`** = count of **mismatched (failing) UI beats** captured on lane `l` since the last `CSR[0x01f0bb]` clear. Every stage loop evaluates `PASS` strictly as **`b7 == 0`** (zero bit errors across the entire captured burst);
        - **`CSR[0x01<dbyte><lane>b8]`** = count of **matched (passing) UI beats** captured on lane `l`, so **`b7 + b8` equals the total UI beats captured and compared** on that lane (`0x0000` when no comparison ran). For example, with calibrated `RxEn` and the 22-slot entry-200 burst (`4` BL16 reads × `16` UI beats × `16` repeats for `CSR[0x020027] = 0x000f`), `b7 + b8 = 1024 = 0x0400`, giving `b7 = 0, b8 = 0x0400` on `PASS` and `b7 = 0x0200, b8 = 0x0200` on a stuck-level `FAIL` against the 50%-ones/50%-zeros `0x5a3c` pattern. With an untrained receive gate (`RxEn` not run, `0x01<d>020/021 = 0`), the misaligned gate captures only a partial burst (e.g., `b7 + b8 ≈ 180` UI beats) with a ~50/50 pass/fail split at every `4e` tap;
        - **`CSR[0x01<dbyte>0bc]`**: **`0x01ff`** on **both `FAIL` and `PASS`** when data was captured—this is the **9-lane RX activity / data-received mask** (`0x0000` if no beats were captured, so `b7 == 0 && b8 > 0` or `0x01<d>0bc != 0` confirms a real comparison ran);
        - **`CSR[0x01<dbyte>0bd]`**: **`0x01ff`** on `FAIL` (bit `l` = `1` for each failing lane) and **`0x0000`** on `PASS` (per-dbyte 9-lane error summary mask).
     4. **Sticky clear**: `CSR[0x01<dbyte><lane>b7]` is sticky and is cleared from `0x0200` → `0x0000` by broadcast **`CSR[0x01f0bb] = 0x03ff -> 0x0000`** (`ARC 0x9003e176`) after reading all enabled lanes across all active dbytes (re-running the failing burst immediately sets `b7 = 0x0200` again).
   - **Restore & teardown**: restore the saved per-lane `CSR[0x01<dbyte><lane><reg>]` values when the inner scan completes, then clear burst/mode state (`CSR[0x01ffb5] = 0`, `CSR[0x01f0b0] = 0`, `CSR[0x01f0b1] = 0`, `CSR[0x01f056] = 0`, `CSR[0x0200c0] = 0`, `CSR[0x020079] = 0`, `CSR[0x07f011] &= ~0x0010`), pulse `CSR[0x0200a3] = 1 -> 0`, and (if DBI/lane-8 pass ran) issue **`MR46 = 0x00`** and clear **`CSR[0x01f001] = 0`**.

**`BitTimeControl`, zero-error rule, and narrow-row rejection (derived contract, verified against captures)**:

- **`BitTimeControl` (`byte[0x80000009]`, `B = BitTimeControl & 7`)**: controls the extra-repeat value written to `CSR[0x020027]`. When `MsgMisc[2] == 0` (`MsgMisc = 0x01` on K3), the default repeat setting is **`CSR[0x020027] = 0x000f` (`15` extra repeats = `16 = 2^4` bursts per point)** whenever `B == 0` or the active stage mode is outside `{4..8, 17, 18}` (whereas `MsgMisc[2] == 1` simulation mode defaults to `0` → `1` burst, or `5` if `CSR[0x010009] == 3` in modes `4..5`). When `B` is in `1..7` and the active stage mode is in `{4..8, 17, 18}`, `CSR[0x020027] = (1 << B) - 1` (`1, 3, 7, 15, 31, 63, 127` → **`2^B = 2, 4, 8, 16, 32, 64, 128` bursts**). Note that `0x41` (`coarse=1, fine=1`) and `0xc1` (`coarse=3, fine=1`, when `phy_ver == 2` and data rate `<= 1599 MT/s`) are **software-packed DMEM delay-seed values** clamped in working buffers before writing delay CSRs—not a hardware comparator enable CSR.
- **Truncated / narrow row policy**: passing windows that begin at tap `0` or extend to tap `127` retain `0` or `127` directly without inward clamping; however, any 2D contour row slice with **`right - left < 5`** is rewritten to the sentinel **`(left = 127, right = 0)`** (`left > right`, observed verbatim as `00770003 0000007f 00000000 <step>` in streamed contours) and discarded by the 2D center optimizer.

### 2D eye optimization (`Train2DMisc[10]`), margin accumulation, and CSR commit

For 2D stages (`RdDQS`, `WrDq`, `PHY DCA`), the candidate pass/fail results build a **64-row (`row = 0..63`) VREF contour** storing per-row passing delay bounds `(lo, hi)` (`0..127` taps, or `(127, 0)` when rejected for `hi - lo < 5`):

1. **2D center selection (`Y_opt`, `X_opt`) gated by `Train2DMisc[10]` (`byte[0x8000000b]` bit `2`)**:
   - **`Train2DMisc[10] == 0` (default `0x0004` / `0x0005` on K3 — inscribed-diamond margin optimizer)**: searches the valid `(lo, hi)` contour rows for the interior point `(Y_opt, X_opt)` that maximizes the inscribed vertical/horizontal diamond margin inside the eye (explaining why streamed `0x0078` centers on asymmetric eyes differ by `1`–`3` taps from a pure width-weighted average).
   - **`Train2DMisc[10] == 1` (weighted centroid `(X_c, Y_c)`)**: each valid row of width `n = (hi - lo) + 1` (rows with `hi < lo`, including `(127, 0)`, are skipped) contributes weight `w` selected by **`Train2DMisc[12:11]`** (`halfword[0x8000000a] & 0x1800`):
     - `0`: `w = n` (linear width);
     - `1` (`0x0800`): `w = n^2` (quadratic width);
     - `2` / `3` (`0x1000` / `0x1800`): `w` is an integer tier `0..7` derived from the active bits of `n`.
     When `sum(w) > 0`, rounded centers are computed as:
     ```text
     X_c = (sum(n * (lo + hi)) / sum(n) + 1) >> 1    /* horizontal delay center */
     Y_c = (2 * sum(w * row)   / sum(w) + 1) >> 1    /* vertical VREF row (0..63) */
     ```
     If `sum(w) == 0`, the routine returns fallback status `3` without updating centers.
2. **Minimum margin accumulation (`0x037`–`0x03e`, `0x052`–`0x059`)**:
   - Starting from `(Y_opt, X_opt)`, walk rows downward and upward while `lo < X_opt < hi` to find the passing vertical span `[Y_min, Y_max]` along the selected delay `X_opt`.
   - Compute vertical VREF margin `m_v = min(Y_max - Y_opt, Y_opt - Y_min)` (in VREF contour rows) and horizontal delay margin `m_h = min(hi[Y_opt] - X_opt, X_opt - lo[Y_opt])` (in delay taps), then accumulate `min(existing, m_v)` at offset `+0` and `min(existing, m_h)` at offset `+1` of the rank's margin pair (`0x037/38`, `0x039/3a`, `0x03b/3c`, `0x03d/3e` for `A0`/`A1`; `0x052..0x059` for `B0`/`B1`).
   - *(Observation on reference captures: in `E1`, the `+0` bytes `0x037`/`0x03b`/`0x052`/`0x056` hold `0x14`–`0x16` (`20`–`22` VREF rows) and `0x039`/`0x03d`/`0x054`/`0x058` hold `0x16`–`0x17`, whereas the `+1` bytes `0x038`/`0x03c`/`0x053`/`0x057` hold `0x27`–`0x29` (`39`–`41` delay taps) and `0x03a`/`0x03e`/`0x055`/`0x059` hold `0x20`–`0x25` (`32`–`37` delay taps)—consistent with `+0` receiving `m_v` and `+1` receiving `m_h` in the firmware's margin accumulator.)*
3. **Direct CSR commit from `(vref_seed, Y_opt, X_opt)` (`0x0078` summary tuple)**:
   - **Per-lane RX VREF (`CSR[0x01<dbyte><lane>(0x10 + rank)]` and `CSR[0x01<dbyte><lane>(0x12 + rank)]`)**: adds signed `Y_opt` to `vref_seed` (`vref_raw = vref_seed + Y_opt`), splits `coarse = vref_raw >> 6` and `fine = vref_raw & 0x3f` (with `±1..2` fine-step clamping at `0x7f`), repacks `((coarse << 7) | fine)`, and writes the result to `CSR[0x01<dbyte><lane>(0x10 + rank)]` / `CSR[0x01<dbyte><lane>(0x12 + rank)]` (for example, `0x009f + 0x1a = 0xb9` packs to `0x0139`, matching `CSR[0x010012] = 0x013a` within 1 tap).
   - **Per-lane `RdDQS` read delay (`CSR[0x01<dbyte><lane>4e]` even beat and `CSR[0x01<dbyte><lane>4f]` odd beat)**: when `Disable2D` (`byte[0x800000ce]`) is `0`, the final `RdDQS` 2D pass writes **`X_opt` directly—with zero offset and no coarse/fine repacking—into `CSR[0x01<dbyte><lane>4e]` and `CSR[0x01<dbyte><lane>4f]`** (for example, on `DDR0` `(rank=0, dbyte=0, lane=0)` the 9th contour pass emits `00780003 000000a9 0000001c 00000033` → `X_opt = 0x33 = 51`, matching `CSR[0x01004e] = 0x34 = 52` within normal run-to-run jitter).

### Per-stage hardware contracts (`WrLvl`, `RxEn`, `RdDQS`, `WrDq`, `MxRdLat`, `DCA`, `LPCA`)

- **P-state bank selection (`(Pstate & 1) << 20`)**: When `Pstate[7] == 0`, startup computes `pstate_bank = (Pstate & 1) << 20` (`0` on even P-states, `0x100000` on odd P-states) and ORs it into group `0x01` CSR indices (`0x01xxxx` → `0x11xxxx`, `ARC 0x9022xxxx`). Observed on K3 hardware: under single-P-state operation (`Pstate = 0x30`, even), the `0x11xxxx` shadow bank is inactive (perturbing `0x11<d><l>4e/4f` has zero effect on CPU reads at both Rank 0 `+0` and Rank 1 `+8 GiB`), whereas forcing `Pstate = 0x31` without multi-P-state tables aborts training in `12 ms`.
- **`WrLvl` (`SequenceCtrl[1]`, runs independently per unit ChA R0 → ChA R1 → ChB R0 → ChB R1 before `RxEn` starts; each unit executes the full save → Part A → Part B → epilogue → restore sequence)**:
  - **Per-channel gating before each unit (mandatory for both MRWs and bursts)**: `CSR[0x02007a]` is a **channel-disable mask** (not an enable mask), paired with `CSR[0x020072]` (`CsPresentChA`), `CSR[0x020073]` (`CsPresentChB`), and `CSR[0x02007e]`:
    - **Channel A only (`dbytes 0..1`)**: `CSR[0x020072] = CsPresentChA` (`0x0003`), `CSR[0x020073] = 0x0000`, `CSR[0x02007e] = 0x0000`, **`CSR[0x02007a] = 0x00f0`** (masks ChB bits `[7:4]`, unmasks ChA bits `[3:0]`), plus `CSR[0x01<2..3>fb5] = 0`;
    - **Channel B only (`dbytes 2..3`)**: `CSR[0x020072] = 0x0000`, `CSR[0x020073] = CsPresentChB` (`0x0003`), `CSR[0x02007e] = 0x0000`, **`CSR[0x02007a] = 0x000f`** (masks ChA bits `[3:0]`, unmasks ChB bits `[7:4]`), plus `CSR[0x01<0..1>fb5] = 0`;
    - **Both channels (restored after the stage and at `RdDQS` entry)**: `CSR[0x020072] = CsPresentChA` (`0x0003`), `CSR[0x020073] = CsPresentChB` (`0x0003`), `CSR[0x02007e] = 0x0000`, **`CSR[0x02007a] = 0x0000`**.
    - Followed by pulsing `CSR[0x0200a3] = 1`, `delay_dfi_clks(0x20)`, `CSR[0x0200a3] = 0`. *(Writing `0x02007a = 0x00f0` for Channel B masks Channel B and redirects all MRWs and bursts to Channel A.)*
  - **Pre-table save, 3-command `DES/NOP` sync burst, WCK2CK DQ-feedback routing & `MR18 |= 0x80` enable**: saves all 15 CSRs (`0x010097`, `0x010093`, `0x010005 | pstate_bank`, `0x01008b`, `0x010095`, `0x020074`, `0x020057`, `0x02002a`, `0x02003f | pstate_bank` [saved twice], `0x020041 | pstate_bank`, `0x020037 | pstate_bank`, `0x02003d | pstate_bank`, `0x02003e | pstate_bank`, `0x070011` — **all restored via broadcast `csr_idx | 0x00f000` at teardown!**); clears `CSR[0x070011] = 0`, `CSR[0x01f097] = 0`, sets `CSR[0x01f0b0] = 0x0008`, `CSR[0x01f0b1] = 0x0040`, `CSR[0x02f057] = 0x00aa`, and triggers the 3-command `DES/NOP` sync burst at slot `0` (`CSR[0x020022] = 0`, `CSR[0x020023] = 11` [`12` slots], `CSR[0x020027] = 0`):
    - **Exact 3-command sync burst SRAM halfwords (`DfiFreqRatio = 4`)**: Rank `0` (`cs = 1`): `slot 0 = 4000 4000 0001 0000`, `slot 6 = 0000 0000 0000 2b00`, `slot 8 = 4000 0000 0001 0000` (all other slots `0..11` = `0000 0000 0000 0000`); Rank `1` (`cs = 2`): `slot 0 = 8000 4000 0001 0010`, `slot 6 = 0000 0000 0000 2b00`, `slot 8 = 8000 0000 0001 0010` (all other slots `0`).
    - Followed by `delay_ps_or_clks(5000, 5)` (`5,000 ps = 5 ns`, min `5` DFI clocks), **mandatory WCK2CK DQ-feedback routing enable** (**`CSR[0x01f08b] = 0x0000`**, **`CSR[0x01f089] = 0x00ff`**, **`CSR[0x01f08a] = 0x00ff`**, **`CSR[0x01f005 | pstate_bank] = 0x0001`**, **`CSR[0x01f094] = 0x0000`**, **`CSR[0x01f00b | pstate_bank] = 0x0002`** — omitting `0x01f089/8a = 0x00ff` and `0x01f00b = 0x0002` disconnects the DRAM DQ feedback from `0x01<d>0aa`, causing Part A to run away identically on all 4 dbytes to `0x503f`!), then `CSR[0x020041] = 1`, `CSR[0x02002a] = 1`, `CSR[0x02003f] = (old & 0x003f) | (DfiFreqRatio == 2 ? 0x0800 : 0x1000)`, `CSR[0x01f093] = 0x0200`, `CSR[0x01f005] = 1`, and **mandatory pre-Part-A `MR18 |= 0x80` (`0x0d -> 0x8d`, WCK-Always-On) + `delay_ns(20000)` (`20 µs`)** emitted to the active channel/rank (`cs_mask = (1 << rank) | (1 << (rank + 2))` = `0x05` for Rank `0` / `0x0a` for Rank `1`, gated to one channel by `0x020072/73/7a`).
  - **Exact 19-entry CSR initialization sequence** (applied **once per unit**, immediately after `MR18 |= 0x80` + `20 µs` and before Part A, 16-bit writes; overwrites any Part B comparator state from prior units):
    1. `0x01ffb5 = 0x0000`, `0x01f0b5 = 0x0001`, `0x01f4b5 = 0x0001` (enable lanes `0` and `4`; lane `4` is enabled solely to drive the companion nibble/strobe in hardware and its `0x01<d>4b7` is never read);
    2. `0x01f0b3 = 0x0000`, `0x01f0b4 = 0x0000`, `0x01f0b9 = 0x0001`, `0x01f0ba = 0x0001`, `0x01f0b1 = 0x0002`;
    3. `0x07f060 = 0x0001`, `0x07f065 = 0x01ff`, `0x07ff28 = 0xffff`, `0x07ff29 = 0xffff`, `0x07ff2a = 0xffff`, `0x07ff2b = 0xffff`;
    4. `0x01ffbe = 0x0000`, `0x01f0be = 0x0001`, `0x01f4be = 0x0010` (enable lanes `0` and `4`), `0x01ffaa = (DfiFreqRatio == 4 ? 8 : 4) << 10` (`0x2000` at `DfiFreqRatio = 4`, `0x1000` otherwise), `0x01f0a7 = 0x0300`.
    Followed by the 5-write sticky clear on `CSR[0x01f0bb]` (`0x0000 -> 0x01ff -> 0x03ff -> 0x01ff -> 0x0000`) and `CSR[0x01<dbyte>fb5] = 0` on inactive dbytes.
  - **Part A — Fine WCK2CK leveling & per-rank `MR18` enable/disable**:
    - Emits **per-rank** `MRW MR18 = (MR18_shadow | 0x80) | 0x48` (**`0x0d | 0x80 | 0x48 = 0xcd`**, with **both** bit `7` [`0x80`, WCK-Always-On from the pre-table step] and bits `[6,3]` [`0x48`, WCK2CK leveling enable] set; `cs_mask = 0x05` for Rank `0`, `0x0a` for Rank `1`, gated to the active channel by `0x020072/73/7a` — omitting bit `7` leaves `MR18 = 0x4d` and causes Part A to run away to `0x503f`).
    - **Exact Part A burst SRAM halfwords (`6400 MT/s`, `DfiFreqRatio = 4`, `CSR[0x020022] = 0`, `CSR[0x020023] = 29` [`30` slots])**: Rank `0` (`cs = 1`): `slot 4 = 0000 4000 0000 0400`; `slot 6, 16, 20 = 0000 0000 0000 0400`; `slot 8 = 0000 0000 0000 5f00`; `slot 9 = 0000 0000 0000 1000`; `slot 10 = 0001 0003 0000 0400` (`RD`/WCK strobe; `CS` is intentionally `0` because per-rank `MR18 = 0xcd` already armed leveling on the target rank); `slot 12 = 0000 0000 0000 6f00`; `slot 13 = 0000 0000 0000 0800`; `slot 14 = 0000 0000 0000 1e80`; `slot 18 = 0000 0000 0000 0500`; `slot 22 = 0000 0000 0000 6f00`; all other slots `0..29` = `0000 0000 0000 0000`. Rank `1` (`cs = 2`): identical except `S3 |= 0x0010` on slots `4, 6, 14, 20, 24` (rank/channel selected by `S3[4]` + `0x020072/73/7a/7e`).
    - Executes `CSR[0x01f0a7] = 0x6300` → one-shot `CSR[0x020027] = 8` (`9` bursts) → `CSR[0x01f0a7] = 0x0300` → `10` iterations of `CSR[0x020027] = min(DfiFreqRatio * 64 + 6, 0xff) = 0x00ff` (`256` bursts each when `MsgMisc[2] == 0`), allowing hardware fine-tracking to converge `0x01<d>0aa` independently per dbyte (`b7`/`b8` are not read in Part A). Observed on K3 at `6400 MT/s` (full training): `0x01<d>0aa` starts at `0x2000` and **decreases** to **`~0x1c18..0x1c3a`** on the tracking dbyte of the active channel, settling at a **different** value per dbyte (the other dbyte of the channel holds near `0x2000`). A correctly routed WCK2CK feedback is identified by exactly this **differentiated per-dbyte** downward movement; a uniform run-up of **every** dbyte to the fine ceiling `0x503f` (same amount on all dbytes, "as if the feedback were constant") instead indicates the DRAM WCK2CK response is not reaching the per-dbyte tracker and the Part A prerequisites (feedback routing above, plus the per-dbyte lane arming) are incomplete.
    - Emits **per-rank** `MRW MR18 = MR18_shadow | 0x80` (`0x8d`, clearing `0x48` while keeping `MR18[7] = 1`), reads raw `0x01<d>0aa` (lane `0` only, no repack; sole output of Part A, with fine bits `[5:0]` matching `(E1_final + 0x20) & 0x3f`), writes it to **`CSR[0x01<d>0<0x2a+rank>]`**, and clears `CSR[0x01f0a7] = 0`.
  - **Part B — Coarse WCK2CK multi-cycle alignment (`11` iterations)**:
    - `CSR[0x01<d>0<0x2a+rank>]` encoding: **coarse in bits `[10:6]`** (`+0x40` per coarse step; `coarse += 2` = `+0x80`), **fine in bits `[5:0]`** (`1/64` UI).
    - Adds `+0x20` to `CSR[0x01<d>0<0x2a+rank>]` and pulses `CSR[0x020079] = 1 -> 0`; sets `CSR[0x020042] = freq_mult | 0x0100` (`0x0108`) and `CSR[0x020044]` (bracketed by `0x02007e = 0, 0x02007a = 0xff`, `delay_ns(11000)`, restore `0x02007a/7e`); runs the pre-Part-B WCK sync burst (`CSR[0x020027] = 0`); saves `CSR[0x020044]` and `CSR[0x020042]`; writes `CSR[0x020044] = (DfiFreqRatio == 2) ? 3 : 2`, `CSR[0x02003d/3e] = (DfiFreqRatio == 2) ? 0x0201 : 0x0402`, `CSR[0x020042] |= 0x0080` (`0x0188`); normalizes **`CSR[0x01<d>0<0x2a+rank>] %= (DfiFreqRatio << 6)`** (`%= 0x100` at `DfiFreqRatio = 4`, keeping coarse in `0..3` and fine in `0..63`, followed by `CSR[0x020079] = 1 -> 0`).
    - **Mandatory Part B comparator arming** (overrides the 19-entry table; omitting this leaves `b7 = b8 = 0` on every Part B step!): write **`CSR[0x01f0b9] = 0xffff`**, **`CSR[0x01f0ba] = 0xffff`**, clear `CSR[0x01ffb5] = 0x0000`, write **`CSR[0x01<d>fb5] = 0x0001`** on active dbytes (arming all 9 lanes), write **`CSR[0x07f060] = 0x0001`**, clear **`CSR[0x01ffbe] = 0x0000`** and **`CSR[0x01ffbf] = 0x0000`**, then issue 5-write `0x01f0bb` sticky clear and `0x020079` commit pulse.
    - **Exact Part B burst SRAM halfwords (`6400 MT/s`, `DfiFreqRatio = 4`, `CSR[0x020022] = 0`, `CSR[0x020023] = 377` [`378` slots])**: `0x1d..0x20` (slow-clock 16-slot-per-phase `MRW` for `MR18 = 0xc8` before and `MR18 = 0x80` after) and `0x2e/0x2f` (split rising/falling `RD` strobe capture) are ACSM encoder opcodes. Unless all 4 words are written out, single-word `MR18` entries (`6c58`, `52a5`, `6448`, `2448`) are **`S0`** with `S1 = S2 = 0` and `S3 = 0x0400` (even) / `0x0000` (odd), and single-word `S3` entries (`0..1`, `98..105`, `234..237`, `240..241`, `244..251`, `376..377`) have `S0 = S1 = S2 = 0x0000`. Rank `0` (`cs = 1`): `slots 0..1` (`S3`) `= 7f00, 2400`; `slots 2..26` = NOPs (`0400/0000`); `slots 27..90` (`S0`) = `16× 6c58`, `16× 52a5`, `16× 6448`, `16× 2448` (`MR18 = 0xc8`); `slots 91..97` = NOPs; `slots 98..105` (`S3`) = `7f00, 2400, 7e00, 0400, 0400, 0000, 0500, 0000`; `slots 106..233` = `8×` alternating (`8` slots `0000 2000 0000 0400/0000` [WCK high] + `8` slots `0000 1000 0000 0400/0000` [WCK low]); `slots 234..249`: `234=0400`, `236=4f00`, `237=1400`, **`238 = 0081 0003 0000 0400`** (`0x2e`), `240=6f00`, `241=0800`, **`242 = 0000 0003 0000 0400`** (`0x2f`), `244=6f00`, `245=0800`, `246=0480`, `248=0400` (unlisted odd slots `0000`); `slots 250..251` (`S3`) `= 7f00, 2400`; `slots 252..304` = NOPs; `slots 305..352` (`S0`) = `16× 6c58`, `16× 52a5`, `16× 6448` (`MR18 = 0x80` has `OP[7] = 1` so `op = 0x1f` is still `6448`, while `slots 353..368` [`op = 0x20`, `OP[6:0] = 0`] and `slots 369..375` [7 NOPs] all have `S0 = S1 = S2 = 0`, `S3 = 0x0400/0000`); `slots 376..377` (`S3`) `= 7f00, 2400`. Rank `1` (`cs = 2`): replace `6c58 -> ac58`, `52a5 -> 92a5`, `6448 -> a448` and OR `0x0010` into `S3` on `slots 27..74`, `106..233`, and `305..352`.
    - Sweeps **`CSR[0x01<dbyte>f<0x2a+rank>]`** (dbyte lane-broadcast `0xf`, up to `11` iterations, one-shot `CSR[0x020027] = 0`) reading **`CSR[0x01<dbyte>0b7]`** (lane `0` only; `b8` is never read). On a single (`CSR[0x020027] = 0`) BL16 burst, `b7 + b8 = 16 = 0x0010`: the **`1` (pre-transition / mismatch)** phase reads **`b7 = 0x0010, b8 = 0x0000`** (all 16 UI beats mismatching) and the **`0` (locked / match)** phase reads **`b7 = 0x0000`**. Locks dbyte `d` on the **`prev_b7 != 0` → `cur_b7 == 0` falling edge** (advancing `coarse += 2` while unlocked and `coarse < 21`, typically `3`–`5` steps on K3 `6400 MT/s` to reach `coarse = 9..10` before `-0x20`, clearing `CSR[0x01f0bb]` and pulsing `CSR[0x020079]` each iteration).
  - **Commit, epilogue & `WrLvl`/`RxEn` → `RdDQS` handoff (critical for subsequent `RdDQS` poll timing)**:
    - Restores `CSR[0x020044]` and `CSR[0x020042]`, then **explicitly clears `CSR[0x020042] = 0` and `CSR[0x020044] = 0`** (bracketed by `0x02007e &= 0xff33`, `0x02007a |= 0x00cc`, `delay_ns(11000)`, restore `0x02007a/7e`); subtracts **`-0x20`** (saturating at `0`) from **`CSR[0x01<d>0<0x2a+rank>]`** (committing final `~0x0258..0x0280` in `E1`; `WrLvl` does **not** write `0x01<d>00c/00d`);
    - **Disables WCK2CK DQ-feedback routing** (`CSR[0x01f00b | pstate_bank] = 0`, `CSR[0x01f005 | pstate_bank] = 0`, `CSR[0x01f094] = 0`, `delay_dfi_clks(20)`, `CSR[0x01f00a] = 1`, `CSR[0x01f08a] = 0`, `CSR[0x01f089] = 0`, `CSR[0x01f08c] = 0`, `CSR[0x01f08d] = 0`); clears `CSR[0x01f0b0] = 0`, `CSR[0x01f0b1] = 0`, resets `CSR[0x020022] = 0, CSR[0x020023] = 0`;
    - **Restores DRAM `MR18 = 0x0d`** (clearing `MR18[7] = 1` left by Part B) + `delay_ns(20000)` + **`CAS(WS_OFF)`** ACSM burst (`CSR[0x020027] = 0`); pulses `CSR[0x020079] = 1 -> 0` and `CSR[0x02f0a0] = 1 -> 0`; **restores all 15 saved CSRs via broadcast `csr_idx | 0x00f000`** (`0x02f057`, `0x01f093`, `0x01f005`, `0x01f097`, `0x01f08b`, `0x01f095`, `0x02f03d/3e/3f/37/2a/41/74`, `0x07f011`); and restores both-channel gating (`0x020072 = 3`, `0x020073 = 3`, `0x02007a = 0`, `0x02007e = 0`).
    - **Complete `WrLvl`/`RxEn` → `RdDQS` handoff checklist**: Neither DRAM `MR18 = 0x80` nor DBYTE `0x01f0b9/ba = 0xffff` can stall open-loop `CSR[0x020021]` (`AcsmPlaybackDone`), though `RdDQS` explicitly overwrites the remaining dirty CSRs before its first one-shot: **`CSR[0x07f060] = 0x008c`** (9-lane; `0x0088` 8-lane at `DfiFreqRatio = 4`, left `0x0001` by `WrLvl`), **`CSR[0x07f065] = 0x0000`** (left `0x01ff` by `WrLvl`), **`CSR[0x01f0b9] = 0x00ff`**, **`CSR[0x01f0ba] = 0x0001`** (left `0xffff` by `WrLvl`, `1` by `RxEn`), **`CSR[0x01f0a7] = 0`**, **`CSR[0x01f0b1] = 1`**, plus `CSR[0x0200a3] = 1 -> 0` and `CSR[0x020079] = 1 -> 0`. Also verify that `RxEn` epilogue clears **`CSR[0x020041 | pstate_bank] = 0`** and **`CSR[0x02f059] = 0`** (and pulses `CSR[0x02f0a0] = 1 -> 0`), that `WrLvl` epilogue cleared **`CSR[0x020042] = 0`** and **`CSR[0x020044] = 0`**, and that `CSR[0x020022] = 200, CSR[0x020023] = 209` (not `377` left by Part B) when firing a 10-slot 1D `RDC` burst. Updates AC CSRs `CSR[0x03<dbyte>0{2e,33,34,40..43}]` if custom AC settings (`EnCustomSettings` at `0x800000f4`) are active. Thus `RxEn` enters with `0x020042 = 0`, `0x020044 = 0`, `0x02003d/3e/3f` and `0x02f057` restored, `MR18 = 0x0d`, and aligned `0x01<d>0<0x2a+rank>`.
- **`RxEn` (`SequenceCtrl[2]`, per `rank = 0..1`; requires `WrLvl` completed first)**:
  - **Precondition**: **`WrLvl` (`SequenceCtrl[1]`) must run before `RxEn` mode `0` at `6400 MT/s`** so `WCK` is aligned to `CK` (`CSR[0x01<d>0<0x2a+rank>]` trained from `0` to `~0x0258..0x0280`); without `WrLvl`, `CAS(WS_FS)` + `RDC` fails to lock a coherent `RDQS` preamble (all Phase 2 passes fail with `b7 != 0, b8 = 0` or lock spuriously at pass `0`). All reference Phase 2 traces below (`b7`/`b8` alternating on passes `0..11`, 3 consecutive zeros on passes `12..14`) were captured with `WrLvl` completed first.
  - Selects its path from **`MR20_A0[1:0]` (`byte[0x8000008e] & 0x03`)**, using `8` or `9` active lanes (`9` when any of `MR3[7:6]`, `~MR13[5]`, `MR21[5:4]`, or `MR22[6:4]` is non-zero). On the K3 `6400 MT/s` reference profile, **`MR20_A0 = 0x02`** (`0x02 & 3 = 2 != 0`), so **mode `0` runs on K3**, committing per-dbyte receive-enable gate delays into **`CSR[0x01<dbyte>0<0x20+rank>]`** (encoding: coarse in bits `[11:6]` [`+0x40` per coarse step], fine in bits `[5:0]` [`1/64` UI taps], reset `0x0000`, observed in `E1` as `0x044b`–`0x048b`, while `CSR[0x01<dbyte><lane>24/25]` remain `0x0100`).
  - **When `MR20_A0[1:0] != 0` (K3 reference path, mode `0` — complete register sequence)**:
    1. **Routing & PG**: `CSR[0x03f084] = 0`, `CSR[0x01f00a] = 0`, `CSR[0x02002a | pstate_bank] = 1`, `CSR[0x020041 | pstate_bank] = 1`; clear PG `CSR[0x070061..64] = 0`, `CSR[0x07<l>024..2b] = 0`.
    2. **Exact 16-entry CSR setup table** (applied in order, resetting `0x01ffaa = 0x0800` at the start of each rank): `0x02f059 = 0x0003`, `0x01ffb5 = 0x0000`, `0x01f0b5 = 0x0001`, `0x01f0b3 = 0x0000`, `0x01f0b4 = 0x0000`, `0x01f0b0 = 0x0030`, `0x07f060 = 0x0001`, `0x07f065 = 0x01ff`, `0x07ff26 = 0x0000`, `0x07ff27 = 0x0000`, `0x01f0b1 = 0x0182`, **`0x01ffaa = 0x0800`**, `0x01ffbe = 0x0000`, `0x01f0be = 0x0001`, `0x01f0a7 = 0x0200`, `0x01f0a2 = 0x0002`, followed by `0x01<d>fb5 = 0` on inactive dbytes, 5-write `CSR[0x01f0bb]` clear, and `CSR[0x020079] = 1 -> 0`.
    3. **Temporary MR setup**: emit `MR10 = 0x59`, `MR46 = 0x00`, `MR18 |= 0x10` via ACSM (restoring MR shadows afterward), and emit pattern MRs `MR33/34/31/32 = 0`.
    4. **Phase 1 (preamble sync)**: set `CSR[0x01f0b9] = 1`, `CSR[0x01f0ba] = 1`; build ACSM burst at slot `0` (`CSR[0x020022] = 0`, `CSR[0x020023] = 33` [`0x0021`, `34` slots]; written directly to `0x041000+` while `0x02002a = 1` and `0x020041 = 1` without touching `0x020037[6]`):
       - **Exact Phase 1 slot-0 SRAM halfwords (`DfiFreqRatio = 4`, Rank `0` `cs = 1`; for Rank `1` `cs = 2`, replace `40xx -> 80xx` and OR `0x0010` into `S3` on CS-asserted slots `1, 2, 4, 6, 8, 28, 32`)**: `slot 0`: `0000 0000 0000 0000`; `slot 1`: `404c d000 0001 0000` (`CAS(WS_FS)`, `payload = 0x200`); `slot 2`: `4050 0000 0000 0400` (`RDC` #1); `slot 4`: `4050 0000 0000 0400` (`RDC` #2); `slot 6`: `4050 0003 0000 0400` (`RDC` #3, strobe capture); `slot 8`: `4050 0000 0000 0400` (`RDC` #4); `slot 10`: `0000 0000 0000 2e00` (`DES` repeat `10`); `slot 11, 12, 18, 20, 24, 26`: `0000 0000 0000 0400`; `slot 14`: `0000 0000 0000 0500`; `slot 16`: `0000 0000 0000 0480`; `slot 22`: `0000 0000 0000 2f00`; `slot 28`: `407c 0000 0000 0000` (`CAS(WS_OFF)`, `payload = 0x380`); `slot 32`: `4000 0000 0001 0000` (end `DES/NOP`); all unlisted slots `0000 0000 0000 0000`.
       - Trigger one-shot with `CSR[0x020027] = 0x0060` (`97` bursts; with `0x01f0b1 = 0x0182`, hardware fine-tracking autonomously advances `CSR[0x01<d>0aa]` from `0x0800`, e.g., to `0x083a`/`0x0c10`); step **`CSR[0x01<d>0aa]` (lane `0` only)** by `+0x20` (if `(aa + 0x20) & 0x03c0 != 0`, wrap to `aa - 0x20 + 0x0400`); trigger one-shot `CSR[0x020027] = 0`; clear `0x01f0bb`.
    5. **Phase 2 (coarse gate search, up to `40` passes)**: rebuild ACSM burst at slot `0` (`CSR[0x020022] = 0`, `CSR[0x020023] = 35` [`0x0023`, `36` slots] — identical through `slot 5`, then `slot 6 = 0000 0000 0000 0400` [the `+1` NOP after `RDC` #2], `slot 7 = 4050 0003 0000 0000` [`RDC` #3], `slot 8 = 0000 0000 0000 0400`, `slot 9 = 4050 0000 0000 0000` [`RDC` #4], `slot 10 = 0000 0000 0000 0400`, `slot 11 = 0000 0000 0000 0000`, and `slots 12..35` equal to Phase 1 `slots 10..33`; for Rank `1` replace `40xx -> 80xx` and OR `0x0010` into `S3` on slots `1, 2, 4, 7, 9, 30, 34`), set `CSR[0x01f0b3] = 0x01ff`, `CSR[0x01f0b4] = 0x01ff`, `CSR[0x01f0b1] = 0x0081`, `CSR[0x01f0b0] = 0x0030`, initialize `hist[dbyte] = 0xff`. Per pass: trigger one-shot `CSR[0x020027] = 0`, read **`CSR[0x01<dbyte>0b7]`** (in this mode `b7 + b8 = 8` beats; on K3 silicon, across passes `0..11`, `b7`/`b8` strictly alternate `0x0000/0x0008` and `0x0008/0x0000` as the gate steps across the `RDC` burst, then settle to **3 consecutive `b7 = 0x0000, b8 = 0x0008`** on passes `12..14` for `15` total passes), shift `hist[d] = (hist[d] << 1) | (b7 != 0)`; while `(hist[d] & 0x07) != 0`, add **`+0x0400`** to **`CSR[0x01<dbyte>0aa]` (lane `0` only)**; clear `0x01f0bb`. Stop when all active dbytes observe 3 consecutive `0`s or `pass == 40`.
    6. **Phase 3 (offset, fine settle, commit & teardown)**: add **`+0x0800`** to **`CSR[0x01<d>0aa]` (lane `0` only)**, clear `0x01f0b3/b4/b0 = 0`, step `+0x20`, clear `0x01f0b5 = 0`, set `0x01<d>0b5 = 1`, set `0x01f0b1 = 0x0081`, trigger one-shot `CSR[0x020027] = 0x0040` (`65` bursts); read back **`CSR[0x01<d>0aa]`** (lane `0` only; layout: **bits `[15:10]` = 6-bit coarse [`+0x0400`/step], bits `[9:6]` = `0` [carry-detect gap `0x03c0`], bits `[5:0]` = 6-bit fine [`1/64` UI]**; starts at `0x0800`, settles near **`~0x4c11`** on `DDR0` dbyte 0 rank 0), repack **`v = ((aa >> 4) & 0x0fc0) + (aa & 0x03ff)`** (equivalently `((aa >> 10) << 6) | (aa & 0x3f)` since bits `[9:6] == 0`), subtract `0x0080` per dbyte, and commit to **`CSR[0x01<dbyte>0<0x20+rank>]`** (e.g., `0x4c11 -> 0x04d1 - 0x80 = 0x0451` in `E1`). Teardown: `CSR[0x01f0a7] = 0`, pulse `CSR[0x01f0a2] = 0x0020 -> 0`, `CSR[0x02f059] = 0`, `CSR[0x01f0b1] = 0`, `CSR[0x03f084] = 1`, `CSR[0x01f00a] = 1`.
  - **When `MR20_A0[1:0] == 0` (mode `0x10`)**: sets `CSR[0x01f0b3] = 0x01ff`, `CSR[0x01f0b4] = 0x01ff`, `CSR[0x01f0b0] = CSR[0x0100b0] | 0x0030`, `CSR[0x01f0b2] = 0x0001`, `CSR[0x01f<lane>be] = 1 << lane` (`lane = 0..8`), configures the PHY pattern generator (`0x070061..64`, `0x07f024..2b`) and pattern MRs (`MR20/33/34/31/32`), executes the fine (`+0x20` with `[9:6]` carry to `+0x400`) and coarse (`32` passes reading `b7`) loops over `CSR[0x01<dbyte><lane>aa]`, and commits across all active lanes (`8` or `9`) into **`CSR[0x01<dbyte><lane><0x24+rank>]`**.
- **DRAM mode-register state before `WrLvl` / `RxEn` (`6400 MT/s` `MT62F2G32D4DS` FDL reference)**:
  - By the time `DevInit` (`Step 6.2`) + `LPCA` (`SequenceCtrl[12]`) finish and `WrLvl` starts, the DRAM has received the 18-MR initialization burst from the Message Block (`0x5a`–`0xcd`):
    - **Channel-common (`cs = 3`)**: `MR19 = 0x00`, `MR18 = 0x0d` (WCK), `MR1 = 0xb0`, `MR2 = 0xbb` (read/write latencies), `MR3 = 0x06`, `MR10 = 0x58`, `MR11 = 0x34` (ODT), `MR16 = 0x00` (FSP), `MR20 = 0x02`, `MR22 = 0x00`, `MR37 = 0x40`, `MR40 = 0x40`, `MR41 = 0x00`.
    - **Per-rank (`cs = 1` rank 0, `cs = 2` rank 1)**: `MR17 = 0x28` (rank 0) / `0x00` (rank 1, CA terminating rank ODT), `MR12 = 0x27` (CA VREF, refined by `LPCA`), `MR14 = 0x28`, `MR15 = 0x28`, `MR24 = 0x00`, `MR30 = 0x00`.
    - `MR31`–`MR34` are **not** written during `DevInit` or `LPCA`; they are emitted only when `RxEn` or `1D RdDQS` (`Pattern` in `{1, 3, 4, 5, 6, 7}`) runs `RDC`.
- **Minimum stages for cold 16 GiB dual-rank 6400 MT/s**: Running `SequenceCtrl = 0x0009` (`DevInit + RdDQS` alone) only calibrates read delays `CSR[0x01<d><l>4e/4f]` and leaves `WrLvl` (`0x01<d>00c/00d`, `0x2a/2b`) and `RxEn` (`0x01<d>020/21`) uncalibrated—insufficient from cold reset to pass dual-rank 16 GiB memory tests. Cold-boot bring-up at 6400 MT/s requires the full chain **`DevInit → LPCA → WrLvl → RxEn → RdDQS → WrDq → MxRdLat`** (with `LPCA` executing **before** `WrLvl` and `RxEn` so CA/WCK/FSP are valid before data-bus commands).
- **`RdDQS` (`SequenceCtrl[3]`)**:
  - 1D pass runs `Pattern = 4` (if custom pattern bytes `0xe4..0xe6 == 0`, else `7`) with active lane mask `0xff` (`8` lanes) or `0x1ff` (`9` lanes), sweeping **`CSR[0x01<dbyte><lane>4e]`** / **`CSR[0x01<dbyte><lane>4f]`** on the outer loop (`0..127`, step `1` or `2` for `64` rows) while running the `CSR[0x01<dbyte>f10..13]` inner scan (`0..127` step `1`), computing longest-window midpoints `(start + end) / 2` and averaging `4e`/`4f` with `50`/`51` (preserving the systematic ~10-tap rising/falling skew in final `CSR[0x01<r><l>4e/4f]`).
  - Unconditionally (when bit `3` is enabled and not suppressed by `Disable2D`), 2D `RdDQS` runs two passes (`Pattern = 0`) keeping `CSR[0x01f001] = 0` / `MR46 = 0x00` for the main 8-lane sweeps around two candidate sweeps (`CSR[0x01<dbyte>f10/12]` on Rank 0 and `0x11/13` on Rank 1), optionally streams `0x0076`/`0x0077` contours when `Train2DMisc[0] == 1`, computes `(X_c, Y_c)` and minimum margins, updates `CSR[0x01<r><l>68..6f]`, and writes final **`CSR[0x01<r><l>4e]` / `CSR[0x01<r><l>4f]`** plus `CSR[0x00<r><l>12]` (`cs == 1` rank reconciliation). Because `CSR[0x010009] == 0x0000` on LPDDR5, **`CSR[0x01<r><l>50]`/`51` remain initial pre-training seeds and are never selected as final targets**.
  - **DBI / lane-8 pass (`MR46 = 0x04`)**: runs in both 1D and 2D whenever DBI/lane `8` is enabled; asserts `CSR[0x01f001] = 1` + `MRW MR46 = 0x04`, sweeps inner `CSR[0x01<d>f28]` (Rank `0`) / `0x29` (Rank `1`) across `212` steps while reading **lane `8` only (`CSR[0x01<d>8b7]`)** against outer `0x4e`/`0x4f`, then exits with `MRW MR46 = 0x00` and `CSR[0x01f001] = 0`.
  - Additionally, when saved pre-training `CSR[0x020011]` bit `6` is set, `RdDQS 2D` runs two follow-up passes updating `CSR[0x010012]` (pass tag `0x80`) and `CSR[0x010010]`.
- **`WrDq` (`SequenceCtrl[4]`)**:
  - When `SequenceCtrl[4] == 0` and `SequenceCtrl != 1`: runs the non-sweeping fallback reading `WrLvl` `CSR[0x01<dbyte>0<0x2a+rank>] + 0x20` into `CSR[0x01<dbyte>0<0x28+rank>]` and committing all active lanes to `CSR[0x01<dbyte><lane><0x26+rank>]`.
  - When `SequenceCtrl[4] == 1`: runs 1D `WrDq` (`Pattern = 0`, mask `(0xff or 0x1ff) | (MR22_A0[4] << 9)`) + bank reconciliation (`CSR[0x010026]`/`0x010028` gated by `Disable2D` `0x800000ce`), plus (when enabled by saved pre-training `CSR[0x020011]` bit `5` and `MR22_A0[4]`) two 2D passes using the shared `MR46` + entry-200 burst engine updating `CSR[0x010026]` (pass tag `0xd4`) and `CSR[0x010028]` (pass tag `0xd4`), writing `CSR[0x01001c/1e]` and `CSR[0x010022]` and performing a 4-halfword RMW on `CSR[0x010068..6e]`.
- **`MxRdLat` (`SequenceCtrl[9]`)**:
  - Reads `CSR[0x0100b0]` and `CSR[0x01<dbyte>0bd]` (9-lane error summary), configures `CSR[0x01f0b9]`, `CSR[0x01ffb0]`, `CSR[0x02f00d]`, `CSR[0x07f011]`, and `CSR[0x07f060]`, executes an 11-slot ACSM command sequence (interleaved `DES/NOP`, `CAS`, `WFF`, `RFF`), computes `mrl = min(measured + DFIMRLMargin, 0x1f)`, and commits `mrl` to **`CSR[0x02f00d | pstate_bank]`** (`0x02000d`) and per-dbyte **`CSR[0x01<dbyte>000 | pstate_bank]`** (`0x010000..0x013000`) followed by a `CSR[0x02f0a0]` pulse. In `E1`, both hold **`0x0004`** (lowered from `0x0005` pre-`MxRdLat`). **`MxRdLat` is required** even when the host post-training table runs, because the host post-training table does not write `0x02000d` or `0x01<d>000`.
- **`PHY DCA` (`SequenceCtrl[7]` Read / `SequenceCtrl[8]` Write)**:
  - Writes `CSR[0x01f007 | pstate_bank] = 1`, reads baseline `CSR[0x010062 | pstate_bank]` and `CSR[0x010064 | pstate_bank]`, reuses the shared `MR46` + entry-200 ACSM sweep engine across 3 candidate passes (saving/clearing per-lane `CSR[0x01<dbyte><lane>80]` and touching `CSR[0x010000]`, `CSR[0x01004e]`, and `CSR[0x01f009]`), and writes calibrated duty-cycle settings to **`CSR[0x010062 + rank]`**, **`CSR[0x010064 + rank]`**, and per-dbyte **`CSR[0x01<dbyte>0<0x62+rank>]` / `CSR[0x01<dbyte>0<0x64+rank>]`** (`16` CSRs across `dbyte = 0..3`, `rank = 0..1`, ORed with `pstate_bank`). Confirmed on hardware (`SequenceCtrl = 0x12df` vs. default `0x125f`): enabling `PHY RdDCA` adds `~1.31 s` (`6,935 ms` vs. `5,624 ms`), calibrates all 16 `0x01<d>062..65` CSRs away from their untouched default `0x0366` to `0x0339`–`0x0393`, and restores `CSR[0x01f007]` to `0` at training exit.
- **`DRAM DCA` (`SequenceCtrl[6]`)**:
  - Issues `CAS(WS_RD)` + `MPC` (`op = 0x0f`, operands `5` and `6`) to evaluate `MR30` duty-cycle settings and writes `TrainedDRAMDCA_A0..B1`. On the K3 `6400 MT/s` `MT62F2G32D4DS` board, all ranks converge to **`MR30 = 0x00`** (safe to omit from the minimum chain).
- **`LPCA` (`SequenceCtrl[12]`)**:
  - Runs inside `DevInit` tail, programming group `0x03` AC/CA-CS CSRs (`CSR[0x030001/02/90]`, `0x030801`, `0x031090`, `0x030f01`, `0x03f001/02`) and executing post-`DevInit` CA/VREF-CA `MRW` propagation unless suppressed by `MsgMisc[7]`.

### Host-side PHY CSR access & live-DDRC constraints

- **Safe host PHY CSR & DMEM access**:
  - For PHY CSRs while DDRC is running, bracket accesses with `CSR[0x0d0000] = 0 -> access -> CSR[0x0d0000] = 1` (never write `CSR[0x0d0099]` or clock/PLL/reset/ACSM-trigger CSRs `0x020020/27/31/41/60/78/a2/f8` / `0x020303..20` while DDRC traffic is active).
  - For host **DMEM** access (`0x58000`–`0x5ffff`, including both the message block at `0x58000` and the DMEM data area at `0x5a000`–`0x5ffff`), `CSR[0x0d0000] = 0` and `CSR[0x0c0080]` bits `[1:0] = 0b11` (`0x0003` or `0x0007`; plus `CSR[0x0d0036] = 0` and `CSR[0x0c0086] = 1` if ECC may be active) are required—note that the post-training table clears `UcclkEn` (`0x0c0080 = 0x0002`) and result collection leaves `0x0c0080 = 0x0001`. Furthermore, isolated out-of-order halfword updates (such as a single store to `0x58008` after a preceding DMEM zero-fill) can be dropped even when `0x0c0080 = 3` and `0x0d0000 = 0`; always re-assert `CSR[0x0d0000] = 0` and write the modified DMEM region (`0x58000`+ or `0x5a000`+) linearly in ascending halfword order from its base.
- **Immediate vs. committed delay CSRs**: `CSR[0x01<d><l>4e/4f]` take effect immediately; updates to `0x01<d>00c/00d`, `0x01<d>020/021` (including broadcast `0x01f020`), `0x01<d><l>24..29`, `0x01<d>02a/2b`, and `0x01<d><l>10..13` should be followed by the commit triad (`CSR[0x020028] = 1`, `CSR[0x02f0a5] = 1`, `CSR[0x02f077] = 0`).
- **Write-path requirements, DDRC forwarding & bus stalls**: At `6400 MT/s`, host writes require calibrated **`0x01<d>00c/00d`** (`~0x97..0x9c`), **`0x01<d>02a/2b`** (`~0x200..0x280`), and **`0x01<d><l>26..29`** (`~0xb9..0xba`)—none of which are populated by the host pre-training table. The K3 DDRC (uMCTL2, `burst_rdwr = 8` → `64 B` BL16 bursts) does **not** forward write-buffer data directly to reads of the same address; it enforces read-after-write hazard ordering by issuing the write to DRAM before the read, so uncached reads always traverse DFI/DRAM (and uncalibrated reads repeating every `64 B` reflect the `64 B` BL16 burst / cache-line boundary returning uninitialized/unwritten data). If `0x01<d>020/021` misses the DRAM DQS strobe completely, the DDRC stalls indefinitely waiting for `dfi_rddata_valid` (no read-data timeout watchdog is exposed in the K3 DDRC/PHY).
- **`phypara` CSRs changed between `DevInit + LPCA` (`0x1001`) and full `0x125f` (`6400 MT/s`)**: All `DevInit` (`0x02000a/11/12/4e/60/186/187`, `0x090808/0b/0c/13`, `0x01<d>0{0a,a3,af,d2,d9}`) and `LPCA` (`0x030001/02/90`, `0x030801`, `0x031090`) CSRs are already finalized by `0x1001`. The remaining PState-0 `phypara` CSRs modified by `WrLvl` → `MxRdLat` are:
  - **WCK2DQI / WCK2DQO interval oscillators** (run inside `WrDq`, the `WrDq`-skipped fallback when `SequenceCtrl != 1`, 2D `WrDq`, and standalone `SequenceCtrl == 0x0001 && Quickboot == 0`): per-dbyte **`CSR[0x01<d>00c/00d]`** (`8` CSRs, rank 0/1 WCK2DQI = `(DfiFreqRatio << 17) / ((MR36 << 8) | MR35)` after `MPC(0x81)` + `40 ns`, `~0x009a..0x009b` once `RxEn` is trained; `0x001e` in a `0x0001`-only run is simply an uncalibrated `MRR` before `RxEn`, not a `DevInit` constant) and **`CSR[0x01<d>015/016]`** (`8` CSRs, rank 0/1 WCK2DQO = `(DfiFreqRatio << 17) / ((MR39 << 8) | MR38)` after `MPC(0x83)` + `40 ns`, `~0x017c..0x0186`). Neither `DevInit` nor `RdDQS` writes them.
  - **`WrLvl`**: `0x01<d>02a/02b` (`8` CSRs: `0x0000 -> ~0x0258..0x0280`).
  - **`RxEn` (mode 0)**: `0x01<d>020/021` (`8` CSRs: `0x0000 -> 0x044b..0x04fb`).
  - **`RdDQS` (1D + 2D)**: `0x01<d><l>10..13` (`144` CSRs: `~0x013a..0x0145`), `0x01<d><l>4e/4f` (`72` CSRs: `0x0035 -> ~0x002f..0x004a`).
  - **`WrDq` (1D + 2D)**: `0x01<d><l>26/27` (`72` CSRs: `0x0000 -> ~0x00b8..0x00bb`).
  - **`MxRdLat`**: `0x02000d` (`1` CSR) and `0x01<d>000` (`4` CSRs: `0x0005 -> 0x0004`), plus residual PG state `0x070011` (`0x0010`), `0x070060` (`0x008c`), `0x070061..64` (`0x77aa`/`0x007e`), `0x0700d6..d7` (`0x0100`).
  - (`DRAM DCA` converges to `MR30 = 0x00` and adds no new `phypara` CSRs; `0x01<d><l>50/51` stay `0x0035` and `0x01<d><l>24/25` stay `0x0100`.)
- **Quickboot message-block outputs**: The host quickboot path copies **only** the 20 trained MR outputs (`TrainedVREFCA_*` → `MR12_*`, `TrainedVREFDQ_*` → `MR14_*`, `TrainedVREFDQU_*` → `MR15_*`, `TrainedDRAMDFE_*` → `MR24_*`, `TrainedDRAMDCA_*` → `MR30_*`) plus `QBPll*` (`0x130..0x13d`); `CDD_*` and margin bytes are diagnostic only.
- **Note on `0x01<d>0bc` polarity**: With `CSR[0x01f0b9] = CSR[0x01f0ba] = 1` (comparator armed) and **no** captured DRAM data, `0x01<d>0bc` reads `0x0000` (whereas with `b9 = ba = 0` it defaults to `0x01ff`). When `b9 = ba = 1` and a burst captures real DRAM data, `0x01<d>0bc = 0x01ff` on both `PASS` and `FAIL`, while `0x01<d><l>b8` (`0x0400` PASS / `0x0200` FAIL) and `0x01<d>0bd` (`0x0000` PASS / `0x01ff` FAIL) report the comparison outcome.

`Train2DMisc` additionally controls iteration count, seeds, contour output, optimization method, and RX VREF runtime range selection. The exact optimizer need not be copied to satisfy the external contract, but its resulting CSR/MR state and reported margins must be coherent.

## Margins and result interpretation

Each populated channel/rank reports four one-byte margins:

| Field | Meaning | Unit |
|---|---|---|
| `RxClkDly_Margin` | Selected RX timing center to nearest failing region | PHY DLL/tap steps |
| `VrefDac_Margin` | Selected RX VREF center to nearest failing region | PHY DAC steps |
| `TxDqDly_Margin` | Selected TX DQ timing center to nearest failing region | PHY DLL/tap steps |
| `DeviceVref_Margin` | Selected device VREF center to nearest failing region | DRAM DAC steps |

Each is the **minimum across all eyes in that timing group**, not an average and not the full eye width. For one dimension with selected coordinate `c`, nearest failing coordinates `L < c` and `R > c`, the conceptual value is:

```text
margin = min(c - L, R - c)
```

In the reference firmware, single-point comparisons enforce **zero bit errors** (`CSR[0x01<dbyte><lane>b7] == 0`), passing windows reaching tap `0` or `127` retain those boundary coordinates without inward clamping, and 2D contour rows narrower than 5 taps (`right - left < 5`) are invalidated as `(127, 0)`. Do not assume `2 * margin` equals full standards-compliant eye width when an eye is asymmetric or reaches `[0, 127]`.

`DFIMRLMargin` is different: it is an input safety increment in DFI clocks added to the smallest passing maximum-read-latency result. It must account for maximum expected positive `tDQSCK` drift over operating voltage and temperature; the interface recommends at least 1. This is not one of the four output eye margins.

Trained VREF/DFE/DCA outputs are copied to MR12/14/15/24/30 inputs for quickboot as specified in `05-message-block.md`. The final live CSR and MR state, not the streamed debug text alone, is authoritative.

## Observability and diagnostics

Streaming messages expose internal measurements but do not replace result collection. A reference full-training capture across two controllers contained 9,153 streamed messages and 124 distinct IDs. Confirmed framing is specified in `08-mailbox-and-streaming.md`.

Useful but incomplete observations include:

- ID `0x007e`, payload length 31: a packed per-bit DQ-related array; older notes describing “32 values” should not be read as 32 payload words.
- ID `0x0104`, length 1: emitted in loops over a 128-byte array; 1,024 occurrences were captured.
- IDs `0x00b1` and `0x011a`: pack eight bit results into a byte.
- ID `0x0042`, length 7: per-lane DQ report with an index and VREF/delay-related values.
- IDs `0x01e0` and `0x01e9`: frequency/PLL-related reports containing `0x1900` (6400).
- IDs `0x0076` (length 4), `0x0077` (length 3), and `0x0078` (length 3), emitted when `Train2DMisc[0] = 1` and `HdtCtrl = 0x05`: 2D eye contour header (`0x00760004 <pstate> <rank> <dbyte> <lane>`, with `pstate = 0`, `rank = 0..1`, `dbyte = 0..3`—`0..1` on Channel A and `2..3` on Channel B—and `lane = 0..8`, giving `72` contours per stage pass), followed by 64 row-slice messages (`0x00770003 <left_edge> <right_edge> <vref_step>` for `vref_step = 0..63`, where `<left_edge>` / `<right_edge>` are 7-bit delay bounds `0..127`, or `0x7f, 0x00` on rejected slices with `right - left < 5`), and concluded by a 3-word optimizer summary (`0x00780003 <vref_seed> <vref_row_opt> <delay_opt>`). Across two controllers on the reference 6400 MT/s board, a full run emits **1,296 contours** (`2 controllers × 9 stage passes [4 initial RdDQS 0x006d0000 + 1 WrDq 0x00730000 + 4 final RdDQS 0x006d0000] × 72`) with:
  - horizontal eye opening `right - left` between **70 and 124 delay taps** (median **102 taps**);
  - vertical eye opening between **21 and 32 voltage levels** out of 32 (median **27 levels**);
  - horizontal contour midpoint `(left + right) / 2` between **37.4 and 77.9 taps** (median **62.5 taps** across both controllers). On the 9th (final `RdDQS`) stage pass of each controller, `<delay_opt>` (`X_opt` in `0x0078`) is written **directly** into `CSR[0x01<dbyte><lane>4e]` (even DQS beat) and `CSR[0x01<dbyte><lane>4f]` (odd DQS beat)—for example, `0x33` (`51` taps) on `DDR0` `(rank=0, dbyte=0, lane=0)` vs. `0x34` (`52` taps) in `phypara`, and `0x40` (`64` taps) on `DDR1` `(rank=0, dbyte=0, lane=0)` (whose higher per-lane delays pull the two-controller aggregate median up to `62.5` taps). Note also that reducing `Train2DMisc[7:6]` from 2 seeds (`0`) to 1 seed (`1`) reduces training time by ~342 ms while producing identical `CSR[0x4e]`/`0x4f` centers within run-to-run noise.

Payload schemas for most IDs remain unknown. Do not use these inferred meanings as acceptance inputs.

Observed firmware safeguards include a PHY signature/version check, a diagnostic when a useful window is smaller than 12 (not necessarily fatal), and a diagnostic after 64 intervals without valid samples. Their presence does not establish a universal margin threshold or retry policy.

## Completion, failure, and acceptance

### Observed reference behavior

- Enabled stages are selected by `SequenceCtrl`; the PMU emits major `0x07` on normal completion and `0xff` on its fatal path.
- `CsTestFail=0` means no rank failure was reported; nonzero means at least one rank failed.
- The host collects message, PHY-parameter, and ACSM results after the PMU phase.
- Single-point comparisons require `CSR[0x01<dbyte><lane>b7] == 0` across all `CSR[0x020027] + 1` bursts, 2D contour slices with `right - left < 5` are rejected as `(127, 0)`, and enabled stages execute a fixed pass schedule without a dynamic PMU retry counter; however, no post-training minimum acceptance floor is enforced on the four reported margin bytes (`RxClkDly_Margin`, `VrefDac_Margin`, `TxDqDly_Margin`, `DeviceVref_Margin`) by the PMU itself.
- The reference error-return path is inconsistent and is not reliable acceptance evidence; see `08-mailbox-and-streaming.md`.

### Recommended acceptance for a new implementation

This is new policy, not recovered reference behavior:

1. Require normal completion, no PMU timeout/protocol error, and `CsTestFail=0` for every populated rank.
2. Verify that every enabled stage produced all required live CSR, MR, message, PHY-parameter, and ACSM results.
3. Choose explicit per-margin minima from PHY/DRAM documentation and board signal-integrity validation. Record the actual margins with the result. Until those minima are established, report margins as diagnostic data rather than inventing a numeric pass threshold.
4. Bound retraining by iteration count and time. Fail if no passing region exists, results do not converge, or a platform margin minimum is not met.
5. Revalidate when data rate, topology, electrical parameters, firmware/result format, or operating corners change.
6. Run the post-activation memory smoke test independently. A wide reported eye does not prove DDRC address mapping is correct; a smoke-test pass does not prove adequate signal margin.

### Concrete three-level eye acceptance model (recommended design)

Because the reference firmware's internal numeric thresholds are not part of the external hardware contract, a clean-room PMU training implementation should structure candidate and eye evaluation into three explicit levels:

1. **Level 1 — Single-point evaluation `(delay, vref)`**:
   - Program the candidate delay tap and VREF code on the target channel/rank/lane and wait for DAC/DLL settling.
   - Execute `N = base_samples * 2^(BitTimeControl & 0x7)` transfers using patterns that stress inter-symbol interference and simultaneous switching output (for example alternating `0xaa`/`0x55`, walking-1, and walking-0 patterns, with `base_samples >= 64`).
   - Require **zero bit errors** across all `N` comparisons for a candidate point to be classified as `PASS`.
2. **Level 2 — Contiguous passing window and center selection**:
   - Along a 1D delay scan at fixed VREF, identify the longest contiguous run of `PASS` taps `[d_left, d_right]`, discarding isolated 1–2 tap islands caused by noise.
   - Require a minimum window width `W = d_right - d_left + 1 >= W_min` (for example `W_min >= 8` delay taps for DQ and `>= 6` taps for CA/CS) and a minimum vertical opening `H >= H_min` (for example `>= 5` VREF steps in 2D scans). Note that the reference firmware emits a non-fatal warning when a window is narrower than 12 steps.
   - Select the midpoint `d_center = (d_left + d_right) / 2` in 1D, or the point maximizing `delay_margin * delay_weight + voltage_margin * voltage_weight` inside the passing interior in 2D.
3. **Level 3 — Final group margin verification and bounded retry**:
   - Compute the four per-rank minimum margins (`RxClkDly_Margin`, `VrefDac_Margin`, `TxDqDly_Margin`, `DeviceVref_Margin`) as `min_lane min(c - L, R - c)`.
   - Verify that every populated rank satisfies `RxClkDly_Margin >= M_rx_min`, `TxDqDly_Margin >= M_tx_min`, `VrefDac_Margin >= M_vref_min`, and `DeviceVref_Margin >= M_dvref_min` (starting with conservative floors such as `>= 4` delay steps and `>= 2` VREF steps, refined by thermal/voltage corner testing).
   - If any rank/lane fails Level 2 or Level 3, allow at most `R_max` retraining iterations (for example `R_max = 3`, unless `DisableTrainingLoop` is set). If still failing, set the rank's bit in `CsTestFail` (`0x0f`), pulse `0x90040238` (`4 -> 0`), and emit fatal mailbox code `0x000000ff`.

## Unresolved details

The hardware training contract is closed for single-P-state LPDDR5 bring-up (`DevInit`, ACSM `hw[0..7]` / `S0..S7` encoding, `BitTimeControl` burst count, zero-error `b7` evaluation, 2D optimizer and `CSR[0x4e/4f]` / `CSR[0x10..13]` commit, `PHY DCA` `0x01<d>062..65` calibration, and odd-P-state `0x110000` parity banking). Only non-blocking characterization items remain:

- full payload schemas for the remaining non-contour diagnostic streaming IDs;
- multi-P-state runtime switching sequences (`FCDfi*AcsmStart != 0` and `CSR[0x0a0000]` frequency-change SRAM tables, unused by K3 firmware);
- physical tap-to-picosecond and DAC-code-to-millivolt conversion curves across voltage and temperature corners.
