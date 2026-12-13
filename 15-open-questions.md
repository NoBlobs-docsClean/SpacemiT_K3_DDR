<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[← Previous: Validation & Measurements](14-validation-and-current-status.md) | [Index](README.md#reading-order-and-contents) | [Next: Flash, Build & Recovery →](16-flash-build-and-recovery.md)

# Open questions and specification gaps

## Scope

This chapter catalogs the structural, behavioral, and hardware details that are **not** established by this specification. An independent implementation team must treat these items as open engineering questions to be resolved through controlled hardware experimentation or memory datasheets—never by consulting proprietary vendor firmware source code or binaries.

---

## WrLvl and RDC follow-up at 6400 MT/s

- **AK1.** The [feedback sequence and MR18 pairs](appendix-wrlvl-rdc.md#ak1)
  cover both ranks. Confirm the rank-one Part A payload and the full
  Part B words for the measured 376-slot window. A change in feedback
  alone does not demonstrate Part B lock.
- **AJ2.** The [slot 210 experiment](appendix-wrlvl-rdc.md#diagnostic)
  isolated a timing effect after the programmed stop. Validate the
  four-halfword clear on the independent ten-slot implementation for
  both ranks. Check passing taps separately from elapsed time and poll
  counts. The internal latch and fetch behavior remains undetermined.

## Resolved structural facts (for historical clarity)

Several questions that were open in early hardware bring-up are now **fully resolved**:

1. **Second DDR controller base address (Resolved)**: The K3 SoC exposes two complete controller instances: Instance 0 at `DDRC = 0xcb000000`, `CFG = 0xcb600000`, `DPHY = 0xcb800000` and Instance 1 at `DDRC = 0xcc000000`, `CFG = 0xcc600000`, `DPHY = 0xcc800000` (see [02-addressing-and-access.md](02-addressing-and-access.md)).
2. **Exact `phypara` serialization order and segment start offsets (Resolved)**: The 5170 halfwords collected after training and restored during quickboot follow the exact 69-segment table documented in [appendix-phypara-order.md](appendix-phypara-order.md), including the non-zero starting offsets on sequential segments 48 (`start_offset = 46`), 54 (`292`), and 55 (`395`), yielding 5,170 unique CSR indices.
3. **Per-stage CSR write attribution and `DevInit` vs. full-training diff (Resolved)**: `SequenceCtrl` stage sweeps (`0x0000` through `0x125f`) established the exact runtime and CSR footprint of every training stage, the origin classification of all 5,170 `phypara` entries (including the 107 `CHANGED` entries and 72 `CSR[0x4e]`/`CSR[0x4f]` read-eye centers), the two-tier `delay_dfi_clks` / `delay_ps_or_clks` timing model, the `DevInit` group `0x02` clock-period calibration and frequency-bucket formula (`DRAMFreq / DfiFreqRatio` → `0x7353` / `0x0073`), the `CSR[0x020031]` ACSM sequencer enable, and the `0x80000400`–`0x800009a3` host-loaded DMEM parameter layout (see [07-training-behavior.md](07-training-behavior.md), [09-training-results.md](09-training-results.md), and [12-arc-execution-environment.md](12-arc-execution-environment.md)).
4. **2D eye contour streaming format (`0x0076` / `0x0077`) and PHY ODT/drive response curves (Resolved)**: Enabling `Train2DMisc[0] = 1` with `HdtCtrl = 0x05` streams 1,296 2D eye contours (`0x00760004` header + 64× `0x00770003` row slices), and sweeping PHY TX drive strength (`0x01<r>040`) and RX ODT (`0x01<r>048`) established the pass/fail step function (`<= 40 Ω`) and monotonic eye-width curve (`42` to `106` taps; see [04-parts-topologies-and-timings.md](04-parts-topologies-and-timings.md)).
5. **PHY hardware version (`CSR[0x0c00ee]`), signature canary (`0x00f26745` at `CSR[0x09002e]`/`0x09002f`), and `PmuRevision = 0x2409` (Resolved)**: At startup, the PMU decodes `CSR[0x0c00ee] & 0x0fff` (`ARC 0x901801dc`) into `phy_ver` (`8`–`10` on K3), writes the 32-bit signature canary `0x00f26745` (`0x6745`, `0x00f2`) to the 16-bit registers `CSR[0x09002e]`/`0x09002f` (`ARC 0x9012005c`/`0x9012005e`), reads them back and verifies the expected words `0x6745` / `0x00f2` (aborting with `0x000000ff` on mismatch), and writes `PmuRevision = 0x2409` to `0x80000002` (see [07-training-behavior.md](07-training-behavior.md) and [12-arc-execution-environment.md](12-arc-execution-environment.md)).
6. **Absence of LPDDR5 `MRR` readback in the PMU firmware (Resolved)**: The PMU firmware never issues LPDDR5 Mode Register Reads (`MRR`) and contains no `MRR` readback CSR path; all mode-register interactions use `MRW` and `MPC` bursts through the ACSM sequencer.
7. **Hardware transfer-and-compare engine, 2D eye centroid/margin calculation, general 8-halfword ACSM command encoding, and per-stage hardware CSR flows (Resolved)**: Data comparison during sweeps runs entirely in PHY hardware via pattern generator setup (`CSR[0x07f061..64] = 0xffff`, per-lane `CSR[0x07<lane>024..2b] = 0x5a3c`, Pass 1 `CSR[0x07f011] = 0x0016` / `CSR[0x07f060] = 0x0088` vs. Pass 2 `CSR[0x07f011] = 0x0010` / `CSR[0x07f060] = 0x008c` at `DfiFreqRatio == 4`, `CSR[0x07f065] = 0x0000`, `CSR[0x07f0d6/d7] = 0x0100`, with `CSR[0x0200c0] = CSR[0x0200c1] = 0` on K3 LPDDR5 where `CSR[0x010009] == 0`), PLL clock state (`CSR[0x0200f8] = 0`, `CSR[0x0200a2][1:0] = 2`, outside `phypara` and requiring explicit re-assertion after quickboot/direct-clock mode), active `CSR[0x0100be] = 1` / `CSR[0x01<r><l>80] = 0`, DRAM pattern MRs (`MR20[5:0]` preserved, `MR33 = 0x3c`, `MR34 = 0x5a`, `MR31 = MR32 = 0x00` or `byte[0x800000e6]`), `MR46 = 0x04 -> 0x00` gated by `CSR[0x01f001]`, ACSM entry-`200` (`CSR[0x041320..]`) per-rank write-then-read bursts (`0x001c`/`0x0060` followed by `0x002c`/`0x0020`), outer `CSR[0x01<dbyte><lane>4e/4f]` scan + inner `CSR[0x01<dbyte>fb5]` / `CSR[0x01<dbyte>f10..13]` (or `0x26..29` for `WrDq`) scan, boolean hardware pass/fail reads (`CSR[0x01<dbyte><lane>b7]`, `0 == PASS` across all 4-state longest-contiguous-window tracking states), per-dbyte sticky clears (`CSR[0x01f0bb] = 0x03ff -> 0` between bursts), 2D centroid `(X_c, Y_c)` weighting (`Train2DMisc[12:11]`), minimum-margin accumulation (`0x037`–`0x03e`/`0x052`–`0x059`), general `8`-halfword ACSM command descriptor encoding (`hw[0..7]`), execution order (`SequenceCtrl` + `DisableTrainingLoop`), and host DMEM re-access between PMU runs (`0xd0099`/`0xd0000`/`0xc0080`) are specified in [07-training-behavior.md](07-training-behavior.md), [11-quickboot.md](11-quickboot.md), and [12-arc-execution-environment.md](12-arc-execution-environment.md).
8. **`BitTimeControl` burst-repeat formula, zero bit-error tolerance, narrow-row invalidation, and fixed stage pass schedule (Resolved)**: `CSR[0x020027]` encodes `N - 1` extra burst repetitions (`0x000f` = `16 = 2^4` bursts on K3 where `MsgMisc[2] == 0` whenever `B = BitTimeControl & 7 == 0` or the stage mode is outside `{4..8, 17, 18}`; `(1 << B) - 1` = `2^B` bursts for `B = 1..7` inside `{4..8, 17, 18}`), `CSR[0x01<dbyte><lane>b7] != 0` is unconditionally `FAIL` (`0` bit-error tolerance in all modes), 2D contour slices with `right - left < 5` are marked `(127, 0)` and discarded while `0`/`127` borders are retained without inward clamping, and `DisableTrainingLoop` (`0x80000102`) acts purely as a stage-skip bitmask with no dynamic PMU retry counter (see [07-training-behavior.md](07-training-behavior.md)).
9. **Complete `0x0076` / `0x0077` / `0x0078` contour schema, `Train2DMisc[10]` optimizer selection, and direct `CSR[0x4e/4f]` & `CSR[0x10..13]` commit (Resolved)**: `0x00760004` carries `<pstate> <rank> <dbyte> <lane>` (`dbyte = 0..3`, yielding `72` contours per stage pass × `9` passes [`8` `RdDQS` `0x006d0000` + `1` `WrDq` `0x00730000`] × `2` controllers = `1,296` total), `Train2DMisc[10] == 0` selects the inscribed-diamond margin optimizer (default on K3; `== 1` selects weighted centroid), and `0x00780003` emits `<vref_seed> <vref_row_opt> <delay_opt>` where `<delay_opt>` (`X_opt`) is written directly without offset into `CSR[0x01<dbyte><lane>4e]` and `CSR[0x01<dbyte><lane>4f]` on the final `RdDQS` pass while `vref_seed + Y_opt` packs into `CSR[0x01<dbyte><lane>10..13]` (see [07-training-behavior.md](07-training-behavior.md), [08-mailbox-and-streaming.md](08-mailbox-and-streaming.md), and [appendix-streaming-catalog.md](appendix-streaming-catalog.md)).
10. **Physical `64/64`-bit `(controller, dbyte, lane, 0x4e/0x4f)` to CPU 64-bit word mapping (Resolved)**: Measured on K3 hardware via isolated single-beat `0 -> 1 -> 0` cache-line pulses (`106/106` exact bit flips): physical address bit `8` (`addr & 0x100`) selects Controller 0 (`0`) vs. Controller 1 (`1`) on 256-byte interleave boundaries; `CSR[0x01<dbyte><lane>4e]` controls the **even DQS beat** at bit `8 * dbyte + lane` (`bits 0..31`) and `CSR[0x01<dbyte><lane>4f]` controls the **odd DQS beat** at bit `32 + 8 * dbyte + lane` (`bits 32..63`) for `dbyte = 0..3`, `lane = 0..7`; `lane 8` is DBI/DMI; and Rank 0 (`+0`) and Rank 1 (`+8 GiB`) share the same physical DQ pins (see [02-addressing-and-access.md](02-addressing-and-access.md)).
11. **Complete ACSM `hw[0..7]` / `S0..S7` SRAM packing and JEDEC JESD209-5 `CA[6:0]` command table (Resolved)**: Both full training and quickboot share identical `hw[0..7]` builders (`hw[7]` carrying paired second-subcycle commands `0x0d`, `0xd0`, `0x08`, `0x80` and duration flags `0x0100`/`0x0200`/`0x0400`/`+0x1000`) and `S0..S7` 8-halfword SRAM packers at `CSR[0x041000 + 8 * entry]`, with `CA[6:0]` following JEDEC JESD209-5 (`0x1c/2c/4c` `CAS WS_WR/RD/FS`, `0x20` `RFF`, `0x60` `WFF`, `0x50` `RDC`, `0x28` `SRX`, `0x38` `REF`, `0x40` `PDE`, `0x58` `MRW-1`, `0x68` `SRE`, `0x78` `PRE`, bit 7 `0x80` ACSM control flag), verified live on hardware (`801c 00d0 0000 0010` + `8060 0084 0000 7f10`; see [07-training-behavior.md](07-training-behavior.md)).
12. **`PHY DCA` CSR footprint, odd-P-state `0x110000` parity banking, and host-supplied custom AC settings (Resolved)**: `PHY DCA` (`SequenceCtrl[7]`/`[8]`) writes `CSR[0x01f007 | pstate_bank] = 1` and calibrates the 16 per-dbyte/per-rank duty-cycle registers `CSR[0x01<dbyte>0<0x62+rank>]` and `CSR[0x01<dbyte>0<0x64+rank>]` (`6,935 ms` at `SequenceCtrl = 0x12df`, moving them from resting `0x0366` to `0x0339`–`0x0393`); `pstate_bank = (Pstate & 1) << 20` (`Pstate[7] == 0`) maps odd P-states to `CSR[0x11xxxx]` (verified inactive under K3's even `Pstate = 0x30`); and custom AC slew/impedance settings come only from host message-block inputs (`EnCustomSettings`, `LS_Tx*` at `0x0f4`–`0x0fb`) (see [02-addressing-and-access.md](02-addressing-and-access.md) and [07-training-behavior.md](07-training-behavior.md)).
13. **Complete quickboot Pass 3 `3,502`-halfword serialization, `0x5aa00` `.data` window contract, natural hardware quickboot, and `0xa0000` P-state SRAM condition (Resolved)**: Pass 3 (`3,502` halfwords, indices `1668..5169`) matches Segments `#38..#68` of [appendix-phypara-order.md](appendix-phypara-order.md) `3,502 / 3,502` (`0` divergences); the host loader decompresses the quickboot firmware's own `.data` image at `0x5aa00` (`ARC 0x80005400`) without patching individual fields inside it (the only dynamic host-to-PMU DMEM inputs are the Message Block at `0x58000` and serialized `phypara` at `0x58200`–`0x59631`); natural cold quickboot completes in `9 ms` with live `CSR[0x02004e]` DLL recalibration and `0` errors across Rank 0 and `+8 GiB`; and `CSR[0x0a0000]` P-state SRAM is not accessed during quickboot and is written in full training only when `FCDfi0AcsmStart`/`FCDfi1AcsmStart` != 0 (see [11-quickboot.md](11-quickboot.md) and [appendix-phypara-order.md](appendix-phypara-order.md)).
14. **Host in-SPL `test_pattern` hang root cause (`CSR_PMAADDR8` + D-cache) and empirical `4800 MT/s` hardware baseline (Resolved)**: Accessing `0x102000000` inside `UCLASS_RAM` probe hung because `CSR_PMAADDR8` remained `0x40000000` (`1 GiB`) until `restore_ddr_pma_attribute()` set `0x440000000` + `sfence.vma` with D-cache enabled (`APMU + 0x4e8 == 0`); and full hardware training at `4800 MT/s` (`7,469 ms`) measured `CSR[0x02004e] = 0x0009` (`12 * 4800 / 6400`), unchanged `CSR[0x020012] = 0x7353` / `0x020186 = 0x0073` buckets (`f_lo = 1200` in `800..1799`), UI-interpolated `0x4e/0x4f` medians `63.5 / 62.0` taps, and wider eye margins (`RxClkDly_Margin = 48–49` taps; see [04-parts-topologies-and-timings.md](04-parts-topologies-and-timings.md), [06-full-initialization.md](06-full-initialization.md), and [14-validation-and-current-status.md](14-validation-and-current-status.md)).

---

## Remaining open engineering questions

### 1. DDRC timing derivation for non-reference parts (host side)

Host-side DDRC timing registers depend on the selected LPDDR5 part, rank count, x8/x16 organization, and data rate (`4800` or `6400` MT/s). For parts other than the reference `MT62F2G32D4DS`, host timing values must be derived from the LPDDR5 device datasheet (`ceil(ns * rate / 2000)`) and validated on hardware.

### 2. Payload schemas for remaining non-contour diagnostic streaming IDs

The streaming wire framing (`header = (id << 16) | len` followed by `len` 32-bit payload words), the complete 2D eye contour family (`0x0076` header, `0x0077` row slice, `0x0078` optimizer summary, and `0x006d`/`0x0073` stage banners), and selected diagnostic IDs (`0x007e` 31-word array, `0x0104` 128-byte sweep, `0x00b1`/`0x00b4`/`0x011a` packed 8-bit lane masks, `0x01e0`/`0x01e9` frequency reports) are established (see [08-mailbox-and-streaming.md](08-mailbox-and-streaming.md) and [appendix-streaming-catalog.md](appendix-streaming-catalog.md)). Payload field schemas for the remaining informational debug IDs remain uncataloged and must not be relied upon for host control flow.

### 3. Major stage byte to training-phase mapping

A full-training capture emits the major message sequence `0d 00 01 02 fd 06 01 02 fd 04 03 09 07`. While the high-level milestone grouping (`0x0d` entry, `0x00 0x01 0x02 0xfd` initial pass, `0x06 0x01 0x02 0xfd` retraining pass, `0x04 0x03 0x09` eye/DCA/CA optimization, `0x07` completion) is documented in [08-mailbox-and-streaming.md](08-mailbox-and-streaming.md), the intermediate stage codes are passed dynamically at runtime and should be treated as informational progress items.

### 4. Multi-P-state runtime switching (`FCDfi*AcsmStart != 0` and `CSR[0x0a0000]`)

All K3 LPDDR5 profiles operate in a single P-state (`Pstate = 0x30`, `FCDfi0AcsmStart = FCDfi1AcsmStart = 0`), leaving multi-P-state SRAM (`CSR[0x0a0000]`) unpopulated and the odd-P-state shadow bank (`CSR[0x110000]`) inactive at runtime. Hardware frequency-change sequences that populate `CSR[0x0a0000]` and switch dynamically between even and odd P-states remain unexercised on K3 hardware.

### 5. Temperature derating curves and physical tap/DAC unit calibration

DDRC derating registers (`0x00b04`–`0x00b08`, `0x10104`–`0x10108`) exist in the host controller map, and 6400 MT/s thermal captures (`E` / `G` / `K` in [14-validation-and-current-status.md](14-validation-and-current-status.md)) show `<= ~1.3`-tap static eye-center drift under external heating, but closed-loop MR4 temperature-derating transitions and exact picosecond-per-tap / millivolt-per-DAC conversion curves across voltage and temperature corners remain to be characterized with oscilloscope/corner instrumentation.

---

## Policy for handling open questions in a clean-room implementation

- **Separate measured facts from assumptions**: Document clearly in code comments whenever a timeout, margin floor, or retry count is an implementation choice rather than a hardware requirement.
- **Treat unknown message codes and reserved bytes as opaque**: Log unknown major/streaming IDs without aborting, and preserve all 320 message-block bytes and 5170 `phypara` halfwords without filtering or reordering.
- **Close gaps by hardware measurement**: Validate any new timing calculation, eye-margin threshold, or host memory test through controlled bench experiments (recording artifact hashes, topology, and serial logs) rather than assuming Linux login or benchmark speed implies full calibration equivalence.

## Related chapters

- [04-parts-topologies-and-timings.md](04-parts-topologies-and-timings.md)
- [07-training-behavior.md](07-training-behavior.md)
- [08-mailbox-and-streaming.md](08-mailbox-and-streaming.md)
- [13-firmware-behavioral-requirements.md](13-firmware-behavioral-requirements.md)
- [14-validation-and-current-status.md](14-validation-and-current-status.md)
