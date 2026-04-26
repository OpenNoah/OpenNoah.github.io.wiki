# Overview

Hardware | Part number | Features
----|----|----
CPU | Ingenic JZ4750 [PM](https://opennoah.github.io/datasheet/JZ4750_pm.pdf) [DS](https://opennoah.github.io/datasheet/JZ4750_ds.pdf) | **384MHz** JzRISC mips32 R1 (mipsel)
SDRAM | [M12L2561616A](https://opennoah.github.io/datasheet/M12L2561616A.pdf) | **64MiB** (2x 4Banks x 4M x 16bits)
NAND | Unknown | **8GiB** emulated as MMC on MSC0 interface through controller chip
LCD | Unknown | 800x480 16-bit RGB565 mode
RTC | [PCF8563](https://opennoah.github.io/datasheet/PCF8563.pdf) | I2C address `0x51`

# Interfaces

Interface | Availability | Comment
----|----|----
UART | UART3 | ttyS3 default: 115200bps, 8n1
JTAG | ? |
Boot select | ? |

# Keypad layout

## PCB connectors

TODO

## Matrix layout

TODO

# GPIO configuration

TODO
