<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[Training behavior](07-training-behavior.md) · [ACSM encoding](appendix-acsm-encoding.md) · [Index](README.md)

# WrLvl and RDC at 6400 MT/s (AK1, AJ2, AL1, AM1, AN1–AN28)

K3, 16 GB LPDDR5, two ranks per channel, frequency ratio 4,
`SequenceCtrl = 0x100f`, both PHY controllers. Slot numbers are decimal
and inclusive. CSR indices and halfwords in tables are hexadecimal.
Each slot holds four halfwords at `0x041000 + 4 × slot`. Two slots
form one eight-halfword pair.

**Choose the payload before choosing the stop.** The reference 1D read
calibration uses slots **200–217**. Its RDC command occupies **210**.
Only the separate [ten-slot diagnostic](#diagnostic) ends at 209 and
uses a zero slot at 210. Never apply that clear to the reference payload.

<a id="ak1"></a>

## AK1 — Feedback state and rank selection

Train **ChA R0 → ChB R0 → ChA R1 → ChB R1**. Complete the save,
training, teardown and restore for each unit. For a single channel,
write 020072, 020073, 02007e, 02007a in that order.

| Channel | 020072 | 020073 | 02007e | 02007a |
|---|---|---|---|---|
| A | 0003 | 0000 | 0000 | 00f0 |
| B | 0000 | 0003 | 0000 | 000f |

The channel-update pulse on 02f0a0 is 1, wait 32 DFI clocks, then 0.
Keep it distinct from 0200a3. Channel selection does not change the
MR18 words below.

1. Leave 01f00a unchanged before the opening sync (0–11, repeat 0).
   Direct dbyte 0 readback at 01000a was **1 even at the first sync**.
   An earlier DevInit clear does not predict this value. No additional
   first-unit warm-up was identified. The measurement does not establish
   a required electrical WCK level at LPCA exit.
2. Wait for sync completion, then wait at least 5000 ps and at least
   five DFI clocks. Write **01f08a=00ff → 01f089=00ff → 01f08b=0 →
   01f00a=0 → banked 01f005=1 → 01f094=0 → banked 01f00b=2**.
   There is no intervening delay or pulse in this list. Apply it on
   every unit before the master setup and first MR18 write.
3. Apply the MR18 sequence and training steps in [chapter 07](07-training-behavior.md).
   Direct 01000a read zero at the first Part A launch of each unit.
   This samples dbyte 0 even when channel B is active.
4. During teardown clear banked 01f00b and 01f005, clear 01f094,
   wait 20 DFI clocks, set 01f00a to 1, then clear 01f08a, 01f089,
   01f08c and 01f08d. The 20-clock wait belongs to disable.

### Separate MR18 command pairs

The measured OP sequence for each unit was **8d → cd → 8d → 0d**.
Write 8d before the Part A table, wait 20 µs, use cd for Part A,
return to 8d before Part B and restore 0d in the epilogue. Gap slots
are excluded. These pairs are separate from the long Part B sequence.

| Rank | OP | S0 S1 S2 S3 | S4 S5 S6 S7 |
|---|---|---|---|
| 0 | 8d | 4958 0000 0000 0000 | 46c8 0000 0000 0000 |
| 1 | 8d | 8958 0000 0000 0010 | 86c8 0000 0000 0010 |
| 0 | cd | 4958 0000 0000 0000 | 66c8 0000 0000 0000 |
| 1 | cd | 8958 0000 0000 0010 | a6c8 0000 0000 0010 |
| 0 | 0d | 4958 0000 0000 0400 | 4688 0000 0000 0000 |
| 1 | 0d | 8958 0000 0000 0410 | 8688 0000 0000 0010 |

Logical masks 05 and 0a give 1 and 2 in both CS fields. Rank 1
also sets bit 4 in **both S3 and S7**. The fourth pair adds bit 10
in S3 for either rank. Later 0d writes outside this sequence can
lack that bit. Do not derive it from OP alone.

<a id="aj2"></a>

## AJ2 — State at launch

These are direct readbacks at launch boundaries. Broadcast writes to
07f060/65 are checked at 070060/65. Both 200-based rows also appeared
with `SequenceCtrl = 0x125f`.

| Phase | Slots | 020027 | 02003d/3e/3f | 020041/42/44 | 070060/65 | 01000a |
|---|---|---|---|---|---|---|
| First opening sync | 0–11 | 0000 | 1004/1004/0414 | 0/0/0 | 0/0 | 1 |
| First Part A launch | 0–25 | 0008 | 1004/1004/101c | 1/0/0 | 0001/01ff | 0 |
| Part B | 0–375 | 0000 | 0402/0402/101c | 1/0188/2 | 0001/01ff | 0 |
| Closing sync | 0–11 | 0000 | 0402/0402/101c | 1/0/0 | 0001/01ff | 1 |
| Next opening sync | 0–11 | 0000 | 1004/1004/0414 | 0/0/0 | 0001/01ff | 1 |
| 1D RDC | 200–217 | 000f | 1004/1004/0414 | 0/0/0 | 0085/01ff | 1 |
| Other active window | 200–221 | 000f | 1004/1004/0414 | 0/0/0 | 008c/0000 | 1 |

- **02006e read 1 throughout these launches.** A setup clear does not
  establish a required low-to-high pulse per tap. Both pattern pairs
  occur during active playback. Select the pair for the actual window
  before firing. The exact latch edge relative to the pulses is unknown.
- Restore 020044 then 020042 after Part B. Save 02007a/7e, write
  7e AND ff33 then 7a OR 00cc. After any custom AC updates, clear
  020042 then 020044, wait **11000 ps (11 ns)** and restore 7a then
  7e. The closing sync precedes restoration of the saved master words.
  Check 020041 again after RxEn. Use the actual saved words at other
  operating points.
- With banked start 020022 already set, the cursor-based launch writes
  020027, waits six DFI clocks, writes banked inclusive stop 020023,
  then writes 020020=1. Poll 020021 until nonzero and clear 020020.
  No additional pulse separates stop from launch on this path.
- In controlled 18-slot tests the measured interval stayed at 671 AUX
  ticks across the tested 3d/3e/3f combinations and, separately, the
  41/42/44 combinations above. Tests included pulses in the order
  0200a3, 020079, 02f0a0. The outer pulses held 1 for 32 DFI clocks
  before clearing. The middle pulse wrote 1 then 0. These results
  do not establish latch semantics or the effect of carrying changed
  values through earlier training.

### Captured rank-zero command words and rank-one differences

Each row gives a slot and its four halfwords. Unlisted slots within
each window are zero.

| Part A slot | Rank 0 (`0–25`) | Rank 1 (`0–25`, if different) | RDC slot | Rank 0 (`200–217`) | Rank 1 (`200–217`, if different) |
|---:|---|---|---:|---|---|
| 4 | `0000 4000 0000 0400` | **`0000 4000 0000 0410`** | 200 | `0000 0000 0000 0080` | same |
| 6 | `0000 0000 0000 0400` | **`0000 0000 0000 0410`** | 202 | `0000 0000 0000 2b00` | same |
| 8 | `0000 0000 0000 5f00` | same | 203 | `0000 0000 0000 0800` | same |
| 9 | `0000 0000 0000 1000` | same | 204 | `4000 0000 0000 0400` | **`8000 0000 0000 0410`** |
| 10 | `0001 0003 0000 0400` | same | 206 | `0000 0000 0000 2f00` | same |
| 12 | `0000 0000 0000 6f00` | same | 208 | `4000 0000 0000 0400` | **`8000 0000 0000 0410`** |
| 13 | `0000 0000 0000 0800` | same | 209 | `402c 0d00 0000 0000` | **`802c 0d00 0000 0010`** |
| 14 | `0000 0000 0000 1e80` | **`0000 0000 0000 1e90`** | 210 | `4050 0803 0000 7f00` | **`8050 0803 0000 7f10`** |
| 16 | `0000 0000 0000 0500` | same | 212 | `4000 0000 0000 2e00` | **`8000 0000 0000 2e10`** |
| 18 | `0000 0000 0000 0400` | **`0000 0000 0000 0410`** | 213 | `0000 0000 0000 0400` | same |
| 20 | `0000 0000 0000 6b00` | same | 214 | `0000 0000 0000 0500` | same |
| 22 | `0000 0000 0000 0000` | **`0000 0000 0000 0010`** | | | |

- **Part A rank-one differences (`slots 0–25`)**: `S3` bit 4 (`0x0010`) applies at **slots `4, 6, 14, 18, 22`** (not `20` or `24`). All other slots in `0–25` are identical to rank zero.
- **1D RDC rank-one differences (`slots 200–217`)**: exactly **five slots** change — gap NOPs at **`204, 208, 212`**, `CAS` at **`209`**, and `RDC` at **`210`** — changing `S0[15:14]` from `1` (`0x4000`) to `2` (`0x8000`) and setting `S3` bit 4 (`0x0010`). All other slots in `200–217` are identical to rank zero.
- **`02003f` bit 3 (`0414` → `101c`)**: between the opening sync and Part A, write **`CSR[0x02003f | pstate_bank] = (CSR[0x020037 | pstate_bank] & 0x003f) | (DfiFreqRatio == 2 ? 0x0800 : 0x1000)`**. The low 6 bits (including bit 3, `0x1c` on K3 `6400 MT/s`) come from **`CSR[0x020037]`**, not `CSR[0x02003f]` (`0x0414`). Only the upper bit (`0x0800` vs `0x1000`) is ratio-dependent.

### Complete WrLvl Part B payload (`slots 0–375`, both ranks)

- **Default NOP pair** (for gap ranges below): even slot = `0000 0000 0000 0400`, odd slot = `0000 0000 0000 0000`.
- **Single-word `S0` notation** in MR18 blocks: `S1 = 0000`, `S2 = 0000`, `S3 = 0400` (even) / `0000` (odd) for rank zero; for rank one, CS-asserted slots (`27–74` and `303–350`) set `S3 |= 0010` (`0410` even / `0010` odd).
- **Critical MR18 address word**: phase 2 (`slots 43–58` and `319–334`) uses **`4912`** (rank 0) / **`8912`** (rank 1), encoding `MR18` (`0x12`), **not** `52a5`/`92a5` (`MR37`).

| Slots | Count | Rank 0 (`S0 S1 S2 S3`) | Rank 1 (`S0 S1 S2 S3`) | Role |
|---|---:|---|---|---|
| `0, 1` | 2 | `0000 0000 0000 7f00`, `0000 0000 0000 2400` | same | Leading repeat NOP |
| `2–26` | 25 | default NOP (`0400` even / `0000` odd) | same | Pre-MR18 gap |
| `27–42` | 16 | `S0 = 6c58`, `S3 = 0400/0000` | **`S0 = ac58`, `S3 = 0410/0010`** | `MR18 = 0xc8` phase 1 |
| `43–58` | 16 | **`S0 = 4912`**, `S3 = 0400/0000` | **`S0 = 8912`, `S3 = 0410/0010`** | `MR18 = 0xc8` phase 2 (`MR18 = 0x12`) |
| `59–74` | 16 | `S0 = 6448`, `S3 = 0400/0000` | **`S0 = a448`, `S3 = 0410/0010`** | `MR18 = 0xc8` phase 3 |
| `75–90` | 16 | `S0 = 2448`, `S3 = 0400/0000` | same | `MR18 = 0xc8` phase 4 (`OP[6:0] = 0x48`) |
| `91–97` | 7 | default NOP (`0400` even / `0000` odd) | same | Post-MR18 gap |
| `98–103` | 6 | `S3 = 7f00, 2400, 7e00, 0400, 0500, 0000` (`S0..S2 = 0`) | same | Repeat NOPs |
| `104–231` | 128 | `8×` (`8` slots `0000 2000 0000 0400/0000` + `8` slots `0000 1000 0000 0400/0000`) | **same with `S3 \|= 0010`** (`0410/0010`) | 8 WCK toggle cycles |
| `232–235` | 4 | `S3 = 0400, 0000, 4f00, 1400` (`S0..S2 = 0`) | same | Pre-capture NOP |
| `236, 237` | 2 | **`0081 0003 0000 0400`**, `0000 0000 0000 0000` | same | Capture strobe 1 |
| `238, 239` | 2 | `S3 = 6f00, 0800` (`S0..S2 = 0`) | same | Inter-capture repeat NOP |
| `240, 241` | 2 | **`0000 0003 0000 0400`**, `0000 0000 0000 0000` | same | Capture strobe 2 |
| `242–247` | 6 | `S3 = 6f00, 0800, 1e80, 0000, 0500, 0000` (`S0..S2 = 0`) | same | Post-capture repeat NOP |
| `248, 249` | 2 | `S3 = 7f00, 2400` (`S0..S2 = 0`) | same | Repeat NOP |
| `250–302` | 53 | default NOP (`0400` even / `0000` odd) | same | Pre-exit-MR18 gap |
| `303–318` | 16 | `S0 = 6c58`, `S3 = 0400/0000` | **`S0 = ac58`, `S3 = 0410/0010`** | `MR18 = 0x80` phase 1 |
| `319–334` | 16 | **`S0 = 4912`**, `S3 = 0400/0000` | **`S0 = 8912`, `S3 = 0410/0010`** | `MR18 = 0x80` phase 2 (`MR18 = 0x12`) |
| `335–350` | 16 | `S0 = 6448`, `S3 = 0400/0000` | **`S0 = a448`, `S3 = 0410/0010`** | `MR18 = 0x80` phase 3 (`OP[7] = 1`) |
| `351–373` | 23 | default NOP (`0400` even / `0000` odd) | same | `MR18 = 0x80` phase 4 (`OP[6:0] = 0`, 16 slots) + 7 NOPs |
| `374, 375` | 2 | `0000 0000 0000 7f00`, `0000 0000 0000 2400` | same | End of sequence (stop = `375`) |

- **Part B `bc`/`bd` and delay-latch behavior**:
  - `CSR[0x01<d>0bc]` and `CSR[0x01<d>0bd]` are **not used in WrLvl Part B** and remain **`0x0000` both before and at lock** because the 19-entry WrLvl table sets `CSR[0x01f0b3] = 0x0000` and `CSR[0x01f0b4] = 0x0000` (masking the per-dbyte summary registers). Evaluate lock strictly from lane-0 **`CSR[0x01<d>0b7]`** (`prev_b7 != 0` → `cur_b7 == 0`).
  - **No separate delay-latch step** is required during the Part B sweep beyond writing lane-broadcast **`CSR[0x01<d>f<0x2a+rank>]`**, issuing the 5-write sticky clear on **`CSR[0x01f0bb]`**, and pulsing **`CSR[0x020079] = 1 -> 0`** before the next one-shot.

<a id="al1"></a>

## AL1 — WrLvl final delays and 1D RDC initial state

### WrLvl final delays (`01<d>02a` / `01<d>02b`)

Observed `6400 MT/s` readbacks on the reference board after WrLvl Part B `-0x20` adjustment (identical at `RxEn` entry, after `1D RdDQS`, and after full training):

| Controller | `01002a` | `01002b` | `01102a` | `01102b` | `01202a` | `01202b` | `01302a` | `01302b` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| PMU0 | `0200` | `01fe..0200` | `01d8..01da` | `01d8..01da` | `01ea` | `01ea..01ec` | `020a` | `020a` |
| PMU1 | `020a` | `0208` | `01fa` | `01fa` | `01f6` | `01f2` | `020a` | `0208` |

- **At Part B lock (before `-0x20`)**: `+0x20` higher than the committed values above (`0x01f8..0x022a` on PMU0; `0x0212..0x022a` on PMU1).
- **After `-0x20` and at `RxEn` entry**: `0x01d8..0x020a` (PMU0) / `0x01f2..0x020a` (PMU1).
- **No further adjustments**: `01<d>02a/2b` are not modified again after WrLvl's `-0x20` subtraction when `MsgMisc[6] = 0`. A `±0x80` offset (two coarse steps, i.e., one Part B shot, such as `0x0200..0x023e` vs `0x0258..0x028c`) reflects a ±1-cycle WCK phase lock rather than a training error.

### 1D RDC initial `10..13` values and `0..127` candidate encoding

- **Pre-stage value**: `CSR[0x01<d><l>10..13]` starts at **`0x0110`** from the host pre-training table (unchanged by `DevInit`, `LPCA`, `WrLvl`, and `RxEn`).
- **Per-dbyte linear start before the first 1D RDC launch**:
  1. Pulse `CSR[0x01<d>0ac]` bit `0` (`1 → 0`, back-to-back writes with no intervening delay), then read banked `k = CSR[0x01<d>0ad | pstate]` (`2` at `6400 MT/s`), banked `d_k = CSR[0x01<d>0(0xd0 + k) | pstate]` (for `k = 2`, `CSR[0x01<d>0d2 | pstate]`, `~0x0041..0x0042`; `0` if `k >= 5`), and unbanked raw `d_5 = CSR[0x01<d>0d5]` (`~0x0041..0x0044` at `6400 MT/s`).
  2. Compute the linear center and sweep start (half-window `0x40`, or `0x80` when bit-6-skip phase inversion is active; base `0x120` for `DfiFreqRatio >= 2`, `0x0a0` for `DfiFreqRatio < 2`):
     ```text
     center_linear = 0x120 - ((d_5 * k - d_k) * 0x40) / d_5   // e.g. d5=0x43, d2=0x41 -> 0x00df
     start_linear  = max(center_linear - 0x40, 0)             // e.g. 0x009e..0x00a0 at 6400 MT/s
     ```
- **Packed `10..13` register encoding at `6400 MT/s`**: bits `[6:0]` hold a 7-bit fine field (`0..0x7f`), bits `[10:8]` hold the coarse field (`<< 8`), and **bit 7 (`0x0080`) is always `0`**:
  ```text
  packed(L) = ((L >> 7) << 8) | (L & 0x7f)
  ```
  Linear candidates `L = start_linear + i` (`i = 0..127`) therefore skip `0x0080..0x00ff` and `0x0180..0x01ff` (`0x007f → 0x0100`, `0x017f → 0x0200`). For `start_linear = 0x009f`, the initial packed value is `0x011f`, `center_linear = 0x00df` packs to `0x015f`, and the 128-step sweep covers `0x011f..0x017f` then `0x0200..0x021e` (observed trained `10..13` readbacks after 1D RDC on PMU0 are `0x013d..0x014e`).
- **Per-edge vs paired writes**: on K3 (`MsgMisc[6] = 0`, `RX2D_TrainOpt[0] = 0`), the two edges are swept **separately** — Pass 1 sweeps `CSR[0x01<d>f10]` (Rank 0) or `CSR[0x01<d>f11]` (Rank 1) with outer `4e`, and Pass 2 sweeps `CSR[0x01<d>f12]` (Rank 0) or `CSR[0x01<d>f13]` (Rank 1) with outer `4f`, with the non-swept edge excluded from comparison via `CSR[0x01<d>fb5]` (see [AN1](#an1)). Paired writes (`10/12` or `11/13` moving together) apply only when `MsgMisc[6] != 0` or `RX2D_TrainOpt[0] != 0`.

### Default 1D RDC Pattern Generator and DRAM Mode Registers (`Pattern = 4`)

Default 1D `RdDQS` (`Pattern = 4`) uses pattern **`0xa536`** with per-lane invert mask **`0xaa`** (inverting odd lanes `1, 3, 5, 7` to `0x5ac9`). Pattern `0x5a3c` belongs to 2D `RdDQS` (`Pattern = 0/8`), and `RxEn` leaves `MR31..34 = 0`.

**DRAM Mode Registers written before the first 18-slot 1D RDC launch:**

| MR | Value | Role |
|---|---:|---|
| `MR20` | `MR20_shadow & 0x3f` (`0x02` on K3) | RDQS/WCK mode |
| `MR33` | `0x36` | RDQ pattern A (`0xa536 & 0xff`) |
| `MR34` | `0xa5` | RDQ pattern B (`0xa536 >> 8`) |
| `MR31` | `0xaa` | RDQ lower-byte invert mask (odd lanes `1, 3, 5, 7`) |
| `MR32` | `0xaa` | RDQ upper-byte invert mask (odd lanes `1, 3, 5, 7`) |
| `MR46` | `0x00` | Normal 8-lane `RDC` (`0x04` only for DBI / lane-8 pass) |

**PHY Pattern Generator (`group 0x07`) programmed values and direct readbacks at the first 18-slot 1D RDC launch:**

| CSR | Programmed | Direct Readback (`6400 MT/s`) | Role |
|---|---:|---:|---|
| `070011` (`07f011`) | `0010` | `0010` | PG mode control |
| `070060` (`07f060`) | `0085` | `0085` | Ratio-4 `Pattern = 4` mode (`0x80 \| 4 \| 1`) |
| `070061` (`07f061`) | `ffff` | `ffff` | 16-bit (`[15:0]`), enable UI beats |
| `070062` (`07f062`) | `ffff` | **`007f`** | **7-bit (`[6:0]`)**, upper 9 bits unimplemented (read `0`) |
| `070063` (`07f063`) | `ffff` | `ffff` | 16-bit (`[15:0]`), enable UI beats |
| `070064` (`07f064`) | `ffff` | **`007f`** | **7-bit (`[6:0]`)**, upper 9 bits unimplemented (read `0`) |
| `070065` (`07f065`) | `01ff` | `01ff` | 9-bit (`[8:0]`), enable all 9 lanes |
| `0700d6`, `0700d7` | `0000`, `0000` | `0000`, `0000` | Cleared for `Pattern = 4` (`0x0100` only for 2D `Pattern = 0/8`) |
| `070<l>24..2b` (`l ∈ {0, 2, 4, 6, 8}`) | `a536` | `a536` | All 8 words, non-inverted lanes (lane in bits `[11:8]`) |
| `070<l>24..2b` (`l ∈ {1, 3, 5, 7}`) | `5ac9` | `5ac9` | All 8 words, inverted odd lanes (`~0xa536 & 0xffff`) |

<a id="am1"></a>

## AM1 — Calibration samples and PG readback

- **Calibration denominator `d_5` and sampling boundary**:
  - `d_5` is the **raw unbanked `CSR[0x01<d>0d5]` word** (`0x0041..0x0044` on K3 at `6400 MT/s`), sampled once per dbyte immediately before the first 1D RDC sweep, right after a back-to-back bit-0 pulse (`old | 1` → `old & ~1`, no delay) on `CSR[0x01<d>0ac]`. No separate calibration state, pulse duration, scaling, or earlier sampling boundary is used.
  - Because `0x01<d>0d5` already holds the latched 1-UI DLL period from `DevInit`, re-pulsing `0x01<d>0ac` at 1D RDC normally leaves `d0..d5` unchanged (within ±1 tap). `0x01<d>0d4` (`0x00c9..0x00cb` during the `DevInit` step-capture window) reads `0x0000` at 1D RDC and is never read when `k = 2` (only banked `CSR[0x01<d>0d2 | pstate]` and unbanked `CSR[0x01<d>0d5]` are read).
  - With `k = 2`, `d_2 ≈ 0x0041..0x0042`, and `d_5 ≈ 0x0043..0x0044`, `start_linear = 0x009e..0x00a0` (`packed = 0x011e..0x0120`) is the expected K3 result.
- **`070061..64` programmed values vs direct readback**:
  - Write `0xffff` directly to `0x070061..0x070064` (unbanked global PG registers; no bank selection or commit strobe is required, and broadcast `0x07f061..64` addresses the same registers).
  - On K3 silicon, **`0x070062` and `0x070064` are 7-bit fields (`bits [6:0]`)**; bits `[15:7]` are unimplemented and always read back as `0`. Direct readback after programming `0xffff` to all four registers is therefore **`ffff / 007f / ffff / 007f`** (and `77aa / 007e / 77aa / 007e` after 2D training).

<a id="an1"></a>

## AN1 — 1D RDC edge alignment

### Active edge masks and `4e`/`4f` sweeps

- **Per-edge comparator exclusion mask (`CSR[0x01<d>fb5]`)**: bits `[13:10]` mask out individual beats of the 4-UI group (`1` = exclude beat from comparison, `0` = compare beat) while bit `0` enables the comparator:
  - **Pass 1 (rising edge, `RxClkT`: `10` [R0] / `11` [R1], outer `4e`)**: write **`CSR[0x01<d>fb5] = 0x2801`** (`(0xa << 10) | 1`, masking odd/falling-edge beats; or `0x1401` if bit 7 of `start_packed[d]` is `1`). Hold `4f` and `12`/`13` at their seeds — they are excluded from comparison.
  - **Pass 2 (falling edge, `RxClkC`: `12` [R0] / `13` [R1], outer `4f`)**: write **`CSR[0x01<d>fb5] = 0x1401`** (`(0x5 << 10) | 1`, masking even/rising-edge beats; or `0x2801` if bit 7 of `start_packed[d]` is `1`). Hold `4e` and `10`/`11` at their Pass-1 trained values — they are excluded from comparison.
  - Post-training dumps show `0x01<d>0b5 = 0x0001` only because 1D `RdDQS` teardown restores both edges enabled. Leaving `0x01<d>fb5 = 0x0001` during a single-edge sweep compares both edges simultaneously and prevents passing while the other edge sits at its seed.
- **Outer VrefDAC settle and reference values**: wait **300 ns** after each `4e`/`4f` write. Observed passing `6400 MT/s` PMU0 readbacks after 1D `RdDQS` are **`4e = 0x0032..0x004c`** (`50..76`) and **`4f = 0x002e..0x0048`** (`46..72`).
- **Companion setup CSRs before the inner sweep**: `CSR[0x020079] = 0x0040`, `CSR[0x01f056] = 0x0001`, `CSR[0x01f0a7] = 0x0000`, `CSR[0x01f0b3] = 0x0001`, `CSR[0x01f0b4] = 0x0001`, `CSR[0x01f0b0] = 0x0034` (ratio 4), `CSR[0x01f0b1] = 0x0001`, `CSR[0x01f001 | pstate] = 0x0000`, plus a **`CSR[0x02f0a0]`** pulse (`1`, wait 32 DFI clocks, `0`) after writing the initial `10..13` values and before setting `0x01<d>fb5`.

### PG pattern words, latching, and `MR33`/`MR34` bit ordering

- **Expected comparator words**: per-lane **`CSR[0x070<l>24..0x070<l>2b]`** (`8` halfwords per lane `l = 0..8`; lane index in bits `[11:8]`; lane-broadcast **`0x070f24..2b`**, **not** `0x07f024..2b`), with `CSR[0x07f060] = 0x0085` written after the pattern words. Updates to `0x070<l>24..2b` take effect **live on the next ACSM launch** with no extra commit pulse.
- **Bit and edge ordering**: `pattern = (MR34 << 8) | MR33` (`0xa536` for `MR33 = 0x36`, `MR34 = 0xa5`; inverted to `0x5ac9` on lanes with `MR31`/`MR32` bit `= 1`). **Bit 0 of `MR33` (`pattern[0]`) is UI0 (the first captured UI)**, ascending through `MR33[7]` = UI7, `MR34[0]` = UI8, to `MR34[7]` = UI15.
  - Even bits (`UI0, 2, 4, 6, 8, 10, 12, 14`) belong to the **rising edge (`RxClkT`, `10`/`11`)** selected by `0x01<d>fb5 = 0x2801`.
  - Odd bits (`UI1, 3, 5, 7, 9, 11, 13, 15`) belong to the **falling edge (`RxClkC`, `12`/`13`)** selected by `0x01<d>fb5 = 0x1401`.

### `bc`, `bd`, `b7`, `b8` semantics and lane validity

- **`CSR[0x01<d><l>b7]`**: per-lane mismatch (error) counter (`0..N`).
- **`CSR[0x01<d><l>b8]`**: per-lane match counter (`b7 + b8 = N`, where `N = 1024` with both edges enabled or `512` with one edge masked by `0x01<d>fb5`).
- **`CSR[0x01<d>0bc]` / `CSR[0x01<d>0bd]`**: summary registers are **not** used to judge 1D `RdDQS` pass/fail (their exact internal threshold/sampling rule is not specified by training; `bc` is not a simple `b8 > 0` check).
- **Pass criterion and counter clear**: evaluate each lane directly from **`CSR[0x01<d><l>b7] == 0`** (not `bc`), and clear counters between taps with the **two-write pulse `CSR[0x01f0bb] = 0x03ff` → `CSR[0x01f0bb] = 0x0000`** (writing `0x0000` alone does not clear `b7`/`b8`). See [AN2](#an2) for the constant-pattern truth table.

### MRW-to-RDC rank selection, timing, and per-rank `MR33`/`MR34` verification

- **Channel and rank masks**: enable both channels (`0x020072 = 0x0003`, `0x020073 = 0x0003`, `0x02007e = 0`, `0x02007a = 0`, + `0x02f0a0` pulse of 32 DFI clocks). Target Rank 0 with **`cs_mask = 0x05`** (ChA R0 + ChB R0) and Rank 1 with **`cs_mask = 0x0a`** (ChA R1 + ChB R1). Do **not** use `cs_mask = 0x03`, which selects both ranks on Channel A simultaneously and leaves Channel B unaddressed.
- **MRW-to-RDC state transitions and timing**:
  1. Reset banked ACSM start/stop to `0` (`0x020022 = 0`, `0x020023 = 0`).
  2. Load the 5 MRWs (`MR20 = 0x02`, `MR33`, `MR34`, `MR31`, `MR32`) starting at **slot `0`** with `tMRW` spacing **`0x22` (34 DFI clocks)** between commands.
  3. Launch one-shot (`0x020027 = 0`, wait **6 DFI clocks**, set banked stop `0x020023 = stop_slot`, set `0x020020 = 1`, poll `0x020021 != 0`, clear `0x020020 = 0`).
  4. Program the PG CSRs (`0x07xxxx`), load the 18-slot `RDC` burst in **slots `200..217`** (disjoint from the MRW slots), set `0x01f0b3/b4 = 1`, `0x01f0b0 = 0x0034`, `0x01f0b1 = 1`, pulse `0x02f0a0` (`1`, 32 DFI clocks, `0`), write `0x01<d>fb5` (`0x2801`/`0x1401`), set banked `0x020022 = 200` and `0x020023 = 217`, clear `0x01f0bb = 0`, and launch (`0x020027 = 0x000f`, wait 6 DFI clocks, `0x020020 = 1`, poll `0x020021 != 0`, clear `0x020020 = 0`).
- **Verifying active `MR33`/`MR34` per rank**: `MR33` and `MR34` are write-only in LPDDR5 and are verified via `RDC` itself. Issue `MRW` to a **single rank** (`cs_mask = 0x05` for R0 or `0x0a` for R1, or single-channel `0x01`/`0x02`/`0x04`/`0x08`) with `MR31 = MR32 = 0x00`, clear `0x01f0bb = 0x03ff → 0x0000`, and run `RDC` on that rank with `0x070<l>24..2b` held fixed: inverting `MR33`/`MR34` (`0x36/0xa5` ↔ `0xc9/0x5a`, or `0x00/0x00` ↔ `0xff/0xff`) must swap `b7` and `b8` (`b7_new ≈ b8_old`) on the target rank while leaving the non-target rank unchanged.

<a id="an2"></a>

## AN2 — Clarifications after AN1

1. **Logical `cs_mask` → 2-bit ACSM CS field and `MR33 = 0x36` descriptors**:
   - The 2-bit ACSM CS field (`S0[15:14]` and `S4[15:14]`) is **`cs_mask & 3`**, and `S3`/`S7` bit 4 (`0x0010`) is `(cs_mask & 3) >> 1`. Channel gating is **not** encoded in the ACSM descriptor; it is controlled exclusively by `0x020072`, `0x020073`, `0x02007e`, `0x02007a` (+ `0x02f0a0` 32-DFI-clock pulse).
   - Thus logical `0x05` encodes as `cs = 1` (Rank 0 on enabled channels), logical `0x0a` encodes as `cs = 2` (Rank 1 on enabled channels, `S3/S7 |= 0x0010`), and both logical `0x0f` and `0x03` encode identically as **`cs = 3`** (both ranks simultaneously on enabled channels, `S3/S7 |= 0x0010`).
   - Both channels enabled: `0x020072 = 0x0003`, `0x020073 = 0x0003`, `0x02007e = 0x0000`, `0x02007a = 0x0000` (+ `0x02f0a0` pulse).
   - `MR33 = 0x36` (`MA = 0x21`, `OP = 0x36`) descriptor words (`S0..S3` / `S4..S7`):
     - Rank 0 (`cs = 1`): `50d8 0000 0000 0000` / `5b08 0000 0000 0000`
     - Rank 1 (`cs = 2`): `90d8 0000 0000 0010` / `9b08 0000 0000 0010`
     - Both ranks (`cs = 3`): `d0d8 0000 0000 0010` / `db08 0000 0000 0010`
2. **`bc`/`bd` summary behavior**:
   - `CSR[0x01<d>0bc]` is never read during training, and `CSR[0x01<d>0bd]` is not used during 1D `RdDQS`. Their internal threshold/sampling rule (which does **not** follow `b8 > 0`) is not specified by training; evaluate lanes strictly from **`CSR[0x01<d><l>b7] == 0`**.
3. **No `0x2801`/`0x1401` mask swap at `6400 MT/s`**:
   - The swap test checks bit 7 (`0x0080`) of `start_packed[d]`. Because bit 7 is always `0` in `packed(L) = ((L >> 7) << 8) | (L & 0x7f)` at `6400 MT/s`, the masks **never swap** on this configuration: Pass 1 always uses `0x2801` and Pass 2 always uses `0x1401`.
4. **Constant-pattern truth table (`MR31 = MR32 = 0x00`, `N` compared beats)**:
   - Hold PG fixed (`0x0000`) and flip DRAM `MR33/34` (`0x00/0x00` ↔ `0xff/0xff`) to verify reception; changing both together preserves `0 / N` on a working line:

   | `MR33/34` | PG (`070<l>24..2b`) | Working line (`b7 / b8`) | Stuck-low / unreceived (`b7 / b8`) | Stuck-high (`b7 / b8`) |
   |---|---|---|---|---|
   | `00 / 00` | `0000` | `0 / N` | `0 / N` | `N / 0` |
   | `00 / 00` | `ffff` | `N / 0` | `N / 0` | `0 / N` |
   | `ff / ff` | `0000` | `N / 0` | `0 / N` | `N / 0` |
   | `ff / ff` | `ffff` | `0 / N` | `N / 0` | `0 / N` |

5. **Complete 5-MRW setup at ratio 4 (`slots 0–19`, stop slot = `19`, `0x020022 = 0`, `0x020023 = 19`, `0x020027 = 0`)**:
   - Each 2-slot MRW pair is followed by a 2-slot repeat-NOP with **`r = 15 = 0x0f`** (**`0000 0000 0000 7b00` / `0000 0000 0000 0400`**), covering the remaining `32` DFI clocks (`34` DFI clocks total; do **not** use `2b00 / 0000` (`r = 2`), which is 5× too short and violates `tMRW`):

   | Slots | Role | Rank 0 (`cs = 1`, `S0..S3` / `S4..S7`) | Rank 1 (`cs = 2`, `S0..S3` / `S4..S7`) |
   |---|---|---|---|
   | `0–1` | `MR20 = 0x02` | `4a58 0000 0000 0000` / `4108 0000 0000 0000` | `8a58 0000 0000 0010` / `8108 0000 0000 0010` |
   | `2–3` | `tMRW` NOP (`r = 15`) | `0000 0000 0000 7b00` / `0000 0000 0000 0400` | same |
   | `4–5` | `MR33 = 0x36` | `50d8 0000 0000 0000` / `5b08 0000 0000 0000` | `90d8 0000 0000 0010` / `9b08 0000 0000 0010` |
   | `6–7` | `tMRW` NOP (`r = 15`) | `0000 0000 0000 7b00` / `0000 0000 0000 0400` | same |
   | `8–9` | `MR34 = 0xa5` | `5158 0000 0000 0000` / `52c8 0000 0000 0000` | `9158 0000 0000 0010` / `92c8 0000 0000 0010` |
   | `10–11` | `tMRW` NOP (`r = 15`) | `0000 0000 0000 7b00` / `0000 0000 0000 0400` | same |
   | `12–13` | `MR31 = 0xaa` | `4fd8 0000 0000 0000` / `5548 0000 0000 0000` | `8fd8 0000 0000 0010` / `9548 0000 0000 0010` |
   | `14–15` | `tMRW` NOP (`r = 15`) | `0000 0000 0000 7b00` / `0000 0000 0000 0400` | same |
   | `16–17` | `MR32 = 0xaa` | `5058 0000 0000 0000` / `5548 0000 0000 0000` | `9058 0000 0000 0010` / `9548 0000 0000 0010` |
   | `18–19` | `tMRW` NOP (`r = 15`) | `0000 0000 0000 7b00` / `0000 0000 0000 0400` | same |

   - **`MR46` is omitted unconditionally during 1D `RdDQS`** (it is only written during DBI / lane-8 write training).
6. **Exact CSR sequence between outer `4e`/`4f` steps and inner RDC taps**:
   - **Per outer Vref step** (`4e` in Pass 1 / `4f` in Pass 2): write `4e` or `4f` → wait **300 ns** → write `CSR[0x01f001 | pstate] = 0x0000` → write initial `start_packed[d]` to `CSR[0x01<d>f<10|11|12|13> | pstate]` → issue **one** `CSR[0x02f0a0]` pulse (`1`, wait 32 DFI clocks, `0`) → write `CSR[0x01<d>fb5]` (`0x2801` / `0x1401`) → set banked `0x020022 = 200`, `0x020023 = 217`.
   - **Per inner delay tap**: launch RDC (`0x020027 = 0x000f`, wait 6 DFI clocks, `0x020020 = 1`, poll `0x020021 != 0`, `0x020020 = 0`) → write next packed delay to `CSR[0x01<d>f<10|11|12|13> | pstate]` → read per-lane `CSR[0x01<d><l>b7]` → clear counters with the **two-write pulse `CSR[0x01f0bb] = 0x03ff` → `0x0000`**. **No `0x02f0a0` pulse** and **no `0x020079` pulse** are needed between inner taps.

<a id="an3"></a>

## AN3 — RDC reception after AN2

1. **Rank-specific `200–217` words, channel gate readbacks, and PG replay**:
   - The exact Rank 0 and Rank 1 words for slots `200–217` are tabulated in [AJ2](#aj2) (`204, 208, 209, 210, 212` differ between ranks).
   - Direct channel-gate readbacks at the first passing 1D RDC launch are **`0x020072 = 0x0003`, `0x020073 = 0x0003`, `0x02007e = 0x0000`, `0x02007a = 0x0000`**.
   - MRWs do not clear PG CSRs; replaying PG setup between ranks is not required if all 9 lanes (`0x070024..0x07082b`) and `0x07f060 = 0x0085`, `0x07f065 = 0x01ff` are already programmed and unchanged.
2. **Group `0x07` lane-broadcast address (`0x070f24..2b`, not `0x07f024..2b`)**:
   - In group `0x07`, the **lane index is in bits `[11:8]`** (`0x070<l>24..2b` for `l = 0..8`, ARC `0x900e0048 + l * 0x200`), **not** bits `[15:12]`.
   - The lane-broadcast address covering all 9 lanes (`72` words) is **`0x070f24..0x070f2b`** (`ARC 0x900e1e48..56`), with no separate broadcast enable required (clear `0x07f065 = 0` before programming, then set `0x07f065 = 0x01ff` and `0x07f060 = 0x0085` last).
   - Writing `0x07f024..2b` has `l = 0` in bits `[11:8]`, so it updates **only lane 0 (`8` words)** and leaves lanes `1–8` (`64` words) untouched.
3. **Distinguishing an ineffective MRW from missing RDC data**:
   - The PHY exposes no hardware MRW-acknowledge status register (`0x020021` only confirms ACSM shift-out completion).
   - If flipping PG `0x070<l>24..2b` (`0x0000` ↔ `0xffff`) gives `b7/b8 = 0/N` and `N/0` regardless of `MR33/34`, the dbyte is sampling constant `0`s (missing/ungated RDC data).
   - If `b7` is intermediate (`0 < b7 < N`) and swaps with `b8` on PG inversion, yet never changes when `MR33/34` changes (`00/00` ↔ `ff/ff`), RDC data is arriving and the MRW sequence itself is ineffective (verify `0x020022 = 0`, `0x020023 = 19`, `0x020027 = 0`, `0x020041/42/44 = 0`, `0x02003d/3e/3f = 1004/1004/0414`, `0x020072/73/7e/7a = 3/3/0/0` + `0x02f0a0` pulse, and direct ACSM SRAM readback at `0x041000..0x04104f`).
4. **Channel/rank selectors for constant-pattern reception**:
   - No additional channel or rank selectors are required beyond `0x020072/73/7e/7a = 0003/0003/0000/0000` (+ `0x02f0a0` pulse) and the ACSM `S0[15:14]`/`S4[15:14]` + `S3/S7[4]` fields (`cs = 1` for R0, `cs = 2` for R1).
5. **Replacing `MR33/34` with subsequent MRWs**:
   - Subsequent MRWs can replace `MR33/34/31/32` immediately after any completed RDC burst (`0x020021 != 0`, `0x020020 = 0`); there is no one-time lock-out or special unlock sequence.
6. **`0x01f0bb` pulse visibility on `b7`/`b8`**:
   - Training issues `CSR[0x01f0bb] = 0x03ff → 0x0000` after reading `b7` and before the next launch, and never reads `b7`/`b8` in between. Whether `b7`/`b8` clear immediately upon the `0x01f0bb` pulse or only re-latch on the next launch is **not established** without a direct readback immediately before and after the `0x01f0bb` pulse.

<a id="an4"></a>

## AN4 — MRW delivery and dbyte 1 capture

- **Correction to AN2.5 `tMRW` NOP (MRW delivery)**:
  - Direct ACSM SRAM readback of the 5-MRW setup (`slots 0–19`, stop = `19`) on the reference board shows **`0000 0000 0000 7b00` / `0000 0000 0000 0400`** (`r = 15 = 0x0f`, 32 DFI clocks) in slots `2–3, 6–7, 10–11, 14–15, 18–19`, **not** `2b00 / 0000` (`r = 2`). Using `2b00 / 0000` makes the inter-MRW spacing 5× too short and violates `tMRW`.
- **Expected `0x01<d>020`/`0x01<d>021` (`RxEn`) values and inter-dbyte skew on this board (`6400 MT/s`)**:

  | Controller | `010020` | `011020` | `012020` | `013020` | `010021` | `011021` | `012021` | `013021` | Inter-dbyte skew |
  |---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
  | PMU0 | `0451..0453` | `0477` | `0471..0473` | `044f..0451` | `0453..0459` | `0477..047d` | `0471..0473` | `044f..0451` | `0x24..0x2c` (36–44 steps) |
  | PMU1 | `0453..0457` | `0463` | `048b..048f` | `0473..0477` | `044d..044f` | `0455..0459` | `048b` | `046f` | `0x38..0x3e` (56–62 steps) |

  - All four dbytes sit tightly within **`0x044d..0x048f`**. A dbyte 1 commit of `04e1` (`+0x6a` late relative to `0477`, or `04a1` still `+0x2a` late) lies well outside the board's `0x24..0x2c` PMU0 inter-dbyte skew and misses the RDC capture gate.
- **Per-dbyte gating CSRs at the first 1D RDC launch**:
  - Valid capture requires `0x01<d>020`/`0x01<d>021` within the trained window above, `0x01<d>056 = 0x0001`, `0x01<d>0a7 = 0x0000`, `0x01<d>0b0 = 0x0034`, `0x01<d>0b1 = 0x0001`, `0x01<d>0b3 = 0x0001`, `0x01<d>0b4 = 0x0001`, `0x01<d>fb5 = 0x2801` (Pass 1) / `0x1401` (Pass 2), `0x01<d>00a = 0x0001`, and `0x01<d>001 | pstate = 0x0000`. `0x01<d>0aa` is only the live `RxEn` tracker and is inactive during 1D RDC once `0x01f0a7 = 0`.

<a id="an5"></a>

## AN5 — Scope of AN4 MRW timing and RxEn tracking

1. **`RxEn` temporary and pattern MRW bursts at ratio 4 (`tMRW = 34` DFI clocks)**:
   - **Yes** — both MRW bursts before `RxEn` mode 0 require full `tMRW` spacing (do not use `2b00 / 0000`):
     - **Temporary 3-MRW burst** (`MR10 |= 0x59`, `MR18 |= 0x10`, `MR46 = 0x00`): leading slot **`0`**, stop index **`11`** (`slots 0–11`, `0x020022 = 0`, `0x020023 = 11`, `0x020027 = 0`), with repeat-NOP **`0000 0000 0000 0b00` / `0000 0000 0000 0800`** (`r = 16 = 0x10`, 34 DFI clocks) in slots `2–3, 6–7, 10–11`.
     - **Pattern 5-MRW burst** (`MR20 = 0x02`, `MR33 = 0x00`, `MR34 = 0x00`, `MR31 = 0x00`, `MR32 = 0x00`): leading slot **`0`**, stop index **`19`** (`slots 0–19`, `0x020022 = 0`, `0x020023 = 19`, `0x020027 = 0`), with repeat-NOP **`0000 0000 0000 7b00` / `0000 0000 0000 0400`** (`r = 15 = 0x0f`, 32 DFI clocks after each 2-slot MRW = 34 DFI clocks total) in slots `2–3, 6–7, 10–11, 14–15, 18–19`.
2. **Observed `0x01<d>0aa` progression and Phase-2 pass counts on a passing PMU0 run (ChA Rank 0, `6400 MT/s`)**:

   | Stage | Dbyte 0 (`0100aa`) | Dbyte 1 (`0110aa`) | Notes |
   |---|---:|---:|---|
   | Initial (`0x01ffaa`) | `0800` | `0800` | Broadcast seed |
   | After Phase 1 (`97` bursts + `+0x20`, Phase 2 entry) | **`083a`** | **`0c10`** | Both moved **up** (coarse `2` on d0, `3` on d1) |
   | Phase 2 `pass 8` (`b7/b8 = 0/8`) | `283a` | `2c10` | `b7/b8` alternate `0/8` ↔ `8/0` on passes `0..11` |
   | Phase 2 `pass 11` (`b7/b8 = 8/0`) | `343a` | `3810` | Last failing pass |
   | Phase 2 `pass 12..14` (lock: 3× `b7 = 0, b8 = 8`) | `383a → 3c3a →` **`403a`** | `3c10 → 4010 →` **`4410`** | **15 total passes** (locks at pass `14`) |
   | After Phase 3 (`+0x0800` + `+0x20` + `65` bursts) | **`~4c13`** | **`~4c37`** | Repack − `0x80` → `010020 = 0453`, `011020 = 0477` |

   *(ChB PMU0 committed `012020 = 0471` and `013020 = 044f` correspond to final Phase 3 `aa = 4c31` and `4c0f`.)*
3. **Coarse = `0` (`001f`) after Phase 1**:
   - **Not expected.** Starting from `0800`, Phase 1 normally increments `aa` to `083a` / `0c10` (coarse `2`–`3`). Dropping to `001f` means the tracker decremented on all 97 bursts (`-97` fine steps) — update both `RxEn` MRW bursts above so `MR10`, `MR18`, `MR20 = 0x02`, and `MR31..34 = 0` are latched before Phase 1.
4. **ACSM restart between Phase 1 bursts**:
   - Restarting the ACSM (`0x020020 = 1 → 0`) does **not** reset `0x01<d>0aa`; the hardware tracker updates `0x01<d>0aa` incrementally in place until explicitly overwritten by software.
5. **Per-dbyte Phase 1 increment/decrement signal**:
   - During Phase 1 (`0x01f0a7 = 0x0200`, `0x01f0b1 = 0x0182`, `0x01f0b9/ba = 1`), each dbyte's hardware `RxEn` phase detector samples the **incoming `RDQS_t` level** at the current `0x01<d>0aa` gate delay on each `RDC` burst: one polarity (low/preamble) increments `aa` by `+1` fine step, and the opposite polarity (high) decrements `aa` by `-1` fine step (borrowing across coarse boundaries `0800 → 043f` and `0400 → 003f`).

<a id="an6"></a>

## AN6 — RxEn mode 0 MRW rank selection

- **Per-unit loop, separate `CS = 1` and `CS = 2`**: both the temporary 3-MRW burst (`MR10 |= 0x59`, `MR18 |= 0x10`, `MR46 = 0x00`) and the pattern 5-MRW burst (`MR20 = 0x02`, `MR33/34/31/32 = 0x00`) execute **inside the per-channel, per-rank loop** (`ChA R0 → ChB R0 → ChA R1 → ChB R1`), with single-channel gating (`0x020072/73/7e/7a = 0003/0000/0000/00f0` for ChA; `0000/0003/0000/000f` for ChB, + `0x02f0a0` pulse) and **separate `CS = 1` (Rank 0) and `CS = 2` (Rank 1)** — not `CS = 3` once before the rank loop.
- **`S3`/`S7` companion bits on the `RxEn` MRW slots**:
  - **Rank 0 (`cs = 1`)**: **`S3 = 0x0000`, `S7 = 0x0000`** (no companion bits set).
  - **Rank 1 (`cs = 2`)**: **`S3 = 0x0010`, `S7 = 0x0010`** (only bit 4 = `0x0010`; no other companion bits are set on either burst).

<a id="an7"></a>

## AN7 — Phase 1 routing after AN6

- **Single-channel gating across Phases 1–3**: **yes** — single-channel gating (`0x020072/73/7e/7a = 0003/0000/0000/00f0` for ChA; `0000/0003/0000/000f` for ChB, + `0x02f0a0` pulse) is set once per unit (`ChA R0 → ChB R0 → ChA R1 → ChB R1`) and maintained unchanged through all three `RxEn` phases.
- **Expected CSR values immediately before the first 97 bursts (`6400 MT/s`)**:
  - Banked `0x02002a = 0x0001`, `0x020037 = 0x041c`, `0x020041 = 0x0001`.
  - Per-dbyte `a7 / b1 / b9 / ba = 0x0200 / 0x0182 / 0x0001 / 0x0001` on every active dbyte.
- **Writes after the two MRW blocks**: **only `CSR[0x01f0b9] = 0x0001` and `CSR[0x01f0ba] = 0x0001`** are written between the pattern 5-MRW burst and the 97-burst Phase 1 launch (around loading the Phase 1 slot-0 burst). No other routing or tracker CSR is reapplied after the MRW blocks.
- **Temporary SRAM write gate**: restoring the host SRAM/CSR access gate (`0x0d0000 = 0 → 1`) does **not** affect slot 0 tracking after restoration, and `0x02002a` stays `1` throughout `RxEn`.

<a id="an8"></a>

## AN8 — PMU-side ACSM SRAM access during RxEn

- **PMU-side ACSM SRAM address and sequence**: load temporary MRWs, pattern MRWs, and Phases 1 and 2 using **direct 16-bit halfword writes to `ARC 0x90082000 + 2 * word_idx`** (CSR `0x041000 + word_idx`; slot `s` at `word_idx = 4 * s`) while keeping **`0x02002a = 1` and `0x020041 = 1`** unchanged — no toggling of `0x020041`, `0x02002a`, or `0x020037[6]` is needed.
- **Direct readback and gate toggling**: direct readback from `0x90082000 + 2 * word_idx` is valid while `0x02002a = 1` and `0x020041 = 1`. Temporarily toggling `0x020041`/`0x02002a` and `0x020037[6]` before launch does not introduce persistent tracking error after restoration.
- **Load-to-launch timing**: there is **no maximum time limit** between loading ACSM SRAM blocks and launching bursts; only the minimum **6 DFI clocks** between writing `CSR[0x020027]` and setting `CSR[0x020020] = 1` is required.
- **`b7`/`b8` while `0x01f0b1 = 0x0182` and Phase 1 detector input**: the Phase 1 hardware `RxEn` phase detector samples the **incoming `RDQS_t` strobe directly**, **independently of the PG expected words (`0x070<l>24..2b`)**. Although `b7`/`b8` still accumulate the 8-beat comparison windows (`97 × 8 = 776` beats, plus `8` on the post-`+0x20` single burst), they are **not read or used** during Phase 1; only Phase 2 (`0x01f0b1 = 0x0081`, `0x01f0b3/b4 = 0x01ff`, `0x01f0b0 = 0x0030`) uses `b7`.

<a id="an9"></a>

## AN9 — RDQS_t input, per-unit RxEn lifecycle, and Phase 2 re-evaluation

### Per-dbyte `RDQS` input and receiver-enable CSRs at Phase 1 entry (`6400 MT/s`, PMU0)

| CSR | Dbyte 0 | Dbyte 1 | Dbyte 2 | Dbyte 3 | Role |
|---|---:|---:|---:|---:|---|
| `0x01<d>0a3` | `0000` | `000c` | `0000` | `000c` | Live training value (`0b33/0b3f` is restored only at PMU exit, not during `RxEn`) |
| `0x01<d>00f` | `1006` | `1006` | `1006` | `1006` | Live training value (`1089` is written by the host post-training table after PMU halt) |
| `0x01<d>000` | `0006` | `0006` | `0006` | `0006` | Live training value (`0005` is post-training) |
| `0x01<d>00a` | `0000` | `0000` | `0000` | `0000` | Cleared at unit entry; restored to `1` in unit teardown |
| `0x01<d>005`, `0x01<d>00b` | `0000` | `0000` | `0000` | `0000` | WrLvl feedback disabled |
| `0x01<d>057` | `0000` | `0000` | `0000` | `0000` | Live training value (`0001` is written by the host post-training table after PMU halt) |
| `0x01<d>0a2` | `0002` | `0002` | `0002` | `0002` | `RxEn` receiver mode (pulsed `0020 → 0000` in teardown) |
| `0x01<d>0a7` | `0200` | `0200` | `0200` | `0200` | `RxEn` hardware tracker enable (cleared to `0` in teardown) |
| `0x01<d>0b0`, `0x01<d>0b1` | `0030`, `0182` | `0030`, `0182` | `0030`, `0182` | `0030`, `0182` | Phase 1 tracker mode |
| `0x01<d>0b5` (lane 0) | `1` (ChA) / `0` (ChB) | `1` (ChA) / `0` (ChB) | `0` (ChA) / `1` (ChB) | `0` (ChA) / `1` (ChB) | **Active dbytes only** — clear `0x01<d>fb5 = 0` on inactive dbytes |
| `0x01<d>0b9`, `0x01<d>0ba` | `0001`, `0001` | `0001`, `0001` | `0001`, `0001` | `0001`, `0001` | Capture/compare enables (set after pattern 5-MRW) |
| `0x01<d>0be` (lane 0) | `0001` | `0001` | `0001` | `0001` | Lane-0 feedback select (`0x01ffbe = 0`, `0x01f0be = 1`) |
| `0x03f084`, `0x02f059` | `0000`, `0003` | — | — | — | Global `RxEn` routing/enable (restored to `1`, `0` in teardown) |

- **Direct strobe indicator & missing strobe vs constant polarity**: no separate hardware CSR exposes raw `RDQS_t` activity or sampled level independently of `0x01<d>0aa` and `b7`/`b8`. A missing strobe fails to produce the alternating `b7/b8` `0/8 ↔ 8/0` progression in Phase 2 (`b1 = 0x0081`, `b3/b4 = 0x01ff`, `b0 = 0x0030`); when Phase 2 captures `8` beats per sample and locks cleanly, a monotonic `-1`/burst decrement in Phase 1 (`0800 → 003f` / `001f`) indicates the initial gate phase (`0800`) sampled the high half of `RDQS_t` rather than a missing strobe.

### Phase 2 early 3-match re-evaluation

- Phase 2 uses **only `(hist[d] & 7) == 0`** (3 consecutive `b7 == 0` passes) with no extra pass-count qualification.
- **Keep updating `hist[d]` while any active dbyte on the channel is still stepping**: do **not** permanently freeze a dbyte on its first 3-zero run if the companion dbyte on the same channel is still stepping. Re-evaluating `hist[d] = (hist[d] << 1) | (b7 != 0)` on every pass allows a spurious early 3-zero run to resume `aa += 0x0400` if a subsequent pass returns `b7 != 0`.

### Required per-unit `RxEn` entry, teardown, and `MR10`/`MR18`/`MR46` restore

Execute the complete lifecycle **for every unit (`ChA R0 → ChB R0 → ChA R1 → ChB R1`)**:

1. **Unit entry**: set single-channel gating (`0x020072/73/7e/7a` + 32-DFI-clock `0x02f0a0` pulse); write `0x03f084 = 0`, `0x01f00a = 0`, `0x02002a | pstate = 1`, `0x020041 | pstate = 1`; apply the 16-entry setup table and **clear `0x01<d>fb5 = 0` on inactive dbytes**; issue the 5-write `0x01f0bb` sticky clear and `0x020079 = 1 → 0`.
2. **Unit MRWs**: issue the temporary 3-MRW burst (`slots 0–11`, stop `11`, NOP `0b00/0800`) with **`MR10 = 0x59` unconditionally** (exact value, not ORed with the shadow), `MR18 = MR18_shadow | 0x10`, `MR46 = 0x00`, followed by the pattern 5-MRW burst (`slots 0–19`, stop `19`, NOP `7b00/0400`: `MR20 = 0x02`, `MR33/34/31/32 = 0x00`).
3. **Phases 1–3 and commit**: run Phases 1, 2, and 3 and commit `0x01<d>0<0x20 + rank>` for the active channel's dbytes.
4. **Unit teardown and MR restore (mandatory per unit)**: write `0x01f0a7 = 0`, `0x01f0a2 = 0x0020 → 0x0000`, `0x02f059 = 0`, `0x01f0b1 = 0`, `0x03f084 = 1`, `0x01f00a = 1`, `0x020041 | pstate = 0`, pulse **`0x02f0a0 = 1`, wait 32 DFI clocks, `0`**, and then **issue a closing 3-MRW burst (`slots 0–11`, stop `11`, NOP `0b00/0800`) restoring `MR10`, `MR18`, and `MR46` to their original shadow values (`0x58`, `0x0d`, `0x00` on K3)**. Omitting this restore leaves `MR10 = 0x59` (`RxEn` preamble/postamble) and `MR18[4] = 1` (`WCK Always On`) active during subsequent units and `1D RdDQS`.

<a id="an10"></a>

## AN10 — Closing MRW SRAM access and live vs post-training CSRs

- **Closing 3-MRW SRAM access with `0x020041 = 0`**: uses the **exact same direct 16-bit halfword writes to `ARC 0x90082000 + 2 * word_idx`** (CSR `0x041000 + word_idx`) with `0x020041 = 0` and `0x02002a = 1`, with **no** `0x020037[6]` toggle.
- **Live vs post-training `a3`/`0f`/`00`/`57` values (correction to AN9)**:
  - The `0b33/0b3f`, `1089`, `0005`, and `0001` values previously listed in AN9 were post-training values, not live Phase 1 entry readbacks.
  - Throughout `RxEn` and `RdDQS`, the live values remain **`a3 = 0000 / 000c / 0000 / 000c`**, **`0f = 1006`**, **`00 = 0006`**, and **`57 = 0000`**.
  - The PMU does **not** temporarily restore `a3` or `0f` for `RxEn`: `a3` (`0b33/0b3f`) is restored only at PMU exit, and `0f` (`1089`), `00` (`0005`), and `57` (`0001`) are updated after PMU halt by the host post-training table.

<a id="an11"></a>

## AN11 — Complete RxEn Phase 1/2 reference trace (all four units)

Measured `0x01<d>0aa` (`RxEn` delay) and `0x01<d>0b7`/`0x01<d>0b8` (`b7`/`b8` comparator counters) across all four training units at `6400 MT/s`. Inactive dbytes remain at `0800` throughout each unit.

### PMU0 (`0xcb000000`) — all four units (`15` Phase 2 passes each, `passes 0..14`)

| Unit | Active dbytes | After 97 bursts | After `+0x20` fine step | Phase 2 `pass 0` entry | Phase 2 lock (`pass 14`) |
|---|---|---:|---:|---:|---:|
| `ChA R0` | `d0 / d1` | `0819 / 0837` | `0839 / 0c17` | `0838 / 0c16` | `4038 / 4416` |
| `ChB R0` | `d2 / d3` | `0831 / 080d` | `0c11 / 082d` | `0c10 / 082c` | `4410 / 402c` |
| `ChA R1` | `d0 / d1` | `081d / 083b` | `083d / 0c1b` | `083c / 0c1a` | `403c / 441a` |
| `ChB R1` | `d2 / d3` | `0833 / 080f` | `0c13 / 082f` | `0c12 / 082e` | `4412 / 402e` |

- **Post-step nudge**: on every active dbyte of all four units, the single burst immediately following the `+0x20` fine step decrements `0x01<d>0aa` by **`-1` fine step** before Phase 2 `pass 0`.
- **PMU0 `b7`/`b8` sequence (identical across all four units and both active dbytes)**:
  - Even passes `0, 2, 4, 6, 8, 10`: `b7 = 0000`, `b8 = 0008`.
  - Odd passes `1, 3, 5, 7, 9, 11`: `b7 = 0008`, `b8 = 0000`.
  - Lock passes `12, 13, 14`: three consecutive `b7 = 0000`, `b8 = 0008` (`+14 × 0x0400` coarse steps from `pass 0` entry).

### PMU1 (`0xcc000000`) — all four units

| Unit | Active dbytes | After 97 bursts | After `+0x20` fine step | Phase 2 `pass 0` entry | Phase 2 lock | Passes |
|---|---|---:|---:|---:|---:|---:|
| `ChA R0` | `d0 / d1` | `0813 / 0823` | `0833 / 0c03` | `0832 / 0c02` | `4032 / 4402` | `15` (`0..14`) |
| `ChB R0` | `d2 / d3` | `040b / 0833` | `042b / 0c13` | `042a / 0c12` | `442a / 4412` | `17` (`d3@14`, `d2@16`) |
| `ChA R1` | `d0 / d1` | `0811 / 0819` | `0831 / 0839` | `0830 / 0838` | `4030 / 4038` | `15` (`0..14`) |
| `ChB R1` | `d2 / d3` | `0407 / 0831` | `0427 / 0c11` | `0426 / 0c10` | `4426 / 4410` | `17` (`d3@14`, `d2@16`) |

- On PMU1 `ChA R0`/`ChA R1`, the `b7`/`b8` sequence is identical to PMU0 (`0/8 ↔ 8/0` on `0..11`, 3× `0/8` on `12..14`).
- On PMU1 `ChB R0`/`ChB R1`, `d2` starts one coarse step lower (`04xx` vs `08xx` on `d3`): `d3` locks at `pass 14` (`4412` / `4410`) and remains frozen with `0/8` on passes `15..16`, while `d2` continues alternating through `pass 13` (`8/0`) and locks with 3× `0/8` on `passes 14, 15, 16` (`442a` / `4426`).

<a id="an12"></a>

## AN12 — WrLvl Part B seed conversion, LPCA MR12, and Rank-1 DevInit MRWs

### WrLvl Part A → Part B `0x01<d>02a/2b` conversion and progression

- **Software conversion before `+0x20` (no hardware transfer)**: when transferring Part A's `0x01<d>0aa` (`coarse` in `[15:10]`, `fine` in `[5:0]`) to `0x01<d>02a/2b` (`coarse` in `[11:6]`, `fine` in `[5:0]`), software converts the coarse field **before** writing `0x01<d>02a/2b`:
  `val_2a = ((raw_aa & 0xfc00) >> 4) | (raw_aa & 0x03ff)`.
- Subsequent Part B operations (`+0x20` before sync, `% (DfiFreqRatio << 6)` = `% 0x100` after sync, `+0x80` coarse search, and `-0x20` on lock) operate directly on `0x01<d>02a/2b` in `[10:6]`/`[5:0]` format.

| Stage (PMU0 R0 example) | Dbyte 0 (`01002a`) | Dbyte 1 (`01102a`) | Dbyte 2 (`01202a`) | Dbyte 3 (`01302a`) |
|---|---:|---:|---:|---:|
| Raw Part A `0x01<d>0aa` | `2000` | `1c18` | `1c2a` | `200a` |
| After Part A write (converted) | `0200` | `01d8` | `01ea` | `020a` |
| Before sync (`+ 0x20`) | `0220` | `01f8` | `020a` | `022a` |
| After normalization (`% 0x100`) | `0020` | `00f8` | `000a` | `002a` |
| At Part B lock (before `- 0x20`) | `0220` | `01f8` | `020a` | `022a` |
| Final committed (`- 0x20`) | `0200` | `01d8` | `01ea` | `020a` |

### LPCA `MR12` and Rank-1 `DevInit` MRW descriptors at `6400 MT/s`

- **Channel selection**: single-channel gating per `(channel, rank)` unit (`ChA`: `020072/73/7e/7a = 0003/0000/0000/00f0`; `ChB`: `0000/0003/0000/000f`; each with a 32-DFI-clock `0x02f0a0` pulse), restored to both channels (`0003/0003/0000/0000`) afterward. Ranks are addressed individually (`cs = 1` for Rank 0, `cs = 2` for Rank 1).
- **Clock mode and descriptor format during `DevInit` / `LPCA` (`mult_en = 1`, `MsgMisc[3] = 0`)**:
  - Uses the **low-speed CA clock mode** (`0x02007a = 0x00ff`, `0x020042 = 0x0108`, `0x020044 = 0x0006`, `0x02002a = 0x0001`, `0x020041 = 0x0000` at `6400 MT/s`, wait 11 µs, restore `0x02007a/7e`; restored to `0x020042 = 0`, `0x020044 = 0`, wait 11 µs on exit).
  - Leading NOP: `0000 0000 0000 4b00` / `0000 0000 0000 0000` (5 low-speed units).
  - Each MRW is **4 slots (16 halfwords)** with `cs_hi = (cs & 3) << 14`, **`s3 = (cs & 2) ? 0x0010 : 0x0000`**, and `f = ((op >> 1) & 0x40) | 0x08`:
    - Slot 0: `{ cs_hi | 0x2c58, 0000, 0000, s3 }`
    - Slot 1: `{ ((ma & 0x7f) << 7) | (ma & 0x7f), 0000, 0000, 0000 }`
    - Slot 2: `{ cs_hi | (f << 7) | f, 0000, 0000, s3 }`
    - Slot 3: `{ ((op & 0x7f) << 7) | (op & 0x7f), 0000, 0000, 0000 }`
  - Example `MR12` (`ma = 0x0c`, `op = 0x27`):
    - **Rank 0 (`cs = 1`)**: `6c58 0000 0000 0000` / `060c 0000 0000 0000` / `4408 0000 0000 0000` / `13a7 0000 0000 0000`
    - **Rank 1 (`cs = 2`)**: `ac58 0000 0000 0010` / `060c 0000 0000 0000` / `8408 0000 0000 0010` / `13a7 0000 0000 0000`
  - Trailing delay after each low-speed MRW: `0000 0000 0000 5b00` / `0000 0000 0000 0000` (6 low-speed units) for general MRs (including `MR12`); `MR16` uses `0000 0000 0000 7b00` / `0000 0000 0000 0800` (24 units) before `5b00 / 0000`.
- **High-speed clock mode (`mult_en = 0` or `MsgMisc[3] = 1`, `0x020042 = 0`, `0x020044 = 0`)**:
  - Uses standard **2-slot MRWs** with **`S3 = S7 = 0x0010` whenever `cs & 2` is set** (both `cs = 2` Rank 1 and `cs = 3` both ranks), and `S3 = S7 = 0x0000` for `cs = 1` (Rank 0).
  - Example `MR12` (`ma = 0x0c`, `op = 0x27`): Rank 0 `4658 0000 0000 0000` / `5388 0000 0000 0000`; Rank 1 `8658 0000 0000 0010` / `9388 0000 0000 0010`.
  - Trailing delay at `6400 MT/s`: **`0000 0000 0000 0b00` / `0000 0000 0000 0800`** (`r = 16`, 34 DFI clocks; not `2b00 / 0000`).

<a id="an13"></a>

## AN13 — Cold DevInit burst boundaries, ZQ MPC transition, and `0x020041`

- **Full replacement in cold `DevInit` (`MsgMisc = 0x01`, `mult_en = 1`, `MsgMisc[3] = 0`)**: the single-channel, single-rank, low-speed 4-slot MRW path of AN12 replaces the **entire** cold `DevInit` MRW sequence — **including all shared MRs**. No combined `cs = 3` / `2b00` high-speed burst is used on this path.
- **Unit order and per-unit launch boundaries**: every per-unit batch runs in **`ChA R0 → ChB R0 → ChA R1 → ChB R1`** order, with **one ACSM one-shot launch per `(channel, rank)` unit** (`ChA`: `020072/73/7e/7a = 0003/0000/0000/00f0`; `ChB`: `0000/0003/0000/000f`; `cs = 1` for R0, `cs = 2` for R1). Each unit enters low-speed clock mode (`0x020042 = 0x0108`, `0x020044 = 0x0006`, wait 11 µs) before launch and restores `0x020042 = 0`, `0x020044 = 0` (wait 11 µs) after launch; both channels (`0003/0003/0000/0000`) are restored at the end of each batch.
- **Exact cold `DevInit` sequence and clock state at the ZQ MPC transition**:
  1. **Post-`MemResetL` NOP flush**: low-speed clock (`0x0108 / 0x0006`) → low-speed NOP burst → restore `0x020042 = 0`, `0x020044 = 0`.
  2. **Batch 1 (`MR28`)**: 4 launches (`ChA R0 → ChB R0 → ChA R1 → ChB R1`, 4-slot `MR28` + `5b00/0000`), ending with `0x020042 = 0`, `0x020044 = 0` and both channels restored (`0003/0003/0000/0000`).
  3. **Transition to ZQ MPC**: entered with **high-speed clock (`0x020042/44 = 0`)** and **both channels enabled**; ZQ MPC then switches to **low-speed clock (`0x020042 = 0x0108`, `0x020044 = 0x0006`, wait 11 µs)** and issues **1 broadcast ZQ MPC launch** (both channels, both ranks, `4b00/0000` lead + `0x25`/`0x26` MPC + 16-unit NOP), leaving the low-speed clock active into Batch 2.
  4. **Batch 2 (`MR16`, `MR1`)**: 4 units (`ChA R0 → ChB R0 → ChA R1 → ChB R1`), each launching `MR16 = 0x40` (`7b00/0800` + `5b00/0000`) + `MR1` (`5b00/0000`), followed immediately by **1 per-unit ZQ MPC launch** in low-speed mode, then restoring `0x020042/44 = 0` (and both channels at batch exit).
  5. **After `LPCA` — Batch 3 (full MR table commit)**: 4 launches (`ChA R0 → ChB R0 → ChA R1 → ChB R1`) emitting **all MRs** (all shared MRs plus per-rank `MR12/14/15/17/24/30`, with `MR16 = (MR16 & 0xfb) | 0x41`), each entering/exiting low-speed clock mode, followed by **1 broadcast `MR16 |= 0x04` launch** (both channels, both ranks) in low-speed clock mode and final restore `0x020042/44 = 0`.
- **`CSR[0x020041]` during SRAM loading vs launch**: **`0x020041 | pstate = 0x0000`** (with `0x02002a = 0x0001`) during **both** direct SRAM loading and ACSM launch throughout cold `DevInit` and `LPCA` (no `0x020041` or `0x020037[6]` toggle; `0x020041 = 1` is only enabled later in `WrLvl` and `RxEn`).

<a id="an14"></a>

## AN14 — Exact AN13 payloads, slot counts, and per-unit ZQ MPC at `6400 MT/s`

- **Post-`MemResetL` flush (`MsgMisc = 0x01`, `mult_en = 1`)**: **not** a single `4b00/0000` pair. In low-speed clock mode (`0x020042 = 0x0108`, `0x020044 = 0x0006`), it queues **14 slots** (7 NOP pairs): `8` units (`7b00 / 0000`), `10` units (`1b00 / 0400`), `1` unit (`0000 / 0000`), `150` units (`5b00 / 4800`), followed by the 6-slot flush tail (`16` units `7b00 / 0400`, `1` unit `0000 / 0000`, `10` units `1b00 / 0400`), then launches and restores `0x020042/44 = 0`.
- **Initial `MR28` operand**: uses the **unmodified `MR28` shadow** from the message block (`MR28_A0/A1/B0/B1`, no OR/masking). Each of the 4 `MR28` launches is **14 slots** (`2` lead `4b00/0000` + `4` `MR28` + `2` trail `5b00/0000` + `6` flush tail).
- **Batch 2 (`MR16`, `MR1`) slot count**: **22 slots** per unit (`2` lead `4b00/0000` + `4` `MR16 = 0x40` + `2` `7b00/0800` + `2` `5b00/0000` + `4` `MR1` + `2` `5b00/0000` + `6` flush tail).
- **Batch 3 (full MR table commit) order and slot count**: iterates **22 MRs** in the order
  `MR16, MR18, MR1, MR2, MR3, MR20, MR10, MR28, MR41, MR46, MR17, MR11, MR13, MR21, MR22, MR25, MR12, MR14, MR15, MR24, MR30, MR19`
  (not the 18-MR Chapter 07 list), for **148 slots** per unit: `2` lead (`4b00/0000`) + `8` (`MR16`: 4 MRW + `7b00/0800` + `5b00/0000`) + `6` (`MR3` preamble: `5b00/0000` + 2-slot `0x2c`/`0x2d` + `5b00/0000`) + `21 × 6 = 126` (remaining 21 MRs, each 4 MRW + `5b00/0000`) + `6` (flush tail).
- **Per-unit ZQ MPC**: **yes**, identical to the broadcast ZQ MPC except using the per-unit `cs` mask (`cs = 1` for R0, `cs = 2` for R1) — **`OP = 0x86`** (`cmd 0x25` + `cmd 0x26`), preceded by `4b00/0000` (5 units, 2 slots), followed by a **single 16-unit NOP (`7b00/0400`, 2 slots)** plus the **6-slot flush tail** (`16` units `7b00/0400`, `1` unit `0000/0000`, `10` units `1b00/0400`) = **12 slots total** (48 halfwords).

<a id="an15"></a>

## AN15 — `0x01<d>0b9` capture enable in 1D and 2D `RdDQS`

- **Broadcast write and pre-launch readback (`Pattern 4` slots `200–217` and `Pattern 0` 2D)**: neither 1D nor 2D `RdDQS` writes `0x01f0b9` or `0x01f0ba`; **both inherit `0x01<d>0b9 = 0x0001` and `0x01<d>0ba = 0x0001`** on all four dbytes from `RxEn`.
- **Erratum to Chapter 07 line 615**: `0x01f0b9 = 0x00ff` belongs to `WrDq`, not `RdDQS`. Use **`0x01f0b9 = 0x0001`** and **`0x01f0ba = 0x0001`** for both 1D (`Pattern 4`) and 2D (`Pattern 0`) `RdDQS`.

<a id="an16"></a>

## AN16 — `MR3` preamble halfwords, flush-tail scope, `MR46`, and per-unit indexing

- **`MR3` preamble commands `0x2c`/`0x2d` (exact 8 halfwords)**: emitted **immediately before `MR3`**, bracketed by `5b00 / 0000` (6-unit NOP, 2 slots) before and `5b00 / 0000` (2 slots) after, followed immediately by the 4-slot `MR3` write:
  - **Rank 0 (`cs = 1`)**: `5c38 0000 0000 0000` (`0x2c`), `6040 0000 0000 0000` (`0x2d`).
  - **Rank 1 (`cs = 2`)**: `9c38 0000 0000 0010` (`0x2c`), `a040 0000 0000 0010` (`0x2d`).
- **6-slot flush tail scope**: **yes**, the 6-slot flush tail (`7b00/0400`, `0000/0000`, `1b00/0400`) applies unconditionally to every low-speed MRW launch:
  - Standalone low-speed `MR12`: `2` (`4b00/0000`) + `4` (`MR12`) + `2` (`5b00/0000`) + `6` (flush tail) = **14 slots**.
  - Final broadcast `MR16 |= 0x04` (`cs = 3`, both channels): splits around the FSP-OP switch into **two 12-slot launches**, each ending with the 6-slot flush tail — first `2` (`4b00/0000`) + `4` (`MR16`, `S0 = ec58`, `S3 = S11 = 0010`) + `6` (flush tail), followed by the FSP switch delay and a second 12-slot post-switch NOP flush (`2` `4b00/0000` + `2` `7b00/0800` + `2` `5b00/0000` + `6` flush tail).
- **`MR46` and per-unit operand indexing**:
  - **`MR46 = 0x00`** on all four units (no message-block input field).
  - Every other MR in the 22-entry Batch 3 table is indexed **per unit (`A0`, `A1`, `B0`, `B1`)** from its 4-byte contiguous block in the message block (shared MRs simply hold identical bytes across `A0/A1/B0/B1` on K3).

<a id="an17"></a>

## AN17 — Cold FSP switch delay, clock state, and first `RDC`

- **Exact sequence between the two final 12-slot launches (`MR16 |= 0x04` FSP-OP switch, when `(MR1 & 0x08) != 0` or `(MR20 & 0x0f) != 0`)**:
  1. Execute the **first 12-slot launch** (`4b00/0000` + 4-slot `MR16 |= 0x04` broadcast `cs = 3`, both channels enabled + 6-slot flush tail) in **low-speed clock mode** (`CSR[0x020042] = 0x0108`, `CSR[0x020044] = 0x0006`).
  2. Wait **`max(15 ns, 8 DFI clocks)`**.
  3. Update the three per-Pstate read-mode / clock-mode CSRs from `MR1` and `MR20`:
     - **`CSR[0x020015 | pstate] = (MR20 & 0x0c) | ((MR1 >> 3) & 1)`** (`0x0000` at `6400 MT/s` with `MR1 = 0xb0`, `MR20 = 0x02`; see AN22).
     - **`CSR[0x01f00b | pstate] = ((MR20 & 0x03) == 0) ? 2 : 0`** (`0x0000` on K3).
     - **`CSR[0x01f005 | pstate] = ((MR20 & 0x03) == 0) ? 1 : 0`** (`0x0000` on K3).
  4. Wait **`max(200 ns, 8 DFI clocks)`**.
  5. Execute the **second 12-slot post-switch launch** (`4b00/0000` + `7b00/0800` + `5b00/0000` + 6-slot flush tail) **still in low-speed clock mode** (`CSR[0x020042] = 0x0108`, `CSR[0x020044] = 0x0006`, both channels enabled).
  6. **After** the second 12-slot launch completes, restore high-speed clock mode (`CSR[0x020042] = 0x0000`, `CSR[0x020044] = 0x0000`, wait `11 µs`).
- **Between the last `RxEn` restore and the first 5-MRW `RDC` setup**: **no** additional FSP-activation or clock-switch operation is required. The selected FSP is already active for high-speed reads after step 6 above (and is already used by `RxEn`); the only FSP-switch PHY register update that must already be in place for `1D RdDQS` is step 3 (`CSR[0x020015 | pstate]`, `0x01f00b | pstate`, `0x01f005 | pstate`).

<a id="an18"></a>

## AN18 — `RdDQS` axes and Pattern 0 (`WFF`/`RFF`) slots at `6400 MT/s`

- **Reconciling `0x01<d><l>4e/4f` and `0x01<d><l>10..13` (both 1D and 2D `RdDQS`)**:
  - **Yes — the same axis mapping holds for both 1D and 2D `RdDQS`**:
    - **`CSR[0x01<d><l>4e]`** (Pass 1 / rising `RxClkT`) and **`CSR[0x01<d><l>4f]`** (Pass 2 / falling `RxClkC`) are the **outer RX VrefDAC** registers (`0..127`).
    - **`CSR[0x01<d><l>10..13]`** are the **inner packed `RxClk` delay** registers (`0x10` = Rank 0 Pass 1 `RxClkT`, `0x11` = Rank 1 Pass 1 `RxClkT`, `0x12` = Rank 0 Pass 2 `RxClkC`, `0x13` = Rank 1 Pass 2 `RxClkC`).
    - `WrDq` transmit DQ delays use **`CSR[0x01<d><l>26..29]`**, not `0x10..13`. (The early summary lines in Chapter 07 have been updated to match.)
- **Pattern 0 `WFF`/`RFF` length (`200–221` vs `200–219`)**:
  - On K3 at `6400 MT/s` (`DfiFreqRatio = 4`), **both `RdDQS 2D` and `WrDq`** use the identical **22-slot sequence (`200–221`, `CSR[0x020022 | pstate] = 200`, `CSR[0x020023 | pstate] = 221`)** with `CSR[0x070060] = 0x008c`, `CSR[0x070065] = 0x0000`, `CSR[0x020027] = 0x000f`.
  - The earlier 20-slot (`200–219`) table simply omitted the two trailing all-zero padding slots `220–221` emitted by the final `DES` terminator (and retained `S3[4] = 1` from a Rank 1 capture). No configuration on K3 at `6400 MT/s` selects `200–219`.
- **Complete 22-slot Pattern 0 table (`200–221`) at `6400 MT/s`**:
  - Rank-dependent slots are **`204, 205, 206, 208, 212, 213, 214, 216`**: **Rank 0 (`cs = 1`)** uses `S0[15:14] = 0b01` (`0x4xxx`) with **`S3[4] = 0`**; **Rank 1 (`cs = 2`)** uses `S0[15:14] = 0b10` (`0x8xxx`) with **`S3[4] = 1`** (`0x0010`). All other slots are identical across ranks:

  | Slot | Rank 0 (`cs = 1`) | Rank 1 (`cs = 2`) | Role |
  |---:|---|---|---|
  | `200` | `0000 0000 0000 0080` | `0000 0000 0000 0080` | Lead `DES` |
  | `201` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `202` | `0000 0000 0000 2b00` | `0000 0000 0000 2b00` | Lead NOP (`r = 10` lo) |
  | `203` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | Lead NOP (`r = 10` hi) |
  | `204` | `4000 0000 0000 0400` | `8000 0000 0000 0410` | `DES` |
  | `205` | `401c 00d0 0000 0000` | `801c 00d0 0000 0010` | `CAS(WS_WR)` |
  | `206` | `4060 0084 0000 7f00` | `8060 0084 0000 7f10` | `WFF` |
  | `207` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `208` | `4000 0000 0000 0400` | `8000 0000 0000 0410` | `DES` |
  | `209` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `210` | `0000 0000 0000 3f00` | `0000 0000 0000 3f00` | `WFF→RFF` NOP (`r = 11` lo) |
  | `211` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | `WFF→RFF` NOP (`r = 11` hi) |
  | `212` | `4000 0000 0000 0400` | `8000 0000 0000 0410` | `DES` |
  | `213` | `402c 0d00 0000 0000` | `802c 0d00 0000 0010` | `CAS(WS_RD)` |
  | `214` | `4020 0803 0000 7f00` | `8020 0803 0000 7f10` | `RFF` |
  | `215` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `216` | `4000 0000 0000 2e00` | `8000 0000 0000 2e10` | `DES` (`wait = 4`) |
  | `217` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | Companion |
  | `218` | `0000 0000 0000 0500` | `0000 0000 0000 0500` | Trailing `DES` #1 |
  | `219` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `220` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Trailing `DES` #2 |
  | `221` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |

<a id="an19"></a>

## AN19 — `MxRdLat` measurement contract

- **Channel and rank selection**:
  - **Channels**: both channels enabled simultaneously (`0x020072 = CsPresentChA`, `0x020073 = CsPresentChB`, `0x02007e = 0`, `0x02007a = 0`, plus a `CSR[0x02f0a0]` 32-DFI-clock pulse).
  - **Ranks**: iterates **`rank = 1` down to `0`**, skipping any rank absent in `CsPresent`.
- **Initial comparator and pattern-generator controls**:
  - `CSR[0x01ffb0] = CSR[0x0100b0] | 0x0004` (at `DfiFreqRatio == 4`).
  - `CSR[0x07f060] = 0x0088` (or `0x008c` when inverted-pattern mode is enabled; `0x0008`/`0x000c` at ratio 2), `CSR[0x07f061..64] = 0xffff`, `CSR[0x07f065] = 0x0000`.
  - 5-write sticky clear on `CSR[0x01f0bb]` (`0x0000 → 0x01ff → 0x03ff → 0x01ff → 0x0000`).
  - `CSR[0x01f0b9] = 0x00ff`, `CSR[0x01f0ba] = 0x0001`, `CSR[0x01f0a7] = 0x0000`, `CSR[0x01f0b3] = 0x01ff`, `CSR[0x01f0b4] = 0x01ff`, `CSR[0x01f0b1] = 0x0001`.
  - Arm comparator bit 0 on active dbytes: `CSR[0x01ffb5] = 0x0000`, then `CSR[0x01<d>fb5] = 0x0001` (clearing lane 8 `0x01f8b5 = 0` when DBI is disabled).
  - `CSR[0x07f0d6] = 0x0100`, `CSR[0x07f0d7] = 0x0100`, pulse `CSR[0x020079]` (`1 → 0`), `CSR[0x07f011] = 0x0016` (or `0x0010` when Pattern 0 write-FIFO mode is not active).
  - Burst repeat count `CSR[0x020027] = 0x000f` (`16` bursts), or `0x0000` (`1` burst) when `MsgMisc[2]` is set.
- **ACSM payload (11 command calls → 20 slots, `slots 0–19`, `start = 0`, `stop = 19` at `6400 MT/s`)**:
  - The 11 command calls expand to **20 ACSM slots (`0–19`)** starting at slot `0` — the same `WFF → RFF` body as Pattern 0 without the 4-slot `200–203` preamble, with `cs = 0` on idle `DES` slots (`0, 4, 8, 12`) and an extra 2-slot `DES` end-of-burst flush (`18–19`):

  | Slot | Rank 1 (`cs = 2`) | Rank 0 (`cs = 1`) | Role |
  |---:|---|---|---|
  | `0` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | `DES` |
  | `1` | `801c 00d0 0000 0010` | `401c 00d0 0000 0000` | `CAS(WS_WR)` |
  | `2` | `8060 0084 0000 7f10` | `4060 0084 0000 7f00` | `WFF` |
  | `3` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `4` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | `DES` |
  | `5` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `6` | `0000 0000 0000 3f00` | `0000 0000 0000 3f00` | `WFF→RFF` NOP (`r = 11` lo) |
  | `7` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | `WFF→RFF` NOP (`r = 11` hi) |
  | `8` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | `DES` |
  | `9` | `802c 0d00 0000 0010` | `402c 0d00 0000 0000` | `CAS(WS_RD)` |
  | `10` | `8020 0803 0000 7f10` | `4020 0803 0000 7f00` | `RFF` |
  | `11` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `12` | `0000 0000 0000 2e00` | `0000 0000 0000 2e00` | `DES` (`wait = 4`) |
  | `13` | `0000 0000 0000 0400` | `0000 0000 0000 0400` | Companion |
  | `14` | `0000 0000 0000 0500` | `0000 0000 0000 0500` | Trailing `DES` #1 |
  | `15` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `16` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Trailing `DES` #2 |
  | `17` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |
  | `18` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Trailing `DES` #3 |
  | `19` | `0000 0000 0000 0000` | `0000 0000 0000 0000` | Companion |

- **Candidate order**: **ascending `cand = start_cand .. 31` (`0x00..0x1f`, inclusive)**, starting at `0` for Rank 1 and resuming from the running maximum `overall_lat` for Rank 0. For each candidate:
  1. Write `cand` to `CSR[0x02f00d | pstate]` and every active dbyte's `CSR[0x01<d>000 | pstate]`.
  2. Wait `20` DFI clocks.
  3. Pulse `CSR[0x02f0a0]` (`1`, wait 32 DFI clocks, `0`).
  4. Launch ACSM `slots 0–19` with `CSR[0x020027] = 0x000f` (or `0` if `MsgMisc[2] = 1`).
- **Pass condition on `CSR[0x01<d>0bd]`**: bitwise-OR `CSR[0x01<d>0bd]` across all active dbytes, then issue the 5-write sticky clear on `CSR[0x01f0bb]`. The candidate **passes iff the OR is `0x0000`** (`CSR[0x01<d>0bd] == 0` on every active dbyte). Stop at the **first (smallest) passing candidate** for that rank.
- **Aggregation across ranks and teardown**: take **`overall_lat = max(overall_lat, rank_cand)`** across all present ranks (fail if no rank passes), compute **`min(overall_lat + DFIMRLMargin, 31)`**, write it to `CSR[0x02f00d | pstate]` and every active dbyte's `CSR[0x01<d>000 | pstate]`, pulse `CSR[0x02f0a0]`, and clear `CSR[0x01f0b3] = 0`, `CSR[0x01f0b4] = 0`, `CSR[0x01f0b1] = 0`.

<a id="an20"></a>

## AN20 — PHY `RdDCA`, PHY `WrDCA`, and `DRAM DFE` at `6400 MT/s`

### PHY `RdDCA` (`SequenceCtrl[7]`) and PHY `WrDCA` (`SequenceCtrl[8]`)

- **Precondition**: PHY `RdDCA` is skipped when `(MR20_A0 & 0x03) == 0` (RDQS disabled); it executes on K3 (`MR20_A0 = 0x02`). PHY `WrDCA` always executes when `SequenceCtrl[8]` is set.
- **CSR pairs, fields, and granularity**:
  - Swept **per rank**, written across all active dbytes for each candidate, then **scored and committed independently per dbyte**:
    - **PHY `RdDCA`**: `CSR[0x01<d>0<0x62 + rank> | pstate]` and `CSR[0x01<d>0<0x64 + rank> | pstate]` (`d = 0..3`, `rank = 0..1`).
    - **PHY `WrDCA`**: `CSR[0x01<d>0<0x5e + rank> | pstate]` and `CSR[0x01<d>0<0x60 + rank> | pstate]` (`d = 0..3`, `rank = 0..1`).
  - **Bit-field encoding**: preserve the upper byte `[15:8]` unchanged from the pre-stage readback (e.g., `0x03` on K3, resting `0x0366`); encode complementary 4-bit nibbles `c` and `12 - c` in the lower byte `[7:0]`:
    - First CSR (`0x62 + r` / `0x5e + r`): `(orig & 0xff00) | ((12 - c) << 4) | c`
    - Second CSR (`0x64 + r` / `0x60 + r`): `(orig & 0xff00) | (c << 4) | (12 - c)`
- **Candidate codes and order**: sweeps **all 13 codes `c = 0, 1, 2, ..., 12` (`0x00..0x0c`, ascending, step 1)** — not 3 codes (center `c = 6` gives `0x66`).
- **ACSM pattern, comparator masks, and settling**:
  - Writes `CSR[0x01f007 | pstate] = 1` on entry.
  - After writing each candidate `c` across all active dbytes, issues a **`CSR[0x020079]` (`1 → 0`)** pulse (no separate multi-microsecond settle delay), then runs the standard 1D eye sweep:
    - **PHY `RdDCA`**: 1D `RdDQS` (`Pattern 4` `RDC` `slots 200–217`, or `Pattern 0` `WFF/RFF` `slots 200–221` when selected; `CSR[0x01<d>fb5] = 0x2801` rising / `0x1401` falling; `0x01f0b9/ba = 1/1`).
    - **PHY `WrDCA`**: 1D `WrDq` (`Pattern 0` `WFF/RFF` `slots 200–221`, `CSR[0x07f060] = 0x008c`, `CSR[0x07f065] = 0x0000`, `0x01f0b9 = 0x00ff`, `0x01f0ba = 1`, inner delay sweep on `0x01<d><l>26..29`).
- **Scoring and commit rule**:
  - For each candidate `c ∈ 0..12` and dbyte `d`, measures the per-lane 1D passing eye width (`right - left`) across all active lanes (`8` main lanes, or `9` with DBI) on both edges, recording `min_width[c][d]` (worst lane across both edges) and `sum_width[c][d]` (sum of lane widths).
  - Selects the per-dbyte winner `c_best ∈ 0..12` that **maximizes `min_width[c][d]`**, breaking ties by **maximizing `sum_width[c][d]`** (strictly greater; smallest `c` wins exact ties), and writes the complementary nibble pair for `c_best` to `0x62+r`/`0x64+r` (`RdDCA`) or `0x5e+r`/`0x60+r` (`WrDCA`).
- **State saved and restored**: saves on entry and restores on exit the upper byte `[15:8]` of the swept DCA CSRs, per-lane `RxClk` delays (`0x01<d><l>10..13`) and `RxVrefDAC` (`0x01<d><l>4e/4f`) for `RdDCA` or `TxDq` delays (`0x01<d><l>26..29`) for `WrDCA`, `CSR[0x01f009 | pstate]`, and `CSR[0x01<d><l>80]`.

### `DRAM DFE` (`SequenceCtrl[10]`)

- **`MR24` fields and candidate values**: sweeps **4 candidate DFE gain codes `g ∈ {0, 1, 2, 3}`** (ascending). Before each sweep, writes **`MR24 = (g << 4) | g`** (`0x00, 0x11, 0x22, 0x33` — lower-byte `MR24[3:0]` and upper-byte `MR24[7:4]` simultaneously) to every present rank via a single high-speed MRW (`tMRW = 64` DFI clocks).
- **Measurement burst and aggregation**:
  - For each `g ∈ 0..3`, runs a **1D `WrDq` eye sweep** (`Pattern 0` `WFF/RFF` `slots 200–221`, `8` main lanes or `9` with DBI) across all present ranks and both channels.
  - Aggregates independently per **`(rank, channel, byte)`** (lower byte `dbyte 0`/`2` and upper byte `dbyte 1`/`3`), scoring each byte by its worst-lane passing eye width across its lanes.
  - Independently selects **`g_lo ∈ 0..3`** (lower byte) and **`g_hi ∈ 0..3`** (upper byte) that **maximize** that byte's score (strictly greater; smallest `g` wins ties).
- **Commit**: packs **`MR24 = (g_hi << 4) | g_lo`** per `(channel, rank)`, immediately emits per-channel, per-rank `MR24` MRWs, writes **`TrainedDRAMDFE_A0/A1/B0/B1`** in the message block, and updates the runtime `MR24` shadow values.

### Failure conditions and `DisableTrainingLoop` retraining

- **Failure conditions**:
  - **PHY `RdDCA` / `WrDCA`**: fails if an underlying 1D eye sweep / ACSM launch fails or no valid candidate `c ∈ 0..12` is selected.
  - **`DRAM DFE`**: fails if the maximum byte score across all four candidates `g ∈ 0..3` is **`0`** for any present `(rank, channel, byte)`.
- **Earlier sweeps re-run when `DisableTrainingLoop` is clear**:
  - **After PHY `RdDCA` (`SequenceCtrl[7]`)**: when `DisableTrainingLoop[1] == 0` and `SequenceCtrl[3]` (`RdDQS`) is enabled, sets `CSR[0x01f009 | pstate] = 4` (if `WrDq` is enabled) and **re-runs 1D `RdDQS`**.
  - **After PHY `WrDCA` (`SequenceCtrl[8]`)**: when `DisableTrainingLoop[2] == 0`, **re-runs `WrDq`** (or the `WrLvl + 0x20` fallback if `SequenceCtrl[4] == 0` and `SequenceCtrl != 1`).
  - **After `DRAM DFE` (`SequenceCtrl[10]`)**: **no** earlier sweep is re-run directly; `DRAM DFE` runs immediately before `WrDq`, so `WrDq` and the subsequent 2D `RdDQS` pass naturally execute with the newly committed `MR24`.

<a id="diagnostic"></a>

## Ten-slot diagnostic only — isolate the slot after the stop

For the short rank-zero payload with CAS at 204 and RDC at 205,
**write and verify four extra zero halfwords at slot 210**. Extend
the load from 40 to 44 halfwords starting at CSR 0x041320. The extra
words occupy 0x041348–0x04134b (ARC 0x90082690–0x90082696).
Keep start 200, stop **209** and repeat 000f. Do not calculate the
stop from the padded load length. In the 18-slot reference sequence,
slot 209 is CAS and **210 must retain RDC**.

With slots 200–209 unchanged, the following intervals were measured
around launch and completion on both controllers. The residue tested
was the diagnostic Part B pattern, repeated in even/odd pairs at
210–217. For rank zero those pairs were `0000 1000 0000 0400` and
`0000 1000 0000 0000`. Rank one adds 0010 to the fourth word of each.

| Test | PMU0 ticks | PMU1 ticks |
|---|---:|---:|
| Original 18-slot control, stop 217 | 671 | 671 |
| Short burst with reference slots 210–217 retained | 909 | 909 |
| Short burst with 210–217 zero | 450 | 450 |
| Full residue, either rank, first comparison | 5414 | 5414 |
| Full rank-zero residue, isolation run | 7505 | 6910 |
| Only bit 10 of the fourth word at 210, 212, 214 and 216 | 7505 | 6910 |
| Only slot 210 contains rank-zero residue | 467 | 467 |
| Only slot 210 cleared, rank-zero residue retained at 211–217 | 450 | 450 |

The first comparison showed a 12.03× increase over zeros. The penalty
varied between runs. No single retained rank-zero slot reproduced the
full delay. Clearing only 210 was sufficient in the tested rank-zero
case. Rank one was tested with the full residue only.

Treat these as elapsed timer ticks including software overhead. They
cannot be converted directly to completion-loop counts. The tests used
controlled SRAM writes without direct SRAM readback. They establish
sensitivity to data beyond the programmed stop, without identifying
the internal fetch mechanism. To validate the correction independently,
compare the same short payload with and without the clear, verify the
written words, and record elapsed ticks, polls and passing taps separately.
A shorter interval alone does not establish a passing eye.

## AN21 — Pre-Launch State and Working-RDC Transitions for First Pattern 4 Comparison

Immediately before the first `1D RdDQS` Pattern 4 (`slots 200–217`) launch at
`6400 MT/s` (`P0`, `MR1 = 0xb0`, `MR20 = 0x02` differential `RDQS`), the
expected PHY register state is:

### Read-mode and strobe-select CSRs (`0x020015`, `0x01<d>00b`, `0x01<d>005`)

- `0x020015` (P0) = **`0x0000`**: computed during the cold FSP-OP switch as
  `(MR20 & 0x0c) | ((MR1 >> 3) & 1)`, and untouched by `WrLvl`, `RxEn`, or
  `1D RdDQS` (see AN22).
- `0x01<d>00b` (`d = 0..3`, P0) = **`0x0000`**: computed as
  `((MR20 & 0x03) == 0) ? 2 : 0`. Temporarily set to `2` during `WrLvl`
  WCK2CK feedback and cleared back to `0` at `WrLvl` exit; untouched by `RxEn`
  and `1D RdDQS`.
- `0x01<d>005` (`d = 0..3`, P0) = **`0x0000`**: computed as
  `((MR20 & 0x03) == 0) ? 1 : 0`. Saved and restored across `WrLvl` (`0` for
  differential `RDQS`); untouched by `RxEn` and `1D RdDQS`.

Non-zero `0x01<d>00b` (`2`) or `0x01<d>005` (`1`) applies only when
`MR20[1:0] == 0` (WCK-as-read-strobe mode) or during `WrLvl` feedback.

### Data routing and comparator CSRs

- **Master / ACSM (`0x0200xx`)**: `0x020022 = 0x00c8` (`200`),
  `0x020023 = 0x00d9` (`217`), `0x02002a = 0x0001`, `0x020041 = 0x0000`,
  `0x020042 = 0x0000`, `0x020044 = 0x0000`, `0x02006e = 0x0001`,
  `0x020072 = 0x0003`, `0x020073 = 0x0003`, `0x02007a = 0x0000`,
  `0x02007e = 0x0000`, `0x020079 = 0x0040`, `0x0200c0 = 0x0000`,
  `0x0200c1 = 0x0000`.
- **Per-dbyte (`0x01<d>0xx`, `d = 0..3`, P0)**: `0x01<d>001 = 0x0000`,
  `0x01<d>00a = 0x0001`, `0x01<d>056 = 0x0001`, `0x01<d>0a7 = 0x0000`,
  `0x01<d>080..087` = board DQ swizzle table, `0x01<d>0b0 = 0x0034` (at 4:1
  clock ratio; `0x0030` at 2:1), `0x01<d>0b1 = 0x0001`, `0x01<d>0b3 = 0x0001`,
  `0x01<d>0b4 = 0x0001`, `0x01<d><l>b5 = 0x2801` (rising Pass 1; `0x1401`
  falling Pass 2), `0x01<d>0b9 = 0x0001`, `0x01<d>0ba = 0x0001`,
  `0x01<d>0be = 0x0001` (`l = 0`) / `0x0000` (`l = 1..8`), and trained `RxEn`
  gates in `0x01<d>020` (R0) / `0x01<d>021` (R1). `0x03f084 = 0x0001`.
  `0x01<d>009` is not modified by `1D RdDQS`.

### Pattern generator CSRs

- `0x070011 = 0x0010` (RDC static compare mode; `0x0016` is Pattern 0 only).
- `0x070060 = 0x0085` (4:1 ratio | static pattern | enable, written last after
  the compare masks and lane words).
- `0x070061 = 0xffff`, `0x070062 = 0x007f`, `0x070063 = 0xffff`,
  `0x070064 = 0x007f` (upper halves implement 7 bits `[6:0]`).
- `0x070065 = 0x01ff` (all 9 lanes enabled).
- `0x0700d6 = 0x0000`, `0x0700d7 = 0x0000`.
- `0x070<l>24..2b`: `0xa536` across all 8 words for even lanes (`l = 0, 2, 4, 6`)
  and DMI (`l = 8`), and `0x5ac9` across all 8 words for odd lanes
  (`l = 1, 3, 5, 7`), matching DRAM `MR33 = 0x36`, `MR34 = 0xa5`,
  `MR31 = MR32 = 0xaa`.

### Distinguishing a working RDC data path from valid beat counts with no pattern response

Because `0xa536` and `0x5ac9` each contain exactly 8 ones and 8 zeros per
16-UI burst, a valid `RDQS` strobe (`b8` beat count valid) paired with a
constant (stuck-low/stuck-high) or uncorrelated DQ stream produces
approximately half-beat mismatches (`510..512` out of `1024` compared beats)
across every delay tap and every Vref row.

A working RDC data path is distinguished by three transitions:

1. **Delay-tap eye opening**: sweeping `0x01<d><l>10` across one UI drops `b7`
   from `~512` outside the eye to **`0`** over a contiguous passing window
   before rising back to `~512` on the far edge.
2. **Vref sensitivity**: stepping `RxVref` (`0x01<d><l>4e/4f`) shifts the
   passing-window edges across rows (`b7` changes at the boundaries); zero
   Vref sensitivity across rows indicates no data eye is being sampled.
3. **Constant-pattern polarity flip**: programming DRAM
   `MR33 = MR34 = 0x00` vs `0xff` (with `MR31 = MR32 = 0x00`) while holding the
   pattern generator at `0x0000` (and then `0xffff`) flips `b7` cleanly between
   **`0`** (matching polarity) and **`1024`** (inverted polarity) on a working
   DRAM-to-PHY data path. If `b7` tracks only the pattern-generator polarity
   and ignores `MR33/MR34`, the PHY receiver is sampling a constant level
   rather than DRAM RDC data. If `0x00`/`0xff` flips `0` ↔ `1024` while
   `0xa536`/`0x5ac9` stays near `512`, the DRAM is driving RDC data but the
   byte order (`MR33` low / `MR34` high), lane inversion (`MR31/MR32`), or DQ
   swizzle (`0x01<d>080..087`) does not match the pattern generator.

## AN22 — `MR1` versus `MR10` in the Cold FSP Switch (`CSR[0x020015]`)

- **Operands**: `CSR[0x020015 | pstate]` is computed once during the cold FSP-OP
  switch as `(MR20 & 0x0c) | ((MR1 >> 3) & 1)`:
  - Bit `[0]` comes from **`MR1[3]`** (message-block byte offset **`0x5a`**,
    `MR1_A0`), **not** `MR10` (byte offset `0x66`).
  - Bits `[3:2]` come from **`MR20[3:2]`** (message-block byte offset
    **`0x8e`**, `MR20_A0`).
- **Actual K3 `6400 MT/s` values and readbacks**: on K3 `6400 MT/s`, the
  message-block inputs are `MR1 = 0xb0` (`0x5a`, bit 3 = `0`), `MR10 = 0x58`
  (`0x66`, unused here), and `MR20 = 0x02` (`0x8e`, bits `[3:2] = 0`). Because
  nothing modifies `0x020015` after the cold FSP switch, the calculated value,
  the post-switch readback, the pre-first-RDC readback, and the post-training
  readback are all **`0x0000`**.
- **Erratum**: the earlier `0x0001` example in AN17/AN21 was a documentation
  error from substituting `MR10 = 0x58` for `MR1 = 0xb0`. A value of `0x0001`
  applies only to a memory profile with `MR1[3] = 1` (and `MR20[3:2] = 0`).

## AN23 — Independent `MRR` and PHY Rx-FIFO Capture to Separate Rejected `MRW` from Missing `DQ`

To verify independently of the pattern generator and `b7`/`b8` comparator
whether `MR33`/`MR34` reached the active FSP or whether DRAM `DQ` is missing at
the receiver, issue a minimal `CAS(WS_RD)` + `MRR` one-shot and read the
captured byte directly from the PHY Rx-FIFO.

### Minimal `MRR` ACSM sequence

1. Clear `CSR[0x01f00a] = 0x0000`, pulse `0x02f0a0` (`1` → 32 DFI clocks →
   `0`), and reset `0x020022 | pstate = 0`, `0x020023 | pstate = 0`.
2. Load a 4-slot one-shot at slots `0–3` (single rank `cs = 1` for R0 or
   `cs = 2` for R1, active channel enabled in `0x020072/73/7a/7e`, high-speed
   clock `0x020042 = 0`, `0x020044 = 0`):
   - **Slot 0 (`CAS(WS_RD)`)**: `S0 = ((cs & 3) << 14) | 0x002c`,
     `S1 = 0x0d00`, `S2 = 0x0000`, `S3 = (cs & 2) ? 0x0010 : 0x0000`.
   - **Slot 1 (`MRR(ma)`)**:
     `S0 = ((cs & 3) << 14) | 0x0018 | ((ma & 0x7f) << 7)`, **`S1 = 0x0003`**
     (read-capture trigger; see AN24), `S2 = 0x0000`,
     `S3 = (cs & 2) ? 0x0010 : 0x0000`.
     - Example `S0` (R0 / R1): `MR5` (`0x05`) = `0x4298` / `0x8298`,
       `MR6` (`0x06`) = `0x4318` / `0x8318`,
       `MR8` (`0x08`) = `0x4418` / `0x8418`,
       `MR33` (`0x21`) = `0x5098` / `0x9098`,
       `MR34` (`0x22`) = `0x5118` / `0x9118`.
   - **Slots 2–3 (trailing wait)**: 32-cycle timed NOP (`S3 = 0x7b00`,
     `S7 = 0x0400`) so the `MRR` burst completes into the Rx-FIFO before
     sequencer done.
3. Launch the one-shot (`0–3`) and restore `CSR[0x01f00a] = 0x0001`.

### PHY Rx-FIFO debug readback (per dbyte `d = 0..3`)

1. Freeze Rx-FIFO readback: `CSR[0x01<d>072] = 0x0300`.
2. For differential `RDQS` (`MR20[1:0] == 2`), use pointer CSR
   `0x01<d><l>70` and data CSR `0x01<d><l>73` for the primary bank (or
   `0x01<d><l>71` / `0x01<d><l>74` for the secondary bank).
3. For each lane `l = 0..7`, compute the base FIFO pointer:
   `base_ptr[l] = (CSR[0x01<d><l>70] >> 10) - 8` (at 4:1 clock ratio; subtract
   `12` at 2:1).
4. For each lane `l = 0..7`, sample bit `l` at `beat_offset = 4` (or sweep
   `beat_offset = 0..7` to inspect all captured beats):
   - Write `CSR[0x01<d>072] = ((base_ptr[l] + beat_offset) & 0x3f) | 0x00c0`.
   - Wait ~0.3 µs (8 RTC ticks).
   - Read `bit = CSR[0x01<d><l>73] & 1` and assemble `raw |= (bit << l)`.
5. Release debug mode: `CSR[0x01<d>072] = 0x0000`, and unswizzle `raw` through
   `0x01<d>080..087`.

### Expected readback and isolation

Read a read-only JEDEC ID register (`MR5` Manufacturer ID and `MR8`
Density/Type) first, then read `MR33` and `MR34` after writing `0x00` and
again after writing `0xff`:

- **`MR5`/`MR8` valid JEDEC ID and `MR33`/`MR34` track `0x00` ↔ `0xff`**:
  both `MRW` acceptance and DRAM-to-PHY `DQ` reception work; the `b7` failure
  is inside the comparator/PG/delay-tap path.
- **`MR5`/`MR8` valid JEDEC ID, but `MR33`/`MR34` stay unchanged**:
  DRAM-to-PHY `DQ` reception works, and the `MR33`/`MR34` `MRW` was rejected
  (or targeted the wrong FSP/rank).
- **`MR5`/`MR8` themselves return `0x00`, `0xff`, or a stuck pattern**:
  DRAM `DQ` is not reaching the PHY Rx-FIFO, independent of `MR33`/`MR34`
  `MRW` acceptance.

## AN24 — Rx-FIFO Capture Enable, `MRR` `S1 = 0x0003` Trigger, and Pointer Semantics

### Meaning of `0xfc00` (`ptr = 63`) and required `MRR` capture settings

- Raw `0x01<d><l>70/71 = 0xfc00` (`bits [15:10] = 63`, i.e., `-1 mod 64`) is
  the **reset / idle write-pointer state** indicating that zero beats have been
  captured into the Rx-FIFO — **not** an inaccessible debug bank.
- Three prerequisites are required for `MRR` data to enter the Rx-FIFO:
  1. **`MRR` Slot 1 must set `S1 = 0x0003`** (read-capture / RxEn trigger,
     matching `S1[1:0] = 3` in `RDC` Slot 10 `0x0803`; `S1 = 0x0000` issues
     `MRR` on CA without opening the PHY Rx-FIFO capture window).
  2. **Master capture / routing enables before launch**:
     - `CSR[0x02002a | pstate] = 1`
     - `CSR[0x020041 | pstate] = 1` (required for `MRR` capture; `1D RdDQS`
       leaves `0x020041 = 0`)
     - `CSR[0x020007 | pstate] |= 0x0100` (bit 8 enables the MRR / Rx-FIFO
       capture path; clear bit 8 with `&= 0xfeff` and wait 20 DFI clocks when
       finished)
  3. **High-speed clock and channel gating**: `0x020042 = 0`, `0x020044 = 0`,
     active channel enabled in `0x020072/73/7a/7e`, `0x01f00a = 0` across the
     `MRR` launch and `1` afterward.

### Expected `70/71` and `73/74` progression and freeze behavior

- **Before first capture**: `0x01<d><l>70/71 = 0xfc00` (`ptr = 63`),
  `0x01<d><l>73/74 = 0x0000`.
- **After `MRR` done**: `70/71[15:10]` advances by the number of captured beats
  (e.g., `+8` mod 64 for one BL16 differential-RDQS burst: `63 → 7`, raw
  `0x1c00`, and `+8` on each subsequent capture).
- **After freeze (`0x01<d>072 = 0x0300`)**: `0x01<d>072 = 0x0300` does **not**
  modify `70/71[15:10]`; it only freezes/enables debug readback. After writing
  `0x01<d>072 = ((base_ptr[l] + beat_offset) & 0x3f) | 0x00c0`, bit 0 of
  `0x01<d><l>73/74` holds the captured DQ bit for lane `l`.

### Settle delay after writing `0x01<d>072`

- The intended settle is **8 DFI clocks**, which collapses to a **single
  pacing read of `CSR[0x020024]`** (since `(8 + 1) >> shift < 16`). A longer
  wait such as 300 ns (120 ticks at 400 MHz) is also safe.

### Positive control independent of `MRR`

- Run a single `RDC` one-shot (`slots 200–217`, which already carries
  `S1 = 0x0803`) with `0x02002a | pstate = 1`, `0x020041 | pstate = 1`, and
  `0x020007 | pstate |= 0x0100`, sampling `0x01<d><l>70/71` before and after
  done. Advancing `70/71[15:10]` away from `63` (`0xfc00`) verifies Rx-FIFO
  write-pointer and debug-bank access independently of `MRR`.

## AN25 — `MRR` Pointer `63 → 12`, Valid Beat Window, and WCK Sync Requirement

### `73/74` bit format and valid beat range after `63 → 12`

- `0x01<d><l>73` and `0x01<d><l>74` are **single-bit registers (bit 0 only)**
  per lane `l = 0..7` (not packed multi-beat samples). One byte is assembled by
  reading bit 0 across lanes `0..7` at a given `0x01<d>072` address and
  unswizzling through `0x01<d>080..087`.
- Pulsing `0x02f0a0` (`1` → 32 DFI clocks → `0`) resets `70/71[15:10]` to `63`
  (`0xfc00`, `-1 mod 64`). When a capture ends at `ptr = 12`, absolute
  positions `0..12` were written into the 64-entry circular FIFO.
- The valid 8-beat `MRR` payload window at 4:1 ratio is
  **`[(ptr - 8) & 63 .. (ptr - 1) & 63]`** (`[4 .. 11]` for `ptr = 12`), with
  the nominal sample at **`beat_offset = 4`** (`abs_pos = (ptr - 4) & 63 = 8`).
- Positions `0–1` after `63 → 12` fall in the **leading/preamble** beats before
  the `[4 .. 11]` payload window and are not a valid `MR5` response.
- For differential `RDQS` (`MR20[1:0] == 2`), `0x70/0x73` is the Rank 0 bank
  and `0x71/0x74` is the Rank 1 bank; both use `0x01<d>072 = 0x0300` (freeze)
  and `0x00c0 | pos` (read address).

### Read latency, capture reset order, and WCK sync for `MRR`

- **Read latency**: `MRR` reuses the active `P0` read latency already in
  `0x02003d/3e/3f` (`0x1004 / 0x1004 / 0x0414` at `6400 MT/s`) and the trained
  `RxEn` gates in `0x01<d>020/21`; no separate read-latency programming is
  required.
- **Capture reset and launch order**:
  1. Set `0x02002a | pstate = 1`, `0x020041 | pstate = 1`,
     `0x020007 | pstate |= 0x0100`.
  2. Set `0x01f00a = 0`, pulse `0x02f0a0` (`1` → 32 DFI clocks → `0`) to reset
     `70/71` to `0xfc00`, and clear `0x020022/23`.
  3. Launch the `MRR` one-shot, then restore `0x01f00a = 1`.
  4. Freeze `0x01<d>072 = 0x0300`, read `ptr = 0x01<d><l>70 >> 10` (or `71`),
     sample `0x01<d><l>73 & 1` (or `74`) at `0x01<d>072 = ((ptr - 4) & 0x3f) | 0x00c0`,
     and release `0x01<d>072 = 0x0000`.
  5. Clear `0x020007 | pstate &= 0xfeff`, wait 20 DFI clocks, and restore
     `0x020041`/`0x02002a`.
- **WCK sync requirement**: after `RxEn` restores `MR18`, WCK is not always-on
  (`MR18[4] = 0`). A bare 4-slot `CAS(WS_RD) + MRR` without the leading WCK
  sync preamble (and with `S2 = 0` on `CAS(WS_RD)` instead of `0x00d0`) leaves
  WCK unsynced, causing the PHY to capture idle `0xff` across all `MA`s while
  an 18-slot `RDC` burst (which includes the leading WCK sync slots `0–8`)
  produces live data changes. To ensure WCK is locked for `MRR`, place
  `MRR(ma)` (`S1 = 0x0003`) at **Slot 10 of the 18-slot `RDC` template**
  (keeping slots `0–9` WCK sync + `CAS(WS_RD)` intact), or enable WCK
  always-on (`MR18[4] = 1`) before the 4-slot `MRR`.
- **Expected readback**: on a working `MRR`, `MR5` (Manufacturer ID, e.g.,
  `0x01` / `0x06` / `0xff`) and `MR8` (Density/Type, non-`0xff` and distinct
  from `MR5`) return consistent, distinct JEDEC bytes across all four dbytes at
  `pos = (ptr - 4) & 63`.

## AN26 — 18-Slot `MRR` Window, Lower-Byte x16 `MRR`, Write-Only `MR33`/`MR34`, and `0x01f00a` During `RDC`

### Slots `9–11`, bank selection, and `ptr = 28` window

- **Slots `9–11`** (`cs = 1` for R0, `cs = 2` for R1, `rf = (cs & 2) ? 0x0010 : 0x0000`):
  - **Slot 9 (`CAS(WS_RD)`)**: `S0 = ((cs & 3) << 14) | 0x002c`, `S1 = 0x0d00`,
    `S2 = 0x0000` (for `RDC`; `0x00d0` for `MRR` — `S1 = 0x0d00` carries the
    low 12 bits and `S2 = 0x0000` is exact for `RDC`), `S3 = rf`.
  - **Slot 10 (`MRR(ma)` vs `RDC`)**:
    - `MRR(ma)`: `S0 = ((cs & 3) << 14) | 0x0018 | ((ma & 0x7f) << 7)`,
      `S1 = 0x0003`, `S2 = 0x0000`, `S3 = 0x7f00 | rf`.
    - `RDC`: `S0 = ((cs & 3) << 14) | 0x0050`, `S1 = 0x0803`, `S2 = 0x0000`,
      `S3 = 0x7f00 | rf`.
  - **Slot 11**: `{ 0x0000, 0x0000, 0x0000, 0x0000 }`.
- **Bank and positions at `ptr = 28`**:
  - In `MR20[1:0] == 2` differential `RDQS` mode, the **primary bank
    (`0x70/0x73`)** carries the valid capture for **both Rank 0 and Rank 1**
    (secondary `0x74` remains invariant).
  - With the 18-slot `S3 = 0x7f00` burst (`ptr: 63 → 28`), the **current**
    command writes positions `30–36` (nominal `pos = 32`), `46–47`, and `0–4`,
    while `14–20` retains stale data from the previous burst.
  - **No separate FIFO drain is required** between commands: `0x02f0a0` resets
    only the write pointer (`70/71 → 0xfc00`), not the FIFO storage cells;
    reading `pos = 32` always selects the current burst.

### Lower-byte-only `MRR` (`D0`/`D2` vs `D1`/`D3`)

- **Yes**: per JEDEC LPDDR5 (JESD209-5) in x16 mode, `MRR` drives `OP[7:0]`
  **only on the lower byte of each channel (`D0` = ChA `DQ[7:0]`, `D2` = ChB
  `DQ[7:0]`)**, while the upper byte (`D1`, `D3`) is driven to `0x00`.
- `MR5 = 0xff` (Micron Manufacturer ID) and `MR8 = 0x19` (16Gb x16 S16) on
  `D0`/`D2` of both ranks (with `0x00` on `D1`/`D3`) are valid `MRR`
  readbacks for this part.

### `MR33`/`MR34` are write-only; verifying `MRW` acceptance via `MRR`

- **AN1 applies**: `MR31`, `MR32`, `MR33`, `MR34`, and `MR40` are
  **write-only** per JEDEC LPDDR5; reading `MR33`/`MR34` via `MRR` always
  returns `0x00` (revising AN23's suggestion to `MRR` `MR33`/`MR34` directly).
- To verify high-speed `MRW` acceptance via `MRR`, read a **read/write**
  register on the same path — e.g., `MR16` (`ma = 0x10`, `S0 = 0x4818`/`0x8818`)
  and `MR20` (`ma = 0x14`, `S0 = 0x4a18`/`0x8a18`), or toggle a RW register
  such as `MR12`/`MR14` via `MRW` and read it back via `MRR` at `pos = 32` on
  `D0`/`D2`.

### `0x01f00a` during `RDC`, `CAS S2 = 0000`, and post-reset data-enable

- **`0x01f00a` must remain `1` during `RDC`**: clearing `0x01f00a = 0` is used
  only for `MRR`, `WrLvl`, and `RxEn`, not for `1D RdDQS` (`RDC`).
- **`CAS S2 = 0x0000`** is exact for `RDC` (with or without FIFO capture
  enabled).
- **No separate data-enable step is required** after the `0x02f0a0` pointer
  reset, and no FIFO reset is required between identical `RDC` bursts. With
  `0x01f00a = 1`, `RDC` writes into the same primary bank (`0x70/0x73`) window
  (`30–36` / `0–4`), and unlike `MRR`, drives all four dbytes (`D0–D3`).

## AN27 — `MR16`/`MR20` Readability, Reversible `MR14` `MRW` Check, `0x020041`, and `RDC → MRR` Priming

### Expected `MR16`, `MR20`, and FSP state after `RxEn`

- **`MR16` (R/W)**: **`0x45`** (`VRCG = 1` | `FSP-OP = 1` | `FSP-WR = 1`) on
  `D0`/`D2` of both ranks, confirming that both active operation (`FSP-OP`) and
  write target (`FSP-WR`) are FSP1.
- **`MR20` (`MA = 0x14`)**: programmed to `0x02` (differential `RDQS`) in FSP1,
  but **`MR20` is Write-Only (`WO`) in JEDEC LPDDR5 (JESD209-5)** — no `MR20`
  bits are guaranteed readable via `MRR` on this part (revising AN26's
  suggestion to read `MR20` via `MRR`).

### Reversible `MR14` sequence to verify `6400 MT/s` `MRW`s to active FSP

Use **`MR14` (`MA = 0x0e`, `VrefDQ`, R/W, FSP-banked)** so CA timing is
untouched (baseline at `6400 MT/s` is `0x28`; `MR12` baseline `0x27` can be
used identically as a secondary check):

1. Read baseline `v0` via `MRR(MR14)` (`S0 = 0x4718` R0 / `0x8718` R1,
   `S1 = 0x0003`) at primary `pos = 32` on `D0`/`D2` (expected `0x28`).
2. Issue high-speed `MRW(MR14, v0 ^ 0x01)` (`0x020042 = 0`, `0x020044 = 0`,
   single rank, `7b00 / 0400` 15-cycle `tMRW` NOP) and wait **`1 µs`** (covers
   `tMRW` and `tVREFDQ`).
3. Read `MRR(MR14)` at primary `pos = 32` on `D0`/`D2`: expect **`v0 ^ 0x01`**
   (`0x29`).
4. Restore with high-speed `MRW(MR14, v0)` + **`1 µs`** wait, then read
   `MRR(MR14)`: expect **`v0`** (`0x28`).

### `0x020041` for `RDC` FIFO capture vs normal `RdDQS`

- Keep **`0x020041 | pstate = 1`** (along with `0x02002a | pstate = 1` and
  `0x020007 | pstate |= 0x0100`) for Rx-FIFO (`0x70..74`) capture, whether via
  `MRR` or `RDC`.
- Restore **`0x020041 | pstate = 0`** and **`0x020007 | pstate &= 0xfeff`**
  (followed by 20 DFI clocks) for normal `1D RdDQS` (`b7`/`b8` comparator).

### `RDC → MRR` transition requires a priming command

- Switching from `RDC` (`S1 = 0x0803`, `0x01f00a = 1`) to `MRR` (`S1 = 0x0003`,
  `0x01f00a = 0`) requires **one priming (dummy) `MRR` command**, not merely a
  passive delay: the first `MRR` flushes and re-arms the Rx-FIFO pipeline for
  `MRR` capture, so discard the first post-`RDC` `MRR` readback and sample
  `pos = 32` from the second `MRR` onward.

## AN28 — Split `MRW` Launches, FIFO↔Comparator Alternation, `b7`/`b8` Lane Swizzle, and `MR31`/`MR32` Byte Mapping

### Split four-slot `MRW`s and `MRW → CAS(WS_RD)` spacing

- `MR20`, `MR33`, `MR34`, `MR31`, and `MR32` may be issued as separate
  four-slot launches (`MRW-1` + `MRW-2` + `7b00 / 0400` 15-cycle `tMRW` NOP,
  followed by `1 µs`) with identical effect to a combined 20-slot launch.
- Only `tMRW` (already satisfied by the trailing `7b00 / 0400` NOP) is required
  between the last `MRW` and `CAS(WS_RD)`; no additional synchronization
  command is required.

### Expected primary FIFO readback for a working single-rank `ff` `RDC` capture

- With `MR20 = 0x02`, `MR33 = 0xff`, `MR34 = 0xff`, `MR31 = 0x00`,
  `MR32 = 0x00`, `0x020041 | pstate = 1`, `0x020007 | pstate |= 0x0100`,
  `0x01f00a = 1`, and a `0x02f0a0` pointer reset (`63 → 28`), a working `ff`
  `RDC` capture produces **`0xff` across all four dbytes (`D0–D3`)** in the
  active primary FIFO (`0x70/0x73`) capture window (`30–36` / `0–4`), whereas
  `MR33 = MR34 = 0x00` produces **`0x00`** across all four dbytes.

### Alternating FIFO and `b7`/`b8` comparator observations

- **FIFO → Comparator**: clear `0x020007 | pstate &= 0xfeff`, wait 20 DFI
  clocks, set `0x020041 | pstate = 0`, ensure `0x01f00a = 1`, ensure
  `0x01<d><l>b5` is armed (`0x2801` rising / `0x1401` falling) and the pattern
  generator is enabled (`0x07f060 = 0x0085`, `0x07f065 = 0x01ff`), and clear
  sticky counters (`0x01f0bb = 0x03ff → 0x0000`). No `0x02f0a0` pulse or extra
  `MRW` is required.
- **Comparator → FIFO**: set `0x02002a | pstate = 1`, `0x020041 | pstate = 1`,
  `0x020007 | pstate |= 0x0100`, and pulse `0x02f0a0` if resetting the write
  pointer to `63`.

### `b7`/`b8` lane indexing and `MR31`/`MR32` byte assignment

- **`b7`/`b8` lane indices (`0x01<d><l>b7`, `l = 0..7`) are PHY lane indices
  *before* `0x01<d>080..087` unswizzling** (the swizzle table maps PHY lane `l`
  to logical DRAM DQ bit when recording results; on boards with identity
  `0..7` swizzle, PHY lane `l` equals logical DQ bit `l`).
- **JEDEC LPDDR5 `MR31`/`MR32` byte assignment**:
  - **`MR31` (`MA = 0x1f`)**: lower byte **`DQ[7:0]`** (`D0` on ChA, `D2` on
    ChB) — bit `i` (`0..7`) inverts `DQ[i]`.
  - **`MR32` (`MA = 0x20`)**: upper byte **`DQ[15:8]`** (`D1` on ChA, `D3` on
    ChB) — bit `i` (`0..7`) inverts `DQ[8 + i]`.
  - (`MR40` `MA = 0x28` controls DMI inversion: `OP[0]` lower DMI, `OP[1]`
    upper DMI.)
