# Overview

Hardware | Part number | Features
----|----|----
CPU | Ingenic JZ4740 [PM](https://opennoah.github.io/datasheet/JZ4740_pm.pdf) [DS](https://opennoah.github.io/datasheet/JZ4740_ds.pdf) | **336MHz** JzRISC 32bits (mipsel)
SDRAM | [HY57V561620FTP-6](https://opennoah.github.io/datasheet/HY57V561620FTP-H.pdf) | **64MiB** (2x 4Banks x 4M x 16bits)
NAND | [K9GAG08U0M](https://opennoah.github.io/datasheet/K9GAG08X0D_0.0TSOP.pdf) | **2GiB** (4096Blocks x 128Pages x (4k+218)Bytes)
LCD | AT043TN24 | 484x272

# Interfaces

Interface | Availability | Comment
----|----|----
UART | UART0 | ttyS0 default: 115200bps, 8n1
JTAG | Yes |
Boot select | Yes | [USB boot working](https://github.com/OpenNoah/usbboot)

# Keypad layout

Matrix keyboard not directly conencted to SoC, extra interface chip used?

# GPIO configuration
Group | Config | Function
---|---|---
PA0-PA31 | AF0 | Memory controller: Data bus
||
PB0-PB16 | AF0 | Memory controller: Address bus
PB17-PB18 | OUTPUT | ?
PB19-PB24 | AF0 | Memory controller: SDRAM specific
PB25-PB26 | AF0 | Memory controller: Chip select
PB27 | INT, HIGH/LOW | MMC/SD detection, 1: Present
PB28 | INPUT | ?
PB29 | INT, LOW | ?
PB30 | INPUT | ?
PB31 | AF0 | Memory controller: Write enable 0
||
PC0-PC17 | AF0 | LCD controller: Data bus?
PC18-PC20 | AF0 | LCD controller: Clock & sync
PC21 | AF0 | LCD controller: ?
PC22 | OUTPUT | ?
PC23 | INPUT | LCD Enable =1
PC24-PC26 | AF0 | Memory controller: Write enable 1-3
PC27 | OUTPUT | MMC/SD power, active low
PC28-PC29 | AF0 | Memory controller: NAND RD&WR enables
PC30 | INPUT | Memory controller: NAND ready/busy?
PC31 | INPUT | JTAG(SEL=0)/UART(SEL=1) select
||
PD0-PD1 | INPUT | ?
PD2 | INT, LOW | ?
PD3 | INPUT | ?
PD4 | OUTPUT | ?
PD5-PD7 | INPUT | ?
PD8-PD13 | AF0 | MMC/SD controller
PD14 | INPUT | ?
PD15 | OUTPUT | ?
PD16 | INPUT | ?
PD17 | OUTPUT | ?
PD18-PD21 | AF0 | SSI
PD22 | INPUT | ?
PD23-PD24 | AF1 | ?
PD25-PD26 | AF1 | UART0
PD27 | AF0/OUTPUT | PWM4 output, LCD backlight
PD28 | INPUT | ?
PD29 | AF1/0 | Power button, 0: Pressed
PD30 | OUTPUT | ?
PD31 | INPUT | ?
