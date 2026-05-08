# Overview

Hardware | Part number | Features
----|----|----
CPU | Ingenic JZ4740 [PM](https://opennoah.github.io/datasheet/JZ4740_pm.pdf) [DS](https://opennoah.github.io/datasheet/JZ4740_ds.pdf) | **336MHz** JzRISC 32bits (mipsel)
SDRAM | [HY57V561620FTP-H](https://opennoah.github.io/datasheet/HY57V561620FTP-H.pdf) | **64MiB** (2x 4Banks x 4M x 16bits)
NAND | [K9GAG08U0M](https://opennoah.github.io/datasheet/U9_K9GAG08U0M.pdf) | **2GiB** (4096Blocks x 128Pages x (4k+128)Bytes)
LCD | [PT035TN01-v3](https://opennoah.github.io/datasheet/PT035TN01-v3.pdf) | 320x240 8-bit RGB mode
UDC | Mentor Graphics Inventra HDRC [DOC](https://linux-sunxi.org/File:Musbmhdrc.pdf) | With DMA support

# Interfaces

Interface | Availability | Comment
----|----|----
UART | UART0 | ttyS0 default: 115200bps, 8n1
JTAG | Yes |
Boot select | Yes | [USB boot working](https://github.com/OpenNoah/usbboot)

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

# GPIO configuration

## GPIO port A

Pin  | Mode | Function
-----|------|---------
31:0 | AF0  | Memory controller: Data bus

## GPIO port B

Pin   | Mode   | Function
------|--------|---------
31    | AF0    | Memory controller: Write enable 0
30    | INPUT  | Charging status, 1: charging done
29    | INT    | USB device port, 1: connected
28    | INPUT  | ?
27    | INT    | MMC/SD detection, 1: Present
26:25 | AF0    | Memory controller: Chip select
24:19 | AF0    | Memory controller: SDRAM specific
18:17 | OUTPUT | ?
16:0  | AF0    | Memory controller: Address bus

## GPIO port C

Pin   | Mode   | Function
------|--------|---------
31    | INPUT  | JTAG(SEL=0)/UART(SEL=1) select
30    | INPUT  | Memory controller: NAND ready/busy
29:28 | AF0    | Memory controller: NAND RD&WR enables
27    | OUTPUT | MMC/SD power, active low
26:24 | AF0    | Memory controller: Write enable 1-3
23    | INPUT  | LCD select, 0: `KD035G6`, 1: `PT035TN01_V5`
22:21 | OUTPUT | ?
20:18 | AF0    | LCD controller: Clock & sync
17:10 | GPIO   | `[17:10]=II_IIIIOI`
9     | OUTPUT | LCD enable, 1: on
8     | OUTPUT | ?
7:0   | AF0    | LCD controller: Data bus

## GPIO port D

Pin   | Mode   | Function
------|--------|---------
31    | OUTPUT | ?
30    | INPUT  | ?
29    | AF1/0  | Power button, 0: Pressed
28    | OUTPUT | ?
27    | AF0    | PWM4 output, LCD backlight
26:25 | AF1    | UART0
24:22 | INPUT  | ?
21:18 | AF0    | SSI
17    | INPUT  | Matrix keyboard: LT4/RT5
16    | INPUT  | ?
6:4   | INPUT  | ?
15    | INPUT  | Matrix keyboard: LT5/RT6
14    | INPUT  | ?
13:8  | AF0    | MMC/SD controller
7     | GPIO   | Matrix keyboard: RT7
3     | GPIO   | Matrix keyboard: LT6
2     | GPIO   | Matrix keyboard: LT7
1     | INPUT  | Matrix keyboard: LT3/RT4
0     | INPUT  | Matrix keyboard: RT3
