<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[← Previous: Appendix: ACSM Encoding](appendix-acsm-encoding.md) | [Index](README.md#reading-order-and-contents) | [Next: Appendix: DDRC Reference Timings →](appendix-ddrc-timings.md)

# Appendix: PHY and PMU CSR quick reference

## Addressing formulas

Every PHY and PMU CSR is a **16-bit** register addressed by its **CSR index `i`**:

```text
Host MMIO address = DPHY_BASE + 4 * i          (DDR0: 0xcb800000, DDR1: 0xcc800000; lower 16 bits valid)
ARC PMU address   = 0x90000000 | (2 * i)       (16-bit ldh / sth)
```

For group `0x01` (DQ / dbyte / lane) registers:

```text
i = 0x010000 | pstate_bank | (dbyte << 12) | (lane << 8) | offset
```

- `pstate_bank = (Pstate & 0x80) ? 0 : ((Pstate & 1) << 20)` (`0x000000` on even P-states → `0x01xxxx`; `0x100000` on odd P-states → `0x11xxxx` shadow bank).
- `dbyte`: `0..3` (`0..1` = Channel A, `2..3` = Channel B), or `0xf` for **write-only all-dbyte broadcast** (`0x01f0xx` / `0x01f<l>xx`).
- `lane`: `0..7` = DQ bits (`8 * dbyte + lane` on even beat `0x4e`, `32 + 8 * dbyte + lane` on odd beat `0x4f`), `8` = DBI/DMI, or `0xf` for **write-only all-lane broadcast** (`0x01<d>f<off>`).

---

## Group `0x00` — Global PHY

| CSR index | ARC address | 6400 MT/s pre → post | `phypara`? | Hardware role |
|---:|---:|---|---|---|
| `0x000000` | `0x90000000` | — | Pass 3 | Base PHY status / config |
| `0x0000a4` | `0x90000148` | `-> 1` | No | Set to `1` at `DevInit` `Step 6.3` (never cleared back to `0`) |

---

## Group `0x01` — DQ, delay, VREF, DCA, and hardware comparator

| CSR index | ARC address | 6400 MT/s pre → post | `phypara`? | Hardware role |
|---:|---:|---|---|---|
| `0x01<d>00c` / `00d` | `0x90020018` / `1a` + `d*0x2000` | `0 -> 0x009a/0x009b` | Pass 1 | Trained write-leveling coarse/fine results (Rank 0 / Rank 1) |
| `0x01<d>00f` | `0x9002001e` + `d*0x2000` | `0x1086 -> 1006 -> 1004 -> 1089` | Pass 3 | Mode/enable (`Step 3.5` `& 0xff78 \| 6`, `Step 3.6` `0x1004`, host post-table `0x1089`) |
| `0x01<d>014` | `0x90020028` + `d*0x2000` | `0x3232 -> 0x3232` | Pass 1 | `Step 3.6` delay timer seed (`((v<<1) & 0x1fe)*160 + 160 = 16,160` DFI clks) |
| `0x01<d><l>10..13` | `0x90020020..26` | `0 -> ~0x0105..0x013a` | Pass 2 | Per-lane RX VREF / inner-scan delay (`0x10/12` Rank 0, `0x11/13` Rank 1; packed `(coarse<<7)\|fine`) |
| `0x01<d>020..21` | `0x90020040..42` | `0 -> 0x44b..48b` | Pass 2 | **Active K3 `RxEn` receive-enable gate delay** (`MR20_A0 & 3 != 0`; coarse `[11:6]`, fine `[5:0]`; Rank 0 / Rank 1) |
| `0x01<d><l>24..25` | `0x90020048..4a` | `0x0100` (nominal) | Pass 2 | Alternate per-lane `RxEn` gate delay (`MR20_A0 & 3 == 0`; stays `0x0100` on K3) |
| `0x01<d><l>26..29` | `0x9002004c..52` | `0 -> trained` | Pass 2 | `WrDq` transmit DQ delay (Rank 0 / Rank 1) |
| `0x01<d>02a..2b` | `0x90020054..56` | `0 -> trained` | Pass 2 | `WrLvl` per-dbyte WCK/CK leveling sweep (`0x2a + rank`) |
| `0x01<d>040, 42..45` | `0x90020080..8a` | `0x0c0c -> 0x0f0f` | Pass 1/3 | TX drive strength (`0x0f0f` = 30 Ω; `>= 60 Ω` fails training) |
| `0x01<d>048, 4a, 4c, 4d` | `0x90020090..9a` | `0x0c00` (60 Ω) | Pass 1 (`48/4a`), Pass 3 (`4c/4d`) | RX ODT impedance (`0x0c00` = 60 Ω default; `0x0800` = 120 Ω shifts `4e/4f` by `+19` taps) |
| **`0x01<d><l>4e`** | `0x9002009c` + `d*0x2000` + `l*0x200` | `0x0035 -> 0x2d..0x4a` | Pass 1 | **Active RX read-eye delay — even DQS beat** (CPU word bit `8*d + l`, `bits 0..31`; written directly from 2D `X_opt`) |
| **`0x01<d><l>4f`** | `0x9002009e` + `d*0x2000` + `l*0x200` | `0x0035 -> 0x2d..0x4a` | Pass 1 | **Active RX read-eye delay — odd DQS beat** (CPU word bit `32 + 8*d + l`, `bits 32..63`; written directly from 2D `X_opt`) |
| `0x01<d><l>50..51` | `0x900200a0..a2` | `0x0035 -> 0x0035` | Pass 1 | Initial read-delay seeds (untouched when `DisableTrainingLoop[1] == 0`) |
| `0x01<d>057` | `0x900200ae` + `d*0x2000` | `0 -> 0 -> 1` | Pass 1 | `Step 3.6` rank-calibration gate bit 0 (host post-training sets `0x0001`) |
| `0x01<d>062..65` | `0x900200c4..ca` | `0x0366` (`0x125f`) / `0x339..393` (`0x12df`) | Pass 2 | `PHY RdDCA` per-dbyte/per-rank duty-cycle calibration (`0x62+r`, `0x64+r`) |
| `0x01<d><l>68..6f` | `0x900200d0..de` | `-> +4 taps in DRAM DCA` | Pass 3 | Per-bit TX DCA delay adjustments |
| `0x01<d><l>80..87` | `0x90020100..0e` | `-> 0` | Pass 1 | Per-lane training mask/control (cleared post-`LPCA`) |
| `0x01<d>0a3` | `0x90020146` + `d*0x2000` | `0x0b33 -> &0xc -> 0x0b33` | Pass 1 | Saved/masked/restored across `DevInit` when `Quickboot == 0` |
| `0x01<d><l>aa` | `0x90020154` | `0 -> trained` | Pass 3 | `RxEn` gate coarse/fine sweep (`0x400*C + 0x20*F`) |
| `0x01<d>0ac` | `0x90020158` + `d*0x2000` | pulse bit 0 | Pass 3 | `Step 3.6` calibration latch strobe (`old \| 1 -> old & ~1`) |
| `0x01<d>0ad` | `0x9002015a` + `d*0x2000` | `0 -> 0x0002` | Pass 1 | `Step 3.6` selected step code `k` (`2` nominal, `5` fallback) |
| `0x01<d>0af` | `0x9002015e` + `d*0x2000` | `0 -> 0x38..0x40` | Pass 1 | Copied from `CSR[0x01<d>0d6]` in `Step 3.6` |
| `0x01<d><l>b5` | `0x9002016a` | `0 -> 1` | Pass 3 | RX VREF DAC & comparator arm (`(vref_4bit << 10) \| 0x0001` via dbyte broadcast `0x01<d>fb5`; e.g., `0x1401`; bit 0 = 1 mandatory to arm `b7`) |
| **`0x01<d><l>b7`** | `0x9002016e` | hardware RO | No | **Hardware transfer-and-compare error latch**: `0x0000` = `PASS`, **`0x0200`** (bit 9) = `FAIL`; sticky until cleared by `0x01f0bb` |
| `0x01<d><l>b8` | `0x90020170` | hardware RO | No | Per-lane comparator status: **`0x0400`** (bit 10) = `PASS`, **`0x0200`** (bit 9) = `FAIL`, `0x0000` = idle / not compared |
| `0x01f0b9` / `ba` | `0x9003e172` / `74` | **`0x0001`** during `RdDQS`/`WrLvl`/`MxRdLat` | Pass 3 | RX capture/compare path enables (**must be `1` during `RdDQS`**; clearing to `0` disables comparator) |
| `0x01f0bb` | `0x9003e176` | `0 -> 0x1ff -> 0x3ff -> 0x1ff -> 0` (init) / `0x3ff -> 0` | No | Broadcast clear of sticky `b7` comparator error latches |
| `0x01<d>0bc` | `0x90020178` | hardware RO (`0x01ff` active) | No | **Per-dbyte 9-lane RX data-received / activity mask** (`0x01ff` on both `PASS` and `FAIL` when DRAM answered; not an error flag) |
| `0x01<d>0bd` | `0x9002017a` | hardware RO (`0x01ff` FAIL / `0` PASS) | No | **Per-dbyte 9-lane error summary mask** (`1 << lane` for each failing lane, `0x0000` on `PASS`) |
| `0x01<d><l>be` | `0x9002017c` | `1` on `l=0`, `0` on `l=1..8` | Pass 3 | Per-lane enable mask (one-hot `1 << l` during `RxEn`; lanes `0` & `4` during `WrLvl`) |
| `0x01<d>0d0..d6` | `0x900201a0..ac` | hardware RO | Pass 1 (`d0..d4`) | `Step 3.6` step capture (`d0..d4`), reference (`d5`, `0x41..0x43`), and copy source (`d6`) |
| `0x01<d>0d9` | `0x900201b2` + `d*0x2000` | `0 -> 0x009c` (`156`) | Pass 1 | Written `0x1000` in `Step 3.6`, `0x009c` across all active slices in `Step 3.7` |
| `0x01f001` | `0x9003e002` | `0` (8-lane `RdDQS`), `1 -> 0` (DBI/lane-8) | No | PHY training mode gate (`0` with `MR46 = 0` for 8-lane `RdDQS`; `1` around `MR46 = 0x04 -> 0x00` for DBI/lane-8 pass) |
| `0x01f007` | `0x9003e00e` | `1 -> 0` | No | `PHY DCA` enable (`0x01f007 \| pstate_bank = 1`, returns to `0` at exit) |

---

## Group `0x02` — Master clock, PLL, DLL, reset, and ACSM sequencer

| CSR index | ARC address | 6400 MT/s pre → post | `phypara`? | Hardware role |
|---:|---:|---|---|---|
| `0x02000a` | `0x90040014` | `0x0040 -> 0x7e..0x86` | Pass 1 | Latched CA clock period (`CSR[0x0300bf] & 0x01ff`) |
| `0x020011` | `0x90040022` | `0x006f -> 0x000f -> 0x006f` | Pass 1 (Seg 11) | Saved/masked `& 0xff9f` in `Step 3.3`, restored in `Step 6.3` (`Quickboot == 0`) |
| `0x020012` | `0x90040024` | `0xa1a1 -> 0x7353` | Pass 1 | Primary frequency bucket from `DRAMFreq / DfiFreqRatio` (`0x7353` at both 6400 & 4800 MT/s) |
| `0x020017` | `0x9004002e` | `0x0040 -> 0x3e..0x40` | Pass 1 | Latched DQ clock period (`CSR[0x0100e0] & 0x01ff`) |
| `0x020020` / `21` | `0x90040040` / `42` | `1 -> poll -> 0` | No | ACSM trigger (`0x20`) and **active-high `ACSM_DONE`** (`0x21`: `1` = done, `0` = busy) |
| `0x020022` / `23` | `0x90040044` / `46` | `0/200/300`, `end_slot` | No | ACSM start / inclusive end slot (`+ pstate`). See [post-stop SRAM sensitivity](appendix-wrlvl-rdc.md#diagnostic) |
| `0x020024` | `0x90040048` | RO dummy read | No | Short-delay dummy read target when `rtc_ticks < 16` |
| `0x020027` | `0x9004004e` | `0` (`DevInit`) / `0x0f` (sweeps) | No | ACSM burst repeat count (`N - 1` extra bursts; controlled by `BitTimeControl` & `MsgMisc[2]`) |
| `0x020028` / `02f0a5` / `02f077` | `0x90040050`, `5e14a`, `5e0ee` | `1 -> 1 -> 0` | No | Configuration commit strobe triad (strict order, no wait between stores) |
| `0x020031` | `0x90040062` | `0` (one-shot) / `1` (loop) | No | ACSM continuous-loop enable |
| `0x020037` | `0x9004006e` | bit 6 set/cleared | No | Host sets bit 6 during result collection; clears bit 6 before quickboot ACSM restore |
| `0x020049` / `02f049` | `0x90040092` / `5e092` | `0x01f0`, `u \| 0x400 -> 0x200` | Pass 1 | Quickboot DLL recalibration control |
| `0x02004a..4c` / `88..8a, 8c` | `0x90040094..98`, `110..118` | `QBPll*` | Pass 3 | PLL state copied to Message Block `0x130`–`0x13d` when `Pstate & 0x20` |
| `0x02004e` | `0x9004009c` | `0x0b..0x0d` (6400) / `0x09` (4800) | Pass 1 | Live DLL calibration code (`sampled_200cf & 0x1f`, scales linearly with data rate) |
| `0x020060` | `0x900400c0` | `2 -> 3` | Pass 1 | `MemResetL` (`3` on reference profile where `Misc[0] == 0`) |
| `0x02006e` | `0x900400dc` | `1 -> 0` | No | Pre-reset enable (`1` at Phase 3 entry, cleared to `0` at `Step 6.3` / pre-DLL). [Measured RDC launch](appendix-wrlvl-rdc.md#aj2) reads `1` |
| `0x020072` / `73` | `0x900400e4` / `e6` | `CsPresentChA/B` (`0x0003`) | No | Active rank masks for Channel A and Channel B |
| `0x020078` / `a2` / `f8` | `0x900400f0`, `144`, `1f0` | PLL: `0`, `[1:0]=2`, `0` | No | PLL reset (`0x78`), clock mux (`0xa2`: `0`=off, `1`=direct, `2`=PLL), bypass (`0xf8`) |
| `0x0200c0` / `c1` | `0x90040180` / `82` | `0x0000` / `0x0000` | No | Kept `0` on K3 LPDDR5 (`CSR[0x010009] == 0`) |
| `0x0200cf` | `0x9004019e` | `0x001f` idle (live when `02f0e0==1`) | No | Live DLL readout sampled into `CSR[0x02004e]` while `CSR[0x02f0e0] == 1` |
| `0x0200e3` / `e5` | `0x900401c6` / `ca` | saved/restored | No | Period-counter strobe (`0x0200e5 &= ~0x1f`, `0x0200e3` bit-10 falling edge `0x0c00 -> 0x0800`) |
| `0x02011c` | `0x90040238` | `1 -> 0` (`0x07`) / `4 -> 0` (`0xff`) | No | Terminal PMU status pulse before halting |
| `0x020186` / `187` | `0x9004030c` / `0e` | `0x00a1 -> 0x0073`, `0x40 -> 0x41..42` | Pass 1 | Secondary frequency bucket (`0x020186`) and unmasked copy of `CSR[0x0100d5]` (`0x020187`) |
| `0x020303..20` | `0x90040606..40` | DQ block reset | Pass 1 | DQ reset sequence (`Step 3.4` / quickboot Step 4, `130 µs` pulse on `0x020311`) |
| `0x020314` / `315` | `0x90040628` / `2a` | RO `0x36..3b` / `0x7b..83` | No | Hardware calibration outputs feeding `CSR[0x090808]` and `CSR[0x090813]` |
| `0x02f052` | `0x9005e0a4` | `1 -> delay(10) -> 0` | No | Commit pulse (`MsgMisc[0] == 1`; issued 5× in quickboot) |
| `0x02f0a0` | `0x9005e140` | `1 -> delay(0x20) -> 0` | No | Channel/rank timing commit pulse |
| `0x02f0c3` / `e0` | `0x9005e186` / `1c0` | quickboot Step 6 | No | DLL sample enable (`0x02f0e0 = 1 -> 1 µs -> sample 0x0200cf -> 0x02f0c3 = 1 -> 0x02f0e0 = 0`) |

---

## Groups `0x03`, `0x04`, `0x07`, `0x09`, `0x0a`, `0x0c`, `0x0d`

| Group / CSR | ARC address | `phypara`? | Hardware role |
|---:|---|---|---|
| `0x030001/02/90`, `030801`, `031090`, `03f001/02` | `0x90060002..` | Pass 1/2/3 | CA/CS timing & `LPCA` (`SequenceCtrl[12]`); `0x0300bf` (`0x9006017e`) is the 9-bit CA period counter |
| `0x03<d>040..43` | `0x90060080..86` | Pass 1 | AC TX drive strength / custom slew-impedance targets (`EnCustomSettings`) |
| `0x041000`–`0x041fff` | `0x90082000..3ffe` | Separate `4096` hw | ACSM instruction SRAM (see [appendix-acsm-encoding.md](appendix-acsm-encoding.md)) |
| `0x070011`, `0x070060..65`, `0x07<l>024..2b`, `0x07f0d6/d7` | `0x900e0022..` | Pass 3 | PHY pattern generator (`0x5a3c`, Pass 1 `0x16`/`0x88`, Pass 2 `0x10`/`0x8c`) and `MxRdLat` |
| `0x09002e` / `09002f` | `0x9012005c` / `5e` | Pass 3 (Seg 48) | 16-bit hardware signature canary (`0x6745`, `0x00f2`; start of `1,536`-entry sequential Segment 48) |
| `0x090808` / `090813` | `0x90121010` / `26` | Pass 3 | ACSM clock dividers `(CSR[0x020314] << 8) \| 1` and `(CSR[0x020315] << 8) \| 1` |
| `0x09080b` / `09080c` | `0x90121016` / `18` | Pass 3 | Masked `& 0xff9f` → `0x000f` alongside `0x090808` |
| `0x09f02d` | `0x9013e05a` | No | Set to steady `1` after quickboot DLL recalibration (K3 PHY version `8`–`10`) |
| `0x0a0000`–`0x0a3fff` | `0x90140000+` | No | Multi-P-state SRAM (`4` halfwords at `0x90140000 + 2*Pstate`; written only if `FCDfi*AcsmStart != 0`) |
| `0x0c0004`, `0c0032..34` | `0x90180008`, `64/66/68` | No | PMU mailbox: status (`0x0c0004`), low data (`0x0c0032`), doorbell/ACK (`0x0c0033`), high data (`0x0c0034`) |
| `0x0c0080` | `0x90180100` | No | `UCCLK_HCLK_ENABLES` (`2 -> 3 -> 7` by host; PMU reads once to compute `shift = 1 & ~(v >> 2)`) |
| `0x0c0086` | `0x9018010c` | Pass 1 | Host ECC/status control (untouched during full training; restored in quickboot Pass 1) |
| `0x0c00ee` | `0x901801dc` | No | Hardware PHY IP version (`& 0x0fff` → `8`–`10` on K3) |
| `0x0d0000` / `0d0036` / `0d0099` / `0d00e7` | Host APB control | No | `MICRO_CONT_MUX_SEL` (`0`=host, `1`=PMU), APB-only (`0x0d0036`), `MICRO_RESET` (`9 -> 1 -> 0` at `0x0d0099`), clock gate (`0x0d00e7 = 0x0600`) |
