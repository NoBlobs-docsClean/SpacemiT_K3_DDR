<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[Training behavior](07-training-behavior.md) · [ACSM encoding](appendix-acsm-encoding.md) · [Index](README.md)

# WrLvl and RDC at 6400 MT/s (AK1 and AJ2)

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

### Captured rank-zero command words

Each row gives a slot and its four halfwords. Unlisted slots within
each window were zero. Only rank zero was captured for these payloads.
The Part B launch bounds were measured separately. A complete corrected
Part B payload and the rank-one variants remain unverified.

| Part A slot | Halfwords | RDC slot | Halfwords |
|---:|---|---:|---|
| 4 | 0000 4000 0000 0400 | 200 | 0000 0000 0000 0080 |
| 6 | 0000 0000 0000 0400 | 202 | 0000 0000 0000 2b00 |
| 8 | 0000 0000 0000 5f00 | 203 | 0000 0000 0000 0800 |
| 9 | 0000 0000 0000 1000 | 204 | 4000 0000 0000 0400 |
| 10 | 0001 0003 0000 0400 | 206 | 0000 0000 0000 2f00 |
| 12 | 0000 0000 0000 6f00 | 208 | 4000 0000 0000 0400 |
| 13 | 0000 0000 0000 0800 | 209 | 402c 0d00 0000 0000 |
| 14 | 0000 0000 0000 1e80 | 210 | 4050 0803 0000 7f00 |
| 16 | 0000 0000 0000 0500 | 212 | 4000 0000 0000 2e00 |
| 18 | 0000 0000 0000 0400 | 213 | 0000 0000 0000 0400 |
| 20 | 0000 0000 0000 6b00 | 214 | 0000 0000 0000 0500 |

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
