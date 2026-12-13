<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[← Previous: Appendix: Streaming Catalog](appendix-streaming-catalog.md) | [Index](README.md#reading-order-and-contents) | [Next: Appendix: PHY & PMU CSR Reference →](appendix-phy-csr-reference.md)

# Appendix: ACSM descriptor and SRAM encoding

## Overview

The PHY **Address/Command State Machine (ACSM)** transmits every LPDDR5 bus command (`MRW`, `MPC`, `CAS`, `WFF`, `RFF`, `RDC`, `SRX`, `REF`, `PRE`, `PDE`, `SRE`, `DES/NOP`) during both full training and quickboot. Both boot flows share the **exact same** 8-halfword logical descriptor (`hw[0..7]`) and 8-halfword SRAM packing (`S0..S7`) at:

- **Host DPHY index**: `0x41000`–`0x41fff` (`4,096` halfwords = `8,192` bytes = `1,024` 4-halfword instruction slots, or `512` 8-halfword pairs)
- **ARC address**: `0x90082000 + 2 * halfword_idx` (`0x90082000 + 16 * pair_idx`)

---

## 1. JEDEC JESD209-5 `CA[6:0]` command table

The low 7 bits (`[6:0]`) of the ACSM command byte match the **JEDEC JESD209-5** LPDDR5 rising-edge `CA[6:0]` command encoding verbatim. Bit `7` (`0x80`) is an internal ACSM control flag rather than a DRAM `CA` pin.

| Code | `CA6..CA0` | LPDDR5 command | Role in training / quickboot |
|---:|---|---|---|
| `0x00` | `0000000` | `DES` / `NOP` | Idle / turnaround / timed wait spacers |
| `0x01` | `0000001` | `RD` | Array read (with column CA payload) |
| `0x02` | `0000010` | `MWR` | Masked write |
| `0x03` | `0000011` | `ACT-2` | Activate second cycle |
| `0x04` | `0000100` | `WR32` | 32-beat write |
| `0x05` | `0000101` | `RD32` | 32-beat read |
| `0x06` | `0000110` | `WR` | Array write |
| `0x07` | `0000111` | `ACT-1` | Activate first cycle |
| `0x08` | `0001000` | `MRW-2` | Mode Register Write second cycle (`0x08 \| ((OP & 0x80) >> 1)`) |
| `0x0c` | `0001100` | `CAS` (`WS = 0`) | Base CAS strobe (`0x1c` = `CAS(WS_WR)`, `0x2c` = `CAS(WS_RD)`, `0x4c` = `CAS(WS_FS)`) |
| `0x18` | `0011000` | `MRR` | Mode Register Read (encoding supported; not invoked by K3 training) |
| `0x20` | `0100000` | `RFF` | Read FIFO (paired with `CAS(WS_RD)` `0x2c` in entry-200 2D sweeps) |
| `0x28` | `0101000` | `SRX` | Self-Refresh Exit (emitted in `Step 6.2` / quickboot tail as `c028 0000 0000 0010`) |
| `0x30` | `0110000` | `MPC` | Multi-Purpose Command (used for ZQ calibration latch `OP = 0x86`) |
| `0x38` | `0111000` | `REF` | Refresh |
| `0x40` | `1000000` | `PDE` | Power-Down Entry |
| `0x50` | `1010000` | `RDC` | Read DQ Calibration (used in 1D `RdDQS` `Pattern in {4, 7}`) |
| `0x58` | `1011000` | `MRW-1` | Mode Register Write first cycle (`MA[6:0]` on falling edge) |
| `0x60` | `1100000` | `WFF` | Write FIFO (paired with `CAS(WS_WR)` `0x1c` in entry-200 2D sweeps) |
| `0x68` | `1101000` | `SRE` | Self-Refresh Entry |
| `0x78` | `1111000` | `PRE` | Precharge |
| `0x80` | `0000000` + bit 7 | `NOP` + ACSM flag | Secondary-slot NOP with ACSM control bit 7 set |
| `0xd0` | `1010000` + bit 7 | `RDC` + ACSM flag | Secondary-slot `RDC` (`0x50`) with ACSM control bit 7 set |

---

## 2. Logical 8-halfword descriptor (`hw[0..7]`)

Before committing to ACSM SRAM, each command pair is assembled as an 8-halfword (`16`-byte) descriptor:

| Field | Byte offset | Meaning |
|---|---:|---|
| `hw[0]` | `+0x0` | **End-of-sequence marker**: `1` when neither continuation flag is set (`0` otherwise); maps to bit `4` (`0x0010`) of SRAM word `S3` |
| `hw[1]` | `+0x2` | Reserved (`0`) |
| `hw[2]` | `+0x4` | Secondary-phase enable flag (`0` or `1`) |
| `hw[3]` | `+0x6` | **Primary command**: rising-edge `CA[6:0]` command code (or `0x0b00 \| ((r & 7) << 12)` for timed NOP waits) |
| `hw[4]` | `+0x8` | **Primary CA/data payload**: falling-edge `MA`/`OP`/column/bank bits (`0` for `RFF`/`WFF`/`SRX`/`PDE`) |
| `hw[5]` | `+0xA` | **2-bit chip-select mask (`cs`)**: `1` = Rank 0, `2` = Rank 1, `3` = broadcast both ranks, `0` = suppressed |
| `hw[6]` | `+0xC` | **Loop / branch control**: `0`, `1`, `2`, or `4`, optionally ORed with `0x03` (loop repeat) and/or `0x08` (branch enable) |
| `hw[7]` | `+0xE` | **16-bit secondary command & duration word** (see §2.1 below) |

### 2.1 `hw[7]` bitfield encodings

| Value / Mask | Role |
|---:|---|
| `0x0000` | None |
| `0x000d` | Secondary command = `0x0d` (`CAS 0x0c + DC0`) in low byte `[7:0]` |
| `0x00d0` | Secondary command = `0xd0` (`RDC 0x50` + ACSM bit 7) in low byte `[7:0]` |
| `0x0d00` | Second-slot command = `0x0d` in high byte `[15:8]` |
| `0x0008` | Secondary command = `MRW-2` (`0x08`) |
| `0x0080` | Secondary command = `NOP` + ACSM bit 7 (`0x80`) |
| `0x0100` / `0x0200` / `0x0400` | Duration control flags (bits `8`, `9`, `10`) |
| `+0x1000` | Second-cycle enable flag (ORed with any of the above) |
| `(r & 0xf8) << 7` | Upper 5 bits `r[7:3]` of an 8-bit timed NOP wait (`bits [14:10]`) |

---

## 3. 8-halfword SRAM packing (`S0..S7`)

When committed to ACSM SRAM at `CSR[0x041000 + cursor]` (`ARC 0x90082000 + 2 * cursor`, advancing `cursor += 8`), a descriptor pair packs into two 4-halfword instructions (`S0..S3` and `S4..S7`):

```text
S0 = ((hw[5] & 3) << 14) | (hw[3] & 0x007f) | ((hw[4] & 0x007f) << 7)
S1 = (hw[7] << 4) | (hw[6] & 0x0003)
S2 = hw[7] & 0x1fff
S3 = ((hw[0] & 1) << 4) | sequence_loop_and_channel_flags
S4 = ((cs2 & 3) << 14) | (cmd2 & 0x003f) | ((ca2 & 0x007f) << 7)
S5 = companion_cycle_flags
S6 = subcycle_mode
S7 = companion_duration_and_control_flags
```

For simple `MRW-1` / `MRW-2` and timed `NOP` pairs without rank markers or companion flags, use the following forms. **For WrLvl MR18**, use the [measured command pairs](appendix-wrlvl-rdc.md#ak1). Rank 1 sets bit 4 in S3 and S7. The fourth MR18 pair also sets S3 bit 10 for either rank.

```text
MRW-1:  S0 = ((cs & 3) << 14) | ((MA & 0x7f) << 7) | 0x0058;  S1 = S2 = S3 = 0
MRW-2:  S4 = ((cs & 3) << 14) | ((OP & 0x7f) << 7) | ((OP & 0x80) >> 1) | 0x0008;  S5 = S6 = S7 = 0

NOP (r = ceil(cycles / divisor) - 1, where divisor = 1 raw or 8 inter-MRW):
  r == 0:        S0..S7 = 0x0000
  1 <= r <= 255: S0..S2 = 0, S3 = ((r & 7) << 12) | 0x0b00, S4..S6 = 0, S7 = (r & 0xf8) << 7
```

---

## 4. Hardware-verified ACSM SRAM packets

| Sequence | Halfwords (`S0..S7`) | Decoded meaning |
|---|---|---|
| `SRX` broadcast (`Step 6.2` / quickboot tail) | `c028 0000 0000 0010 0000 0000 0000 0000` | `cs = 3`, `cmd = 0x28` (`SRX`), `end = 1` (`S3 = 0x0010`) |
| `MR19 = 0x10` broadcast (`Step 6.2`) | `c9d8 0000 0000 0000 c808 0000 0000 0000` | `MRW-1` (`cs = 3, MA = 0x13`) + `MRW-2` (`cs = 3, OP = 0x10`) |
| `2`-unit inter-MRW NOP (`cycles = 17, div = 8`) | `0000 0000 0000 2b00 0000 0000 0000 0000` | `r = 2` (`S3 = 0x2b00, S7 = 0x0000`) |
| `16`-unit post-ZQ NOP (`cycles = 16, raw`) | `0000 0000 0000 7b00 0000 0000 0000 0400` | `r = 15 = 0x0f` (`S3 = 0x7b00, S7 = 0x0400`) |
| `ZQCAL MPC` (`OP = 0x86`, Variant 1) | `f870 0000 0000 0010 0306 0000 0000 0000` | `MPC` (`cs = 3, OP = 0x86`) + companion cycle `0x0306` |
| Entry-200 2D training write phase (`Rank 1`) | `801c 00d0 0000 0010 8060 0084 0000 7f10` | `CAS(WS_WR)` (`0x1c`) followed by repeated `WFF` (`0x60`) |

---

## 5. Sequencer trigger protocols (`CSR[0x020020]`–`0x020031`)

### One-shot burst execution (`DevInit` MRW/MPC and 1D/2D candidate points)

1. Ensure clock routing/mode is valid (PLL mode `CSR[0x0200f8] = 0`, `CSR[0x0200a2][1:0] = 2` for training sweeps).
2. Set banked start `0x020022` in four-halfword slots (0 for DevInit or 200 for the data-eye windows).
3. Set `0x020027 = N - 1` (zero for one burst, `0x000f` for 16). Wait six DFI clocks.
4. For a newly built window, write banked stop `0x020023 = start + slots_executed - 1`. A repeated launch can reuse the programmed stop. Exclude any padding from this calculation.
5. Write `0x020020 = 1`, poll `0x020021` until nonzero, then clear `0x020020`.

**Stop and SRAM contents both matter.** The 18-slot reference ends at 217 and contains RDC at 210. The [ten-slot diagnostic](appendix-wrlvl-rdc.md#diagnostic) ends at 209 and clears the next slot without extending playback.

### Continuous background loop (`CSR[0x020031] = 1`)

- **Start**: `CSR[0x020022 + pstate] = 300`, `CSR[0x020023 + pstate] = end_idx`, `CSR[0x020031] = 1`, `CSR[0x020027] = 0`, `delay_dfi_clks(6)`, `CSR[0x020020] = 1`, wait `delay_ps_or_clks(50000, 0x0f)`.
- **Stop**: `CSR[0x020031] = 0`, poll `while (CSR[0x020021] == 0)`, `CSR[0x020020] = 0`, wait `delay_ps_or_clks(5000, 0)`.
