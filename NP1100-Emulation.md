NP1100-specific steps.

The `noah_np1100` machine emulates the NP1100 platform: \
JZ4740 SoC, 64 MiB SDRAM, 1 GiB Samsung NAND with 2 KiB pages \
(`nand-id=ecd3142564`). \
See [NP1100-Hardware](NP1100-Hardware) for the MTD layout.

# Create initial NAND image

The official download page no longer lists NP1100 packages \
(the NP1100 entry in `list.shtml` has an empty download address, \
checked 2026-12). Use a saved copy of `upgrade.bin` — \
a known good one is the V3.3.74 package.

```shell
#!/bin/bash -x
src=$1 #upgrade.bin
pkg=upgrade.pkg
nand=nand_image.bin
qcow2=nand_image.qcow2

# Extract data sections from upgrade.bin
# (also writes segmentNN.bin files)
[ -f $pkg ] || ./mkpkg --type=np1000 --extract $src $pkg

# Create 1 GiB NAND image (2048-byte pages + 64-byte OOB)
rm -f $nand
./create_nand_image.py -s $((1024*1024*1024)) -p 2048 -o 64 $pkg $nand

# (Optional) Write a fake serial number
# ./write_serial.py -p 2048 -o 64 0x00201000 "QEMU $(date -Iseconds)" $nand

# Convert NAND image to qcow2 format
qemu-img convert -f raw -O qcow2 $nand $qcow2
```

## Create qcow2 overlay files

Optionally create qcow2 overlay files, as snapshots, like this:

```shell
qemu-img create -f qcow2 -F qcow2 -b nand_image.qcow2 nand_overlay.qcow2
```

# Keypad mapping file

The matrix keypad is not wired in the current board model; only the \
dedicated pins are exposed as `gpio-matrix-keypad` pins:

Pin | SoC pin | Function
---|---|---
pin-0 | PD29 | Power key, 0: pressed
pin-22 | PD22 | SD card detect, 0: inserted
pin-30 | PB30 | Right key

Key names can be found in [qemu/qapi/ui.json](https://github.com/OpenNoah/qemu/blob/2741c0e71aa18235883fa25d4dacf8337a66c278/qapi/ui.json#L951C12-L951C20).

Create a yaml mapping file named `keymap_noah-np1100.yaml`:

```yaml
---
# NP1100 keypad keymap
# The 3x4 matrix is not wired in the current board model; only the
# dedicated pins are active (hw/mips/noah_np1100.c):
#   pin-0  = PD29 POWER key, 0: pressed
#   pin-22 = PD22 SD card detect, 0: inserted
#   pin-30 = PB30 RIGHT key
keymap:
  pin-0: "f12"      # Power button
```

(pin-22 and pin-30 may be mapped to additional host keys if desired.)

# Start QEMU

```shell
system_image=nand_overlay.qcow2
mmc_image=mmc_overlay.qcow2

./qemu-system-mipsel \
    -M noah_np1100 -cpu JZ4740 \
    -d guest_errors,unimp \
    -bios jz4740.bin \
    -parallel null \
    -serial mon:stdio \
    -global gpio-matrix-keypad.map-file=keymap_noah-np1100.yaml \
    -spice port=5910,disable-ticketing=on \
    -display none \
    -audio spice \
    \
    -blockdev driver=file,node-name=nand_qcow2,filename=$system_image \
    -blockdev qcow2,node-name=nand,file=nand_qcow2 \
    -global ingenic-emc-nand.drive=nand \
    \
    -blockdev driver=file,node-name=mmc_qcow2,filename=$mmc_image \
    -blockdev qcow2,node-name=mmc,file=mmc_qcow2 \
    -device sd-card,spec_version=3,drive=mmc
```

This starts a SPICE server at port `5910`. \
SPICE is used instead of VNC for remote audio support.

Note: the machine **requires a default audio driver** — \
the AIC audio controller fails fatally at realize time when no \
backend is available (`-audiodev none` exits at startup with \
"no default audio driver available").

# SD card

A plain FAT volume (super-floppy, no MBR partition table) works \
for the system upgrade: the files go to the volume root.

For the system upgrade the card root must contain:

- `upgrade.bin` — full image: a 2 KiB segment manifest followed by the \
  9 data segments (668,988,687 bytes total in the V3.3.74 package)
- `uImage-upgrade` — the upgrade kernel, one of the `segmentNN.bin` \
  files extracted from `upgrade.bin` with mkpkg

# System upgrade

On QEMU the upgrade starts automatically at boot: start the machine \
with the card attached — no key combination and no console command \
needed, U-Boot detects the package and boots the upgrade kernel.

The upgrade kernel writes each of the 9 segments to its MTD partition \
(erase blocks -> program pages -> sum verification), printing progress \
on the serial console:

- an early package-table scan prints `pkg_sum = XXXXXXXX` for all 9 packages;
- each completed transfer prints an indented `sum = XXXXXXXX`.

When parsing the serial output, be careful to distinguish \
`pkg_sum =` (table scan) from `sum =` (transfer complete).

After the final `sum =`, the firmware enters a second upgrade pass \
(by design). Stop the emulator, then restart **without** the upgrade \
files on the card; U-Boot boots the newly installed kernel and rootfs \
and the guest reaches the OPie desktop.

Verified with the V3.3.74 package: 9 packages, 668,988,687 bytes, \
~140 s, every per-package sum verified, zero guest errors. \
After the cold boot the 产品信息 app reports \
软件版本 V3.3.74 20091014 / 数据版本 V3.3.73 20081222.

# Gallery

Screenshots from a QEMU session with the V3.3.74 firmware:

Desktop:

[![qemu-desktop.png](https://opennoah.github.io/assets/NP1100/qemu-desktop.png)](https://opennoah.github.io/assets/NP1100/qemu-desktop.png)

Product info (产品信息):

[![qemu-product-info.png](https://opennoah.github.io/assets/NP1100/qemu-product-info.png)](https://opennoah.github.io/assets/NP1100/qemu-product-info.png)

The full set of screenshots is in [NP1100-Gallery](NP1100-Gallery).
