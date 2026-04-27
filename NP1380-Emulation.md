# Build bootrom

Download source code from: \
<https://github.com/OpenNoah/nandboot/tree/bootrom_jz4740>

Build file `build/bootrom.bin`:

```shell
make clean
make
```

# Build NoahSplit tool

Download source code from: \
<https://github.com/OpenNoah/NoahSplit>

Build `mkpkg` tool:

```shell
make mkpkg
```

This tool is used to extract `upgrade.bin`.

# Create disk images

Download upgrade.bin from official website: \
<https://downloads.youxuepai.com/source/list.shtml#80&name=NP1380>

Get scripts from: \
<https://github.com/OpenNoah/tools>

## Create initial NAND image

See: `qemu/create_nand_image.sh`

```shell
#!/bin/bash -x
src=$1 #upgrade.bin
pkg=upgrade.pkg
nand=nand_image.bin
qcow2=nand_image.qcow2

# Extract data sections from upgrade.bin
[ -f $pkg ] || ./mkpkg --type=np1000 --extract $src $pkg

# Create NAND image
# Ignore errors as it does not support ubifs file system format yet
rm -f $nand
./create_nand_image.py -s $((2*1024*1024*1024)) -p 4096 -o 128 $pkg $nand

# (Optional) Write fake serial number
./write_serial.py -p 4096 -o 128 0x00201000 "QEMU $(date -Iseconds)" $nand

# (Optional) Convert NAND image to qcow2 format
qemu-img convert -f raw -O qcow2 $nand $qcow2
```

## Create SD card image

See: `qemu/create_mmc_image.sh`

Script needs to be run as root.

```shell
#!/bin/bash -ex
in=upgrade.bin
out=mmc.bin
out_qcow2=mmc.qcow2

# Create sparse image file
rm -f $out
touch $out
truncate -s 4G $out

# Create partition table
sfdisk $out <<SFDISK
label: dos
start=2048, size=8386560, type=0c
SFDISK

# Format drive
lo=$(losetup -f --show $out -o $((512*2048)))
mkfs.vfat -F 32 $lo
mkdir -p mnt
mount -t vfat $lo mnt

# Copy files to mmc
cp $in mnt/upgrade.bin

# Done, clean up
df -h mnt
umount mnt
rmdir mnt
/sbin/losetup -d $lo

# (Optional) Convert to qcow2
qemu-img convert -f raw -O qcow2 $out $out_qcow2
```

## Create qcow2 overlay files

Optionally create qcow2 overlay files, as snapshots.

```shell
qemu-img create -f qcow2 -F qcow2 -b nand_image.qcow2 nand_overlay.qcow2
qemu-img create -f qcow2 -F qcow2 -b mmc.qcow2 mmc_overlay.qcow2
```

# Build QEMU

Download source code from: \
<https://github.com/OpenNoah/qemu>

```shell
mkdir -p build
cd build
../configure --target-list=mipsel-softmmu --disable-docs --disable-plugins --enable-spice
make -j$(nproc)
```

# Keypad mapping file

Keypad is now supported. \
The `gpio-matrix-keypad` device includes a very basic config parser for mapping keyboard input to matrix keypad.

Key names can be found in [qemu/qapi/ui.json](https://github.com/OpenNoah/qemu/blob/2741c0e71aa18235883fa25d4dacf8337a66c278/qapi/ui.json#L951C12-L951C20)

Create a yaml mapping file named `keymap_noah-np1380.yaml`:

```yaml
---
# For key names, check QKeyCode_lookup in qapi-types-ui.c
keymap:
  row-0:
    col-0: "right"  # RIGHT
    col-1: "left"   # LEFT
    col-2: "f2"     # SOUND
    col-3: "equal"  # VOL+
  row-1:
    col-0: "up"     # UP
    col-1: "down"   # DOWN
    col-2: "f1"     # MENU
    col-3: "minus"  # VOL-
  row-2:
    col-0: "ret"    # ENTER
    col-1: "esc"    # ESCAPE
    col-2: "pgdn"   # PAGE DOWN
    col-3: "pgup"   # PAGE UP
  row-3:
    col-4: "f12"    # POWER
```

# Start QEMU

```shell
system_image=nand_overlay.qcow2
mmc_image=mmc_overlay.qcow2

./qemu-system-mipsel \
    -M noah_np1380 -cpu JZ4740 \
    -d guest_errors,unimp \
    -bios bootrom.bin \
    -parallel null \
    -serial mon:stdio \
    -global gpio-matrix-keypad.map-file=keymap_noah-np1380.yaml \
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
    -device sd-card,spec_version=3,drive=mmc \
```

This starts a SPICE server at port `5910`. \
SPICE is used instead of VNC for remote audio support. \
Here is an example `spice.vv` file for SPICE connection using virt-viewer (also available on Windows):
```ini
[virt-viewer]
type=spice
host=localhost
port=5910
delete-this-file=0
fullscreen=0
```

Force `PD1` to 0 in `qemu/hw/mips/noah_np1380.c` to flash firmware. \
See `FIRMWARE_UPGRADE` in that file.

# Gallery

![Screenshot 2024-07-06 175029.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20175029.png)

<details><summary>System</summary>

![Screenshot 2024-07-06 175038.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20175038.png)

![Screenshot 2024-07-06 175704.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20175704.png)

![Screenshot 2024-07-06 175732.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20175732.png)

</details>

<details><summary>Firmware update</summary>

![Screenshot 2024-07-06 013645.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20013645.png)

![Screenshot 2024-07-06 130506.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20130506.png)

![Screenshot 2024-07-06 143548.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202024-07-06%20143548.png)

</details>

<details><summary>几何画板</summary>

![Screenshot 2026-04-26 050542.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202026-04-26%20050542.png)

![Screenshot 2026-04-26 050713.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202026-04-26%20050713.png)

</details>

<details><summary>ONScripter</summary>

![Screenshot 2025-05-13 202140.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202025-05-13%20202140.png)

![Screenshot 2025-05-13 202636.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202025-05-13%20202636.png)

![Screenshot 2025-05-13 202704.png](https://opennoah.github.io/assets/NP1380/qemu/Screenshot%202025-05-13%20202704.png)

</details>

<details><summary>宠物创世纪</summary>

![Screenshot 2024-09-11 214420.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20214420.png)

![Screenshot 2024-09-11 214512.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20214512.png)

![Screenshot 2024-09-11 214703.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20214703.png)

![Screenshot 2024-09-11 214738.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20214738.png)

![Screenshot 2024-09-11 214932.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20214932.png)

![Screenshot 2024-09-11 214948.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20214948.png)

![Screenshot 2024-09-11 215109.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20215109.png)

![Screenshot 2024-09-11 215427.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20215427.png)

![Screenshot 2024-09-11 215442.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20215442.png)

![Screenshot 2024-09-11 220016.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20220016.png)

![Screenshot 2024-09-11 220124.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20220124.png)

![Screenshot 2024-09-11 220324.png](https://opennoah.github.io/assets/NP1380/qemu/宠物创世纪/Screenshot%202024-09-11%20220324.png)

</details>

### Video

[Screen Recording 2025-11-08 013458.mp4](https://opennoah.github.io/assets/NP1380/qemu/Screen%20Recording%202025-11-08%20013458.mp4)
