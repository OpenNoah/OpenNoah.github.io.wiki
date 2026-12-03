# Overview

The NP1100 is a JZ4740-based tablet from the "np1000" family \
(the guest firmware uses `/pics/np1000/` paths). \
It is the smallest-storage JZ4740 Noah tablet: \
1 GiB NAND with 2 KiB pages, and a yaffs2 root file system \
(like the NP1500, it is not UBI-based).

Hardware | Part number | Features
----|----|----
CPU | Ingenic JZ4740 [PM](https://opennoah.github.io/datasheet/JZ4740_pm.pdf) [DS](https://opennoah.github.io/datasheet/JZ4740_ds.pdf) | **336MHz** JzRISC 32bits (mipsel)
SDRAM | Chip ID not identified | **64MiB**
NAND | Samsung, Manufacturer ID: 0xec, Chip ID: 0xd3 ("Samsung NAND 1GiB 3,3V 8-bit") | **1GiB** (4096Blocks x 128Pages x (2k+64)Bytes)
LCD | A030DL01_V6 (panel string reported by U-Boot) | 320x240 TFT

# Interfaces

Interface | Availability | Comment
----|----|----
UART | UART0 | ttyS0 default: **57600**bps, 8n1 (unlike the NP1500's 115200)
SD/MMC | Yes | SD card slot, source of the system upgrade files
Keypad | No matrix | No matrix keypad is wired in the current board model; U-Boot prints `keypad is off!`

# MTD layout

Nine partitions on the 1 GiB device (from the Linux 2.4.20 boot log):

```
Creating 9 MTD partitions on "NAND 1GiB 3,3V 8-bit":
0x00000000-0x00200000 : "NOAH U-boot partition 0"
0x00200000-0x00400000 : "NOAH Serial partition 1"
0x00400000-0x00600000 : "NOAH Kernel partition 2"
0x00600000-0x01800000 : "NOAH ROOT FS partition 3"
0x01800000-0x02300000 : "NOAH  Settings partition 4"
0x02300000-0x0cd00000 : "NOAH Program FS partition 5"
0x0cd00000-0x15900000 : "NOAH Data FS partition 6 "
0x15900000-0x16500000 : "NOAH User FS partition 7 "
0x16500000-0x40000000 : "NOAH User Disk  partition 8  vfat, do not mount "
```

| mtd | Size | Filesystem / use |
---|---|---|
| 0 | 2 MiB | U-Boot |
| 1 | 2 MiB | Serial number / environment |
| 2 | 2 MiB | Kernel (`uImage`, read by U-Boot at offset 0x400000) |
| 3 | 18 MiB | yaffs2 root filesystem, mounted read-only |
| 4 | 11 MiB | yaffs2 settings (touch calibration, preferences) |
| 5 | 170 MiB | Program filesystem |
| 6 | 140 MiB | Data filesystem |
| 7 | 12 MiB | User filesystem |
| 8 | 667 MiB | vfat user disk; not mounted by the kernel |

# Keypad

The 3x4 matrix keypad is not wired in the current QEMU board model; \
only the dedicated pins are active (`qemu/hw/mips/noah_np1100.c`):

Pin | Function
---|---
PD29 | Power key, 0: pressed
PD22 | SD card detect, 0: inserted
PB30 | Right key
