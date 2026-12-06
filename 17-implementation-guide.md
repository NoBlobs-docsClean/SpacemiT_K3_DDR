<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[← Previous: Flash, Build & Recovery](16-flash-build-and-recovery.md) | [Index](README.md#reading-order-and-contents) | [Next: Appendix: Message Block Fields →](appendix-message-block-fields.md)

# Firmware implementation and bring-up guide

> **Scope note:** Architectural rules, register addresses, and hardware constraints in this chapter cross-reference the normative chapters ([02-addressing-and-access.md](02-addressing-and-access.md)–[13-firmware-behavioral-requirements.md](13-firmware-behavioral-requirements.md)). Module boundaries, bring-up milestones, and low-level contracts are **recommended clean-room engineering patterns**, not mandatory vendor conventions.

## Recommended modular architecture

### 1. Host-side DDR bootloader (`SPL`) modules

Keep hardware tables separated from control flow so new memory parts or electrical corners can be tuned in data without changing driver logic:

```text
ddr_host/
  ddr_params.h      SoC base addresses, supported rates, part table, electrical policy
  ddr_clock.c       CFG/DPLL programming and lock polling (CFG + 0x1c bit 0)
  ddr_ddrc.c        DDRC timings, refresh, ZQ, address map (SAR/ADDRMAP), 5 host ports
  ddr_phy.c         16-bit indexed CSR access (DPHY_BASE + 4*i), pre/post tables, mux/reset
  ddr_pmu.c         IMEM/DMEM loading, MICRO_RESET (9 -> 1 -> 0), bounded mailbox loop
  ddr_train.c       9-stage full training and quickboot orchestration (DDR0 then DDR1)
  ddr_result.c      69-segment phypara (5170) + ACSM (4096) collection, DDRT envelope, CRC-32
  ddr_test.c        Non-destructive 0x4000-byte pattern/complement verification (with PMA/D-cache)
```

### 2. Independent ARC PMU firmware modules

An independent PMU firmware can be built as a single clean C23 codebase producing either the full-training IMEM image (`<= 64 KiB`) or the standalone quickboot IMEM image (`<= 26,624 B` to fit the reference host decompression buffer):

```text
pmu_fw/
  startup.S         Reset branch at 0x0 -> startup at 0x1fc, sp = 0x80010000, zero own .bss
  pmu_firmware.ld   IMEM at 0x0 (entry 0x1fc), .data/.bss at 0x80004000+, stack top 0x80010000
  pmu_libcalls.c    Compiled WITHOUT -flto: __muldi3 (mpymu/mpyu), __udivsi3 (divu), __divsi3 (divs)
  pmu_hw.h          volatile uint16_t / uint8_t CSR & DMEM helpers, AUX lr/sr wrappers
  pmu_rtc.c         AUX 0x103..0x105 64-bit RTC timer, delay_dfi_clks(), delay_ps_or_clks()
  pmu_mailbox.c     16-bit mailbox handshake (0x90180008/64/66/68), major & streaming framing
  pmu_acsm.c        ACSM hw[0..7] -> S0..S7 packer, MRW/MPC/NOP/training burst builder
  pmu_devinit.c     DevInit Phases 0–6 (canary, clock shift, DQ/DRAM reset, Step 3.6, period cal)
  pmu_stages.c      WrLvl, RxEn, RdDQS (1D/2D), WrDq (1D/2D + fallback), DRAM/PHY DCA, MxRdLat, LPCA
  pmu_eye2d.c       64-row contour builder, narrow-row (<5) rejection, inscribed-diamond & centroid
  pmu_quickboot.c   Standalone quickboot flow: Pass 1 (860) -> Pass 2 (808) -> MRW -> DLL -> Pass 3 (3502)
```

---

## Essential ARC PMU low-level building blocks

### 1. Linker placement and startup contract (`0x1fc` entry, `.bss` at `0x80004000`)

The K3 PMU hardware requires the reset vector at `0x0` to branch to startup at **`0x1fc`**, with `sp = 0x80010000` and `.bss` placed at or above **`0x80004000`** so startup never zeroes the Message Block (`0x80000000`–`0x8000013f`) or `phypara` (`0x80000400`–`0x80002c63`):

| Region / Section | Start Address | Size / Limit | Requirement |
|---|---:|---:|---|
| Reset entry (`.reset`) | `0x00000000` | — | Branches directly to startup at `0x000001fc` |
| Effective startup (`.start`) | `0x000001fc` | — | Sets `sp = 0x80010000`, zeroes firmware-owned `.bss`, jumps to main |
| Code & constants (`.text`, `.rodata`) | `0x00000000` (IMEM) | `<= 64 KiB` (`<= 26,624 B` for quickboot) | Compiled and linked with `-mcpu=em -mrf16` |
| Firmware `.data` / `.bss` | `0x80004000` (DMEM) | `<= 40 KiB` (`0x80004000`–`0x8000dfff`) | Avoids low DMEM (`0x80000000`–`0x80002c63`) and scratch (`0x8000e000`–`0x8000e0ff`) |
| Stack | `0x80010000` (top) | Grows downward | Must remain above `.bss` |

### 2. Mandatory `volatile` 16-bit CSR and 8/16-bit DMEM access contract

Every access to `0x90xxxxxx` (PHY/mailbox CSRs) and `0x8000xxxx` (DMEM) must be `volatile` and match the exact hardware bus width:

| Target | ARC Address Formula | Required Width | Bus / Instruction Requirement |
|---|---|---|---|
| PHY / Mailbox CSR (`csr_idx`) | `0x90000000 \| (csr_idx << 1)` | **16-bit** (`volatile uint16_t`) | Always emit 16-bit `ldh` / `sth`; 32-bit accesses stall or corrupt adjacent registers |
| Message Block byte field (`byte_off`) | `0x80000000 + byte_off` | **8-bit** (`volatile uint8_t`) | Byte-wide loads/stores for 1-byte fields |
| Message Block / `phypara` halfword (`byte_off`) | `0x80000000 + byte_off` | **16-bit** (`volatile uint16_t`) | Halfword-wide loads/stores; never use 32-bit writes |

### 3. Hardware 64-bit RTC timer contract (`AUX 0x103..0x105`)

Always access the ARC RTC through real **`lr` / `sr` auxiliary register instructions** (never memory loads/stores):

- **Atomic 64-bit read**: read `AUX 0x105` (high word `hi1`), read `AUX 0x104` (low word `lo`), then re-read `AUX 0x105` (`hi2`); repeat until `hi1 == hi2` to handle 32-bit rollovers cleanly, forming `(hi1 << 32) | lo`.
- **Short-delay threshold (`delay_dfi_clks(dfi_clks, shift)`)**: compute `ticks = (dfi_clks + 1) >> shift`.
  - If `ticks < 16`, perform a single dummy 16-bit read of `CSR[0x020024]` and return.
  - Otherwise, if `(AUX[0x103] & 1) == 0`, enable the RTC by writing `2` then `1` to `AUX 0x103`; record `deadline = rtc_read64() + ticks` and spin until `rtc_read64() >= deadline`.

### 4. Global `libgcc` arithmetic overrides (compile **without** `-flto`)

Compile the arithmetic override translation unit with `-mcpu=em -mrf16 -mmpy-option=wlh5 -mdiv-rem -mno-sdata -Os` (explicitly **without** `-flto`) so LTO cannot discard the global replacements and no call to broken full-register `libgcc` helpers survives link time:

| Symbol | Required Hardware Implementation |
|---|---|
| `__muldi3` (64×64 → 64-bit multiply) | Decompose operands into `(ah, al)` and `(bh, bl)`; compute `lo = mpyu(al, bl)` and `hi = mpymu(al, bl) + mpyu(al, bh) + mpyu(ah, bl)` using ARC `mpyu` / `mpymu` instructions |
| `__udivsi3` (32-bit unsigned divide) | Emit hardware `divu` instruction |
| `__divsi3` (32-bit signed divide) | Emit hardware `div` instruction |

---

## Incremental bench bring-up roadmap (M0 → M7)

Validate each milestone on hardware (via non-destructive FDL `fastboot stage FSBL.bin && fastboot continue`) before advancing to the next:

| Milestone | Scope | Hardware verification gate |
|---|---|---|
| **M0 — ARC execution & mailbox** | Minimal `0x1fc` startup + 16-bit mailbox `0x07` + `0x90040238` (`1 -> 0`) pulse | Host receives `0x07` cleanly on both `DDR0` and `DDR1` with `0` `r16`–`r25` instructions in `objdump` |
| **M1 — `DevInit` (`SequenceCtrl = 0x0001`)** | Phases 0–6: `CSR[0x0c00ee]` decode, `0x00f26745` canary, DQ/DRAM/PLL reset (`400 µs` wait), `Step 3.6`, period-counter strobe (`0x0200e3` bit-10 falling edge), `0x020012 = 0x7353`, `0x020186 = 0x0073`, `MRW` + `ZQCAL MPC` | `CSR[0x02000a] = 0x007e..0x0086`, `CSR[0x01<r>0ad] = 2`, `CSR[0x01<r>0af] = 0x38..0x40`, `CSR[0x020060] = 3`, `CSR[0x020011] = 0x006f`, ~15 ms |
| **M2 — `WrLvl` + `RxEn` (`0x0007`)** | Per-dbyte WCK/CK leveling (`0x01<d>f<0x2a+r>`) + receive-enable gate sweep (`0x01<d><l>aa` → `0x24+r`) | `CSR[0x01<d>00c/0d]` and `0x01<d><l>24..25` populated; ~28 ms |
| **M3 — `RdDQS` 1D & 2D (`0x000f`)** | Entry-200 ACSM `CAS(WS_WR)`/`WFF` + `CAS(WS_RD)`/`RFF` burst, `MR46 = 0x04 -> 0x00`, `b7 == 0` / `bb = 0x03ff -> 0`, 64-row contour + 2D optimizer | All 72 `CSR[0x01<d><l>4e/4f]` move away from `0x35` (`~45..77` taps), `RxClkDly_Margin` / `VrefDac_Margin` populated; ~3.5 s |
| **M4 — `WrDq` 1D & 2D (`0x001f`)** | Write DQ delay + DRAM VREF (`MR14`/`MR15`) sweeps + non-sweeping fallback (`WrLvl + 0x20`) | `TxDqDly_Margin`, `DeviceVref_Margin`, `TrainedVREFDQ`/`U` populated; ~4.4 s |
| **M5 — `DRAM DCA`, `MxRdLat`, `LPCA` (`0x125f`)** | Full stage mask (+ optional `PHY RdDCA` `0x12df` for `0x01<d>062..65`) | Full training completes in ~5.6 s (`0x125f`), `CsTestFail == 0`, per-lane `4e/4f` within `±3` taps avg of reference |
| **M6 — Activation, smoke test & `DDRT` persistence** | Host `phypara` (5170) + ACSM (4096) collection, DDRC activation (`stat[1:0] == 01`), `CSR_PMAADDR8 = 0x440000000` + `sfence.vma` + D-cache `0x4000`-byte test, CRC-32 `DDRT` write | 0 memory errors across `DDR0` (`+0`) and `DDR1` (`+0x100`) and both ranks (`+0` and `+8 GiB`); envelope readback CRC matches |
| **M7 — Standalone Quickboot** | Pass 1 (`860`) → Pass 2 (`808`) → pre-reset CSRs → DRAM reset/MRW (`MR40/37 = 0x40`) → direct-clock switch → DLL recalibration (`0x02f049`/`e0`/`c3`, sample `0x0200cf` while `0x02f0e0 == 1`) → Pass 3 (`3502`) | Natural cold quickboot completes in ~9 ms with 0 errors and 0 8-byte shift at Rank 0 and `+8 GiB`, booting OS cleanly |

---

## Top 10 bring-up pitfalls to avoid

1. **Host index vs. byte offset confusion**: DDRC/CFG use byte offsets; DPHY uses 32-bit word indices (`DPHY_BASE + 4 * i`); ARC uses byte addresses (`0x90000000 + 2 * i`). Never mix them.
2. **32-bit stores on 16-bit DMEM/CSR windows**: Always use `volatile uint16_t` (`ldh`/`sth`); a 32-bit store clobbers the neighboring 16-bit slot or stalls the APB bus.
3. **Forgetting `-mrf16` on the link line with `-flto`**: `LTRANS` silently re-emits `r16`–`r25` instructions that hang the PMU core. Always audit the final ELF with `arc-elf32-objdump -d`.
4. **Inverted `CSR[0x020021]` (`ACSM_DONE`) poll polarity**: `1` means done/idle, `0` means busy—poll `while (csr_read(0x020021) == 0)`.
5. **Omitting the `CSR[0x0200e3]` bit-10 falling edge**: Without `0x0800 -> 0x0c00 -> delay(10) -> 0x0800`, `CSR[0x0300bf]` stays frozen at `0x0240`.
6. **Running `Step 3.6` across lanes `0..8`**: `CSR[0x01<r>0d0..d6]` and `0x01<r>0ad/af` exist only once per rank/dbyte (`l = 0`); looping over `l = 1..8` reads zeros and overwrites `0x01<r>0ad` with fallback `5`.
7. **Omitting PLL re-entry after quickboot/direct-clock mode**: `CSR[0x0200a2]` and `CSR[0x0200f8]` are not in `phypara`; standalone `RdDQS` sweeps must assert `CSR[0x0200f8] = 0` and `CSR[0x0200a2][1:0] = 2`.
8. **Host smoke test before `CSR_PMAADDR8` expansion or with D-cache off**: In-SPL access to `0x102000000` hangs until `CSR_PMAADDR8 = 0x440000000` + `sfence.vma` and requires D-cache enabled (`flush`/`invalidate`).
9. **Wrong `phypara` serialization order**: Breaks quickboot silently while leaving full training apparently working. Always preserve the exact 69-segment order in [appendix-phypara-order.md](appendix-phypara-order.md).
10. **Reading DPHY/PMU MMIO from Linux (`/dev/mem`)**: Immediately stalls the SoC interconnect and requires a physical power cycle.

## Related chapters

- [07-training-behavior.md](07-training-behavior.md)
- [11-quickboot.md](11-quickboot.md)
- [12-arc-execution-environment.md](12-arc-execution-environment.md)
- [13-firmware-behavioral-requirements.md](13-firmware-behavioral-requirements.md)
- [appendix-acsm-encoding.md](appendix-acsm-encoding.md)
- [appendix-phy-csr-reference.md](appendix-phy-csr-reference.md)
- [appendix-ddrc-timings.md](appendix-ddrc-timings.md)
