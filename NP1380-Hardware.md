# Overview

Hardware | Part number | Features
----|----|----
CPU | Ingenic JZ4740 | **336MHz** JzRISC 32bits (mipsel)
SDRAM | [HY57V561620FTP-H](https://opennoah.github.io/datasheet/HY57V561620FTP-H.pdf) | **64MiB** (2x 4Banks x 4M x 16bits)
NAND | [K9GAG08U0M](https://opennoah.github.io/datasheet/K9GAG08X0D_0.0TSOP.pdf) | **2GiB** (4096Blocks x 128Pages x (4k+218)Bytes)

# Interfaces

Interface | Availability | Comment
----|----|----
UART | UART0 | ttyS0 default: 115200bps, 8n1
JTAG | Yes |
Boot select | Yes | [USB boot working](https://opennoah.github.io/assets/usbboot1.4b-tools.7z)

# Keypad layout

## PCB connectors

From top to bottom:

Buttons | Left | Right | Buttons
---|---|---|---
S1: MENU | GND | GND | S4: ESCAPE
S4: UP | GND | GND | S3: PGUP
S2: LEFT | NC | RT7 | S1: PGDOWN
S3: RIGHT | LT3 | RT6 | S2: ENTER
S5: DOWN | LT4 | RT5 |
S6: SOUND | LT5 | RT4 |
&nbsp; | LT6 | RT3 |
&nbsp; | LT7 | NC |
&nbsp; | GND | GND |
&nbsp; | GND | GND |

## Matrix layout

&nbsp; | **LT7** | **LT6** | **RT7**
---|---|---|---
**LT3/RT4** | RIGHT | UP | ENTER
**LT4/RT5** | LEFT | DOWN | ESCAPE
**LT5/RT6** | SOUND | MENU | PGDOWN
**RT3** | VOL+ | VOL- | PGUP
