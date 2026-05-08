NP7000-specific steps.

# Create system image

Download `NP7000(INAND V3.2).*` from `NP7000TF卡修复升级程序V3.2.rar` from official website: \
<https://downloads.youxuepai.com/source/list.shtml#107&name=NP7000>

```shell
#!/bin/bash -ex
in="NP7000(INAND V3.2).idx"
# Create NP7000 system image
./dump_mop_image.py -s $((4*1024*1024*1024)) "$in" .
# (Optional) Convert NAND image to qcow2 format
qemu-img convert -f raw -O qcow2 image.bin image.qcow2
```

## Create qcow2 overlay files

Optionally create qcow2 overlay files, as snapshots, like this:

```shell
qemu-img create -f qcow2 -F qcow2 -b image.qcow2 image_overlay.qcow2
```

# Keyboard mapping file

The `gpio-matrix-keypad` device includes a very basic config parser for mapping keyboard input to device matrix keyboard.

Key names can be found in [qemu/qapi/ui.json](https://github.com/OpenNoah/qemu/blob/2741c0e71aa18235883fa25d4dacf8337a66c278/qapi/ui.json#L951C12-L951C20), \
Or use `--trace gpio_matrix_keypad_event` QEMU trace log option to see key events.

Create a yaml mapping file named `keymap.yaml`:

```yaml
---
keymap:
  pin-0: "home"   # HOME
  pin-1: "pgup"   # VOL+
  pin-2: "pgdn"   # VOL-

  pin-26: "1"     # charing not done
  pin-27: "2"     # charger not connected
  pin-28: "3"     # USB connected
  pin-29: "4"     # Headphone connected
  pin-30: "5"     # MSC1 disconnected
  pin-31: "6"     # BOOT_SEL1: 0: MSC0, 1: NAND
```

# Start QEMU

```shell
system_image=image_overlay.qcow2
mmc_image=mmc_overlay.qcow2

./qemu-system-mipsel \
    -M noah_np7000 -cpu JZ4755 \
    -d guest_errors,unimp \
    -bios jz4750.bin \
    -parallel null \
    -serial none \
    -serial tcp:localhost:7646 \
    -global gpio-matrix-keypad.map-file=keymap.yaml \
    -spice port=5910,disable-ticketing=on \
    -display none \
    -audio spice \
    \
    -blockdev driver=file,node-name=mmc0_qcow2,filename=$system_image \
    -blockdev qcow2,node-name=mmc0,file=mmc0_qcow2 \
    -device sd-card,spec_version=3,drive=mmc0,bus=sd-bus-msc0 \
    \
    -blockdev driver=file,node-name=mmc1_qcow2,filename=$mmc_image \
    -blockdev qcow2,node-name=mmc1,file=mmc1_qcow2 \
    -device sd-card,spec_version=3,drive=mmc1,bus=sd-bus-msc1
```

Note that we are using `jz4750.bin` bootrom, although the SoC is `JZ4755`. \
The `jz4755.bin` bootrom does not support booting from `MSC0` yet.

# Gallery

TODO
