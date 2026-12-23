# Overview

Hardware | Part number | Features
----|----|----
CPU | Ingenic JZ4740 [PM](https://opennoah.github.io/datasheet/JZ4740_pm.pdf) [DS](https://opennoah.github.io/datasheet/JZ4740_ds.pdf) | **336MHz** JzRISC 32bits (mipsel)
SDRAM | [HY57V561620FTP-6](https://opennoah.github.io/datasheet/HY57V561620FTP-H.pdf) | **64MiB** (2x 4Banks x 4M x 16bits)
NAND | [K9GAG08U0M](https://opennoah.github.io/datasheet/U9_K9GAG08U0M.pdf) | **2GiB** (4096Blocks x 128Pages x (4k+128)Bytes)
LCD | [AT043TN24](https://opennoah.github.io/datasheet/AT043TN24-480272.pdf) | 480x272 18-bit parallel mode
USB hub | [AU9254](https://opennoah.github.io/datasheet/1809140213_Alcor-Micro-AU9254A21-HAS-GR_C6511.pdf) | 4-port USB 1.1 hub controller
I2C IO port | [CAT9555Y1](https://opennoah.github.io/datasheet/CAT9555-D.PDF) | 16-bit IO port with interrupt

# Interfaces

Interface | Availability | Comment
----|----|----
UART | UART0 | ttyS0 default: 115200bps, 8n1
JTAG | Yes |
Boot select | Yes | [USB boot working](https://github.com/OpenNoah/usbboot)

# Express card

Express card is connected via a 4-prot USB hub controller chip.

Presumably the USB hub chip also serves the USB-HOST port.

# Keypad layout

Matrix keyboard is connected to the CAT9555 I2C IO port chip.

Signal | Connection
----|----
I2C address | 0x20 (A2, A1, A0 = 0)
I/O0.0-I/O0.7 (P0.x) | Output, scan lines, active low
I/O1.0-I/O1.7 (P1.x) | Input, key lines, 0: pressed
INT | PD2, active low
Power | PD30, 0: on

## Matrix layout

&nbsp;   | **P1.0** | **P1.1** | **P1.2** | **P1.3** | **P1.4** | **P1.5** | **P1.6** | **P1.7**
---------|----------|----------|----------|----------|----------|----------|----------|------------
**P0.0** | VOL+     | Menu     | Back     | PgDown   | PgUp     | P        | 0        | Back (2nd)
**P0.1** | VOL-     | Caps     | Help     | , *"*    | L *)*    | O        | 9        | -
**P0.2** | -        | Sound    | Left     | M *\\*   | K *(*    | I        | 8        | -
**P0.3** | Enter    | Del      | Right    | N *;*    | J *\**   | U        | 7        | -
**P0.4** | Space    | Z *<*    | Shift    | B *:*    | H *.*    | Y        | 6        | Enter (2nd)
**P0.5** | IME      | S *@*    | A *!*    | V *?*    | G *,*    | T        | 5        | -
**P0.6** | Down     | W        | Q        | C */*    | F *%*    | R        | 4        | -
**P0.7** | Up       | 2        | 1        | X *>*    | D *#*    | E        | 3        | Shift (2nd)

Decoded from the key table and scan code of the vendor kernel, not traced on the PCB:

- *(2nd)*: The kernel has a second position for Back, Enter and Shift on P1.7. The keyboard has only one of each key, so these may not be fitted.
- VOL+ and VOL-: The kernel only gives two key codes, 120 (P0.0) and 121 (P0.1). The directions are assumed from the [NP1380](NP1380-Hardware#matrix-layout), which uses the same codes.

# GPIO configuration
Group | Config | Function
---|---|---
PA0-PA31 | AF0 | Memory controller: Data bus
||
PB0-PB16 | AF0 | Memory controller: Address bus
PB17-PB18 | INPUT | ?
PB19-PB24 | AF0 | Memory controller: SDRAM specific
PB25-PB26 | AF0 | Memory controller: Chip select
PB27 | INT, HIGH/LOW | MMC/SD detection, 1: Present
PB28 | INPUT | ?
PB29 | INT, LOW | ?
PB30 | INPUT | ?
PB31 | AF0 | Memory controller: Write enable 0
||
PC0-PC17 | AF0 | LCD controller: Data bus
PC18-PC21 | AF0 | LCD controller: Clock & sync
PC22 | OUTPUT | LCD Enable, 0: on
PC23 | OUTPUT | LCD Enable, 1: on
PC24-PC26 | AF0 | Memory controller: Write enable 1-3
PC27 | OUTPUT | MMC/SD power, 0: on
PC28-PC29 | AF0 | Memory controller: NAND RD&WR enables
PC30 | INPUT | Memory controller: NAND ready/busy
PC31 | INPUT | JTAG(SEL=0)/UART(SEL=1) select
||
PD0-PD1 | INPUT | ?
PD2 | INT, LOW | Matrix keyboard: CAT9555 interrupt
PD3 | INT, LOW | ?
PD4 | OUTPUT | LCD backlight, 1: on
PD5 | INPUT | ?
PD6 | INT, LOW | Express card detection, 0: inserted
PD7 | INPUT | ?
PD8-PD13 | AF0 | MMC/SD controller
PD14 | INT, LOW | Express card switch, 0: on
PD15 | OUTPUT | ?
PD16 | OUTPUT | ALCOR USB hub power, 1: on
PD17 | OUTPUT | Express card power, 1: on
PD18 | AF0 | SSI
PD19 | OUTPUT | SSI CE0?
PD20-PD21 | AF0 | SSI
PD22 | OUTPUT | ?
PD23-PD24 | AF1 | I2C
PD25-PD26 | AF1 | UART0
PD27 | AF0 | PWM4 output, LCD backlight, 1: on
PD28 | OUTPUT | ?
PD29 | AF1/0 | Power button, 0: pressed
PD30 | OUTPUT | Matrix keyboard power, 0: on
PD31 | OUTPUT | Express card LED, 0: on<br>(also requires USB hub power and Express card switch on)
