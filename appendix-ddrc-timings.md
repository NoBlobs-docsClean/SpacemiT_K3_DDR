<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

[← Previous: Appendix: PHY & PMU CSR Reference](appendix-phy-csr-reference.md) | [Index](README.md#reading-order-and-contents) | [Next: Appendix: Reference Envelopes (6400 SPI & 4800 FDL) →](appendix-reference-envelope.md)

# Appendix: DDRC reference timing tables

> **Provenance & scope:** The reference 32-bit DDRC register values below correspond to the open-source K3 LPDDR5 bootloader configuration (`GPL-2.0`) for **`MT62F2G32D4DS`** across four supported topologies (`6400` and `4800` MT/s, 1/2 ranks, x16/x8). For any other LPDDR5 part, recompute all timing fields from the device datasheet using the conversion rule below and validate on hardware.

## 1. Timing and DFI registers (`47` registers × `4` topologies)

All offsets are **byte offsets** from `DDRC_BASE` (`DDR0: 0xcb000000`, `DDR1: 0xcc000000`), accessed as 32-bit words.

| Byte offset | Register | `6400` MT/s, 2R, x16 (`x8=0`) | `6400` MT/s, 1R, x16 (`x8=0`) | `4800` MT/s, 2R, x16 (`x8=0`) | `6400` MT/s, 2R, x8 (`x8=1`) |
|---:|---|---:|---:|---:|---:|
| `0x00000` | `dramset1tmg0` | `0x28103622` | `0x28103622` | `0x1f0c291a` | `0x29103622` |
| `0x00004` | `dramset1tmg1` | `0x00100630` | `0x00100630` | `0x000c0524` | `0x00100630` |
| `0x00008` | `dramset1tmg2` | `0x09111117` | `0x09111117` | `0x070d0f13` | `0x09121219` |
| `0x0000c` | `dramset1tmg3` | `0x000c212f` | `0x000c212f` | `0x000a1a25` | `0x000c2230` |
| `0x00010` | `dramset1tmg4` | `0x0f04040f` | `0x0f04040f` | `0x0b04030b` | `0x0f04040f` |
| `0x00014` | `dramset1tmg5` | `0x02040c09` | `0x02040c09` | `0x02030907` | `0x02040c09` |
| `0x00018` | `dramset1tmg6` | `0x00000012` | `0x00000012` | `0x0000000e` | `0x00000012` |
| `0x0001c` | `dramset1tmg7` | `0x00c90003` | `0x00c90003` | `0x00970002` | `0x00c90003` |
| `0x00024` | `dramset1tmg9` | `0x00020410` | `0x00020410` | `0x0002030d` | `0x00020412` |
| `0x00030` | `dramset1tmg12` | `0x00030000` | `0x00030000` | `0x00030000` | `0x00030000` |
| `0x00034` | `dramset1tmg13` | `0x0c100002` | `0x0c100002` | `0x0a100002` | `0x0c100002` |
| `0x00038` | `dramset1tmg14` | `0x002000e6` | `0x002000e6` | `0x001800ad` | `0x002000e6` |
| `0x0005c` | `dramset1tmg23` | `0x009d0009` | `0x009d0009` | `0x00760007` | `0x009d0009` |
| `0x00060` | `dramset1tmg24` | `0x000f160e` | `0x000f160e` | `0x000d120c` | `0x0010170e` |
| `0x00064` | `dramset1tmg25` | `0x00002806` | `0x00002806` | `0x00001f05` | `0x00002906` |
| `0x00078` | `dramset1tmg30` | `0x00191318` | `0x00191318` | `0x00141114` | `0x001a1419` |
| `0x00580` | `dfitmg0` | `0x033f021f` | `0x033f021f` | `0x032f0217` | `0x0343021f` |
| `0x00584` | `dfitmg1` | `0x00080303` | `0x00080303` | `0x00080303` | `0x00080303` |
| `0x00588` | `dfitmg2` | `0x00183f1f` | `0x00183f1f` | `0x00182f17` | `0x0018431f` |
| `0x00590` | `dfitmg4` | `0x180c0403` | `0x180c0403` | `0x10080403` | `0x1c0c0403` |
| `0x00594` | `dfitmg5` | `0x0410000f` | `0x0410000f` | `0x040c000f` | `0x0410000f` |
| `0x005a4` | `dfilptmg1` | `0x00000300` | `0x00000300` | `0x00000300` | `0x00000300` |
| `0x005a8` | `dfiupdtmg0` | `0x71a4000d` | `0x71a4000d` | `0x7140000d` | `0x71a4000d` |
| `0x005b4` | `dfiupdtmg2` | `0xe000012c` | `0xe000012c` | `0xe000012c` | `0xe000012c` |
| `0x005b8` | `dfiupdtmg3` | `0x12c00147` | `0x12c00147` | `0x12c000e7` | `0x12c00147` |
| `0x00600` | `rfshset1tmg0` | `0xc03f0c34` | `0xc03f0c34` | `0xc03f092c` | `0xc03f0c34` |
| `0x00604` | `rfshset1tmg1` | `0x00e00070` | `0x00e00070` | `0x00a80054` | `0x00e00070` |
| `0x00608` | `rfshset1tmg2` | `0x06480000` | `0x06480000` | `0x05360000` | `0x06480000` |
| `0x00650` | `rfmset1tmg0` | `0x00000098` | `0x00000098` | `0x00000072` | `0x00000098` |
| `0x00800` | `zqset1tmg0` | `0x001804d7` | `0x001804d7` | `0x001203ab` | `0x001804d7` |
| `0x00804` | `zqset1tmg1` | `0x02800100` | `0x02800100` | `0x01e00100` | `0x02800100` |
| `0x00b04` | `derateval0` | `0x1024100a` | `0x1024100a` | `0x0c1b0c08` | `0x1024100a` |
| `0x00b08` | `derateval1` | `0x00000033` | `0x00000033` | `0x00000027` | `0x00000033` |
| `0x00d00` | `tmgcfg` | `0x00000001` | `0x00000001` | `0x00000001` | `0x00000001` |
| `0x00d04` | `ranktmg0` | `0x00000e12` | `0x00000e12` | `0x00000d10` | `0x00000e12` |
| `0x00d08` | `ranktmg1` | `0x0000150b` | `0x0000150b` | `0x0000120b` | `0x0000160a` |
| `0x10000` | `mstr0` | `0x03080008` | `0x01080008` | `0x03080008` | `0x03080008` |
| `0x10104` | `deratectl1` | `0x00000005` | `0x00000005` | `0x00000005` | `0x0000000f` |
| `0x10108` | `deratectl2` | `0x00000005` | `0x00000005` | `0x00000005` | `0x0000000f` |
| `0x10180` | `pwrctl` | `0x00000011` | `0x00000011` | `0x00000011` | `0x00000011` |
| `0x10200` | `rfshmod0` | `0x00000361` | `0x010003f3` | `0x00000361` | `0x00000361` |
| `0x10380` | `sched0` | `0x80012010` | `0x80012010` | `0x80012010` | `0x80012010` |
| `0x10508` | `dfiupd0` | `0xc0000000` | `0xc0000000` | `0xc0000000` | `0xc0000000` |
| `0x10510` | `dfimisc` | `0x00010005` | `0x00010005` | `0x00010005` | `0x00010005` |
| `0x10518` | `dfiphymstr` | `0x70000000` | `0x70000000` | `0x70000000` | `0x70000000` |
| `0x10b84` | `opctrl1` | `0x00000003` | `0x00000003` | `0x00000003` | `0x00000003` |
| `0x10d00` | `inittmg0` | `0x00020002` | `0x00020002` | `0x00020002` | `0x00020002` |

---

## 2. Control, DFI handshake, and host port registers (`13` registers)

Programmed across the controller initialization and activation stages (see [03-ddrc-and-clock.md](03-ddrc-and-clock.md) and [06-full-initialization.md](06-full-initialization.md)):

| Byte offset | Register | Reference value(s) | Role |
|---:|---|---|---|
| `0x10b84` | `opctrl1` | `0x00000002` → `0x00000003` | Initial operation control |
| `0x10d00` | `inittmg0` | `0xc0020002` → `0x00020002` | Initialization timing control |
| `0x10180` | `pwrctl` | `0x00000800` / `0x00000811` → `0x00000011` | Power control (bit `11` gates PHY release) |
| `0x10208` | `rfshctl0` | `0x00000001` | Refresh control |
| `0x10280` | `zqctl0` | `0x80000000` → `0x00000000` | Triggers ZQ calibration during init |
| `0x10288` | `zqctl2` | `0x00000001` → `0x00000000` | ZQ configuration |
| `0x10c80` | `swctl` | `0` → `1` | Commits dynamic/quasi-dynamic register updates |
| `0x10c84` | `swstat` | poll bit `0` == `1` | Confirms `swctl` commit completion |
| `0x10510` | `dfimisc` | `0x00010014` / `0x00010034` / `0x00010015` | DFI initialization and mode transitions |
| `0x20090` | `pctrl0` | `1` | Enables host AXI port 0 |
| `0x21090` | `pctrl1` | `1` | Enables host AXI port 1 |
| `0x22090` | `pctrl2` | `1` | Enables host AXI port 2 |
| `0x23090` | `pctrl3` | `1` | Enables host AXI port 3 |
| `0x24090` | `pctrl4` | `1` | Enables host AXI port 4 |

---

## 3. Datasheet conversion and verification rules

- **Cycle conversion**: For parameters measured in memory-clock cycles, convert datasheet nanoseconds as `ceil(ns * data_rate_mtps / 2000)` (always rounding **up** so minimum DRAM timing constraints are never violated).
- **Commit & operational checks**: Poll `swstat` (`0x10c84`) bit `0 == 1` after every `swctl = 1` (`0x10c80`), and verify `stat[1:0] == 01` before enabling host ports `pctrl0..4`. An underspecified timing register often manifests only under sustained multi-core stress rather than during boot.
