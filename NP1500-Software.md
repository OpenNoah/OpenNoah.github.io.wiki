```
                   _             _           _      _           _            _
                  ' )    )     /' `\     _--~/'   /' `\       /' `\        /' `\
                  //   /'    /'     )   ~  /'   /'     `    /'     )     /'     )
                /'/  /'    /' (___,/'    /'    (____      /'      /'   /'      /'
              /' / /'    /'            /'           )   /'      /'   /'      /'
            /'  //'    /'            /'           /'  /'      /'   /'      /'
        (,/'    (_,(,/'            /'    (_____,/'   (_____,/'    (_____,/'
```

# Boot log

Serial console capture of a normal system boot (ROM -> U-Boot ->
Linux 2.6.24.3 -> UBI rootfs -> OPie desktop), from a QEMU session
with the Spring Edition V1.4.0 firmware:

[qemu-uart-boot-v140.log](https://opennoah.github.io/assets/NP1500/qemu-uart-boot-v140.log)

The raw capture contains ANSI color codes, NUL bytes and GBK text.

# linux-new kernel

Kernel version 5.17.3

```
make ARCH=mips CROSS_COMPILE=mipsel-linux- noah_np1500_defconfig
make ARCH=mips CROSS_COMPILE=mipsel-linux- noah_np1501_defconfig	# or this
make ARCH=mips CROSS_COMPILE=mipsel-linux- uImage
```

Driver | Status
----|----
ADC | OK
Battery | ?
Touchscreen | TSLIB OK, no DMA
UART | OK
OHCI (USB host) | OK, no DMA
MUSB (USB device) | OK, no DMA
USB gadgets | g_ether: OK
MMC/SD | OK, hotplug unknown
NAND/MTD/UBI | ubi does not support MLC
Framebuffer (LCD) | OK
LCD backlight | OK
Audio | Unknown
Keypad | OK, but no shift layer
CPU power management | Unknown
cpufreqd | Not exist
