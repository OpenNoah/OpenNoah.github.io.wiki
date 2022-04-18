```
                       ________  ____ ._______________
           ____ ______ \_____  \/_   ||   ____/\   _  \
          /    \\____ \ /  ____/ |   ||____  \ /  /_\  \
         |   |  \  |_> >       \ |   |/       \\  \_/   \
         |___|  /   __/\_______ \|___/______  / \_____  /
              \/|__|           \/           \/        \/
```

# Boot logs

[UART log](https://opennoah.github.io/assets/NP2150/boot.log)

[u-boot environment](https://opennoah.github.io/assets/NP2150/uboot.log)

# linux-new kernel

Kernel version 5.17.3

```
make ARCH=mips CROSS_COMPILE=mipsel-linux- noah_2150_defconfig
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
Express card | USB OK
USB gadgets | g_ether: OK
MMC/SD | OK, hotplug unknown
NAND/MTD/UBI | ubi does not support MLC
Framebuffer (LCD) | OK
LCD backlight | OK
Audio | Unknown
Keypad | No I2C driver yet
CPU power management | Unknown
cpufreqd | Not exist
