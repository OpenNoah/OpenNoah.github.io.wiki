NP1500-specific steps.

The `noah_np1501` machine emulates the NP1500 platform with the \
**np1501** NAND variant (Samsung K9GAG08U0M, 4 KiB pages). \
See [NP1500-Hardware](NP1500-Hardware) for the difference between the two variants.

# Create initial NAND image

Download upgrade.bin from official website: \
<https://downloads.youxuepai.com/source/list.shtml#81&name=NP1500>

The "NP1500/I新春版" (Spring Edition) upgrade packages are also listed on that page: <https://downloads.youxuepai.com/source/list.shtml#126&name=NP1500/I%E6%96%B0%E6%98%A5%E7%89%88>

Use the `SM` package for np1501 machines and `HY` for np1500 machines.

See: `qemu/create_nand_image.sh`

```shell
#!/bin/bash -x
src=$1 #upgrade.bin
pkg=upgrade.pkg
nand=nand_image.bin
qcow2=nand_image.qcow2

# Extract data sections from upgrade.bin
# (also writes segmentNN.bin files)
[ -f $pkg ] || ./mkpkg --type=np1000 --extract $src $pkg

# Create NAND image
# Ignore errors as it does not support ubifs file system format yet
rm -f $nand
./create_nand_image.py -s $((2*1024*1024*1024)) -p 4096 -o 128 $pkg $nand

# (Optional) Write fake serial number
# np1501 (SM) serials start with 1622/1701
./write_serial.py -p 4096 -o 128 0x00201000 "162200000001" $nand

# Convert NAND image to qcow2 format
qemu-img convert -f raw -O qcow2 $nand $qcow2
```

Note: the initial image only contains the NOR segments (U-Boot, serial number, kernel partition). \
The UBI rootfs volumes are erased, so a full system has to be installed first \
with the [System upgrade](#system-upgrade) procedure.

## Create qcow2 overlay files

Optionally create qcow2 overlay files, as snapshots, like this:

```shell
qemu-img create -f qcow2 -F qcow2 -b nand_image.qcow2 nand_overlay.qcow2
```

# Keypad mapping file

The matrix keypad is 6 scan lines x 8 key lines. \
See [NP1500-Hardware](NP1500-Hardware) for the physical layout.

Key names can be found in [qemu/qapi/ui.json](https://github.com/OpenNoah/qemu/blob/2741c0e71aa18235883fa25d4dacf8337a66c278/qapi/ui.json#L951C12-L951C20).

Create a yaml mapping file named `keymap_noah-np1500.yaml`:

```yaml
---
# row-N = scan line driven by the SoC, col-N = key line read by the SoC
# row-0=PD2 row-1=PD3 row-2=PD15 row-3=PD17 row-4=PD30 row-5=PD31
# col-0=PC17 col-1=PD0 col-2=PD1 col-3=PD4 col-4=PD5 col-5=PD6 col-6=PD7 col-7=PD14
keymap:
  row-0:
    col-0: "esc"       # Back (Top)
    col-1: "right"     # Right (Top) - firmware upgrade key
    col-2: "down"      # Down (Top)
    col-7: "ret"       # Enter (Top)
  row-1:
    col-0: "pgup"      # PgUp/A (Top)
    col-1: "left"      # Left (Top)
    col-2: "up"        # Up (Top)
    col-3: "w"
    col-4: "s"
    col-5: "a"
    col-6: "q"
    col-7: "pgdn"      # PgDown/B (Top)
  row-2:
    col-0: "menu"      # Menu
    col-1: "shift"     # Shift
    col-2: "f3"        # IME
    col-3: "backspace" # Del (keycap)
    col-4: "caps_lock" # Caps
    col-5: "f2"        # Sound
    col-6: "f1"        # Back - guest app Back/Close key
    col-7: "spc"       # Space
  row-3:
    col-0: "c"
    col-1: "x"
    col-2: "v"
    col-3: "m"
    col-4: "n"
    col-5: "apostrophe"
    col-6: "ret"       # Enter
    col-7: "b"
  row-4:
    col-0: "d"
    col-1: "z"
    col-2: "f"
    col-3: "j"
    col-4: "h"
    col-5: "k"
    col-6: "l"
    col-7: "g"
  row-5:
    col-0: "r"
    col-1: "e"
    col-2: "t"
    col-3: "i"
    col-4: "u"
    col-5: "o"
    col-6: "p"
    col-7: "y"
  pin-0: "f12"         # Power button
  pin-1: "f9"          # Charging not done
  pin-2: "f10"         # USB device port
  pin-3: "f11"         # SD card disconnected
```

Notes from testing with V1.2.4 firmware:

- `shift` selects the printed symbol layer (e.g. `q` + shift = `1`), \
matching the keycap printing, not upper case letters.
- `caps_lock` switches the letters to upper case in the guest console.
- There are two "Back" keys (Top row and main row) and two "Enter" \
keys; both Back keys have the same effect in the guest (the app \
Back/Close key) and both Enter keys the same effect (confirm). \
`esc` and `f1` are just the carrier QKeyCodes for the Top and \
main-row Back keys.

Some dedicated pins are connected to special functions:

Pin   | Function
------|---------
pin-0 | Power button
pin-1 | Charging not done
pin-2 | USB device port
pin-3 | SD card disconnected

In QEMU all four idle high at reset: power button released, \
charging done, USB port inserted, SD card inserted (the MSC CD \
line, PB27, is asserted together with them, so the guest always \
sees an "inserted" card even when no `-device sd-card` is attached).

# Start QEMU

```shell
system_image=nand_overlay.qcow2
mmc_image=sdcard.qcow2

./qemu-system-mipsel \
    -M noah_np1501 \
    -d guest_errors,unimp \
    -bios jz4740.bin \
    -parallel null \
    -serial mon:stdio \
    -global gpio-matrix-keypad.map-file=keymap_noah-np1500.yaml \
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

# SD card

The NP1500 reads content and upgrade files from the SD card. \
An MBR-partitioned card works for both the system upgrade and the \
guest desktop; a plain FAT32 volume (super-floppy, no MBR \
partition table) works for the system upgrade only:

- **System upgrade** (U-Boot + upgrade kernel) — both layouts work. \
U-Boot loads `uImage-upgrade` with `fatload mmc 0 ...` and finds \
the FAT32 volume either way, and the upgrade kernel's initramfs \
first tries the first partition (`/dev/mmcblk0p1`) and falls back \
to the whole `/dev/mmcblk0`:

```shell
dd if=/dev/zero of=sdcard.img bs=1M count=4096
mkfs.vfat -F 32 -n NOAH sdcard.img
mcopy -i sdcard.img <file> ::/<file>

# For QEMU: convert the card to qcow2 (see Start QEMU)
qemu-img convert -f raw -O qcow2 sdcard.img sdcard.qcow2
```

- **Guest use** (OPie file manager, 资源管理) — the desktop only \
detects cards with a real **MBR partition table**; a super-floppy \
card never appears (the kernel creates no `mmcblk0p1` and \
`Np1000_getSdSize` reports failure). Build a card with one FAT32 \
partition instead:

```shell
# 1. MBR at LBA 0: one partition, type 0x0C (FAT32/LBA), starting at
#    LBA 2048 and covering the rest of the card (8386560 sectors =
#    4096 MiB - 1 MiB). The bootable flag is not set; neither U-Boot
#    nor the guest kernel requires it. (sfdisk, from util-linux)
dd if=/dev/zero of=sdcard-mbr.img bs=1M count=4096
sfdisk sdcard-mbr.img <<EOF
2048,8386560,0x0c
EOF

# 2. FAT32 filesystem inside the partition: format a partition-sized
#    image, copy the files in, then splice it into the card at the
#    partition's first LBA. (mkfs.vfat, mcopy from mtools)
dd if=/dev/zero of=sdcard-mbr-part.img bs=512 count=8386560
mkfs.vfat -F 32 -n NOAH sdcard-mbr-part.img
mcopy -i sdcard-mbr-part.img <file> ::/<file>
dd if=sdcard-mbr-part.img of=sdcard-mbr.img bs=512 seek=2048 conv=notrunc

# 3. For QEMU: convert the card to qcow2 (see Start QEMU)
qemu-img convert -f raw -O qcow2 sdcard-mbr.img sdcard-mbr.qcow2
```

With this layout the serial console shows `mmc0: new high speed \
SDHC card` and `mmcblk0: p1`, and 资源管理 lists the card as 存储卡.

Prefer the MBR-partitioned card: it serves both the system upgrade \
and the guest desktop. The super-floppy card is invisible to the \
guest desktop.

# System upgrade

The vendor upgrade procedure writes the whole 2 GiB NAND from the SD card. \
The SD card root must contain:

- `upgrade.bin` — full image: a 2 KiB segment manifest followed by the concatenated segments
  (2 NOR segments + 6 UBI volumes)
- `uImage-upgrade` — self-contained upgrade kernel (Linux 2.6.24.3 with the upgrade
  tool built into its initramfs), i.e. the package's `uImage-mmc` segment
  (`segment03.bin` when extracted with mkpkg). It is **not** the NOR kernel:
  its built-in command line points at `ubi0:rootfs`, which is why the `setenv`
  below is needed.

On QEMU the key-triggered upgrade mode does not reliably engage: with both the \
**Right (Top)** and **Menu** keys forced low (`FIRMWARE_UPGRADE=1` in \
`qemu/hw/mips/noah_np1501.c`) U-Boot 1.1.6 still reports \
`no menu keypad and right keypad is on!` and proceeds with the normal boot. \
The reliable path — which also works on real hardware over the UART console — \
is to stop the 1-second U-Boot autoboot countdown with any key and type the \
upgrade boot sequence at the `NP1501 #` prompt:

```
NP1501 # setenv bootargs mem=64M console=ttyS0,115200n8 ip=off root=/dev/ram0 rw rdinit=/sbin/init
NP1501 # mmcinit
NP1501 # fatload mmc 0 0x80600000 uImage-upgrade
NP1501 # bootm
```

The `setenv bootargs` overrides the kernel's built-in default command line \
so the upgrade kernel boots from its built-in initramfs instead of the \
(empty) UBI volume.

The upgrade kernel then writes each segment to its target: \
the NOR regions and the UBI volumes, using `ubiupdatevol-all` for each volume. \
Its console output asks for confirmation twice (answer `y`): \
`flash upgrade.bin ...` and `skip rootfs rebuilding ...`. \
The MTD layout seen from the upgrade kernel:

```
Creating 4 MTD partitions on "NAND 2GiB 3,3V 8-bit":
0x00000000-0x00200000 : "NOAH U-boot partition 0"
0x00200000-0x00400000 : "NOAH Serial partition 1"
0x00400000-0x00800000 : "NOAH Kernel partition 2"
0x00800000-0x80000000 : "NOAH ROOT FS partition 3"
```

When done, the serial console prints:

```
 upgrade end
```

Then `reboot -f` from the idle upgrade shell prompt; U-Boot boots the \
freshly installed kernel and rootfs. (On QEMU the guest reboot does not \
complete a cold reset — the JZ4740 reset path is not fully emulated — \
so restart the emulator instead.)

Verified with the 新春版 (Spring Edition) package \
`V1.4.0-20101102SM` for np1501: after the flash, a cold boot \
reaches the OPie desktop and the 产品信息 app reports \
程序版本/数据版本 `V1.4.0-20101102SM`.

On QEMU the whole exchange can be automated with a small socket client on \
`-serial tcp:127.0.0.1:4321,server,nowait`: wait for \
`Hit any key to stop autoboot`, send a key, wait for the `NP1501 #` prompt, \
type the commands above, answer the upgrade tool's questions, then send \
`reboot -f`.

# Gallery

Screenshots from a QEMU session with V1.2.4 firmware:

Desktop:

[![qemu-desktop.png](https://opennoah.github.io/assets/NP1500/qemu-desktop.png)](https://opennoah.github.io/assets/NP1500/qemu-desktop.png)

Virtual terminal:

[![qemu-terminal.png](https://opennoah.github.io/assets/NP1500/qemu-terminal.png)](https://opennoah.github.io/assets/NP1500/qemu-terminal.png)

Paint app (Noah Painter):

[![qemu-paint.png](https://opennoah.github.io/assets/NP1500/qemu-paint.png)](https://opennoah.github.io/assets/NP1500/qemu-paint.png)

C IDE with the on-screen keyboard (symbol layer):

[![qemu-ide-keyboard.png](https://opennoah.github.io/assets/NP1500/qemu-ide-keyboard.png)](https://opennoah.github.io/assets/NP1500/qemu-ide-keyboard.png)

System upgrade tool:

[![qemu-upgrade.png](https://opennoah.github.io/assets/NP1500/qemu-upgrade.png)](https://opennoah.github.io/assets/NP1500/qemu-upgrade.png)

File manager (资源管理) with an MBR-partitioned SD card attached \
(存储卡 = the SD card; a super-floppy card never shows up here):

[![qemu-sdcard.png](https://opennoah.github.io/assets/NP1500/qemu-sdcard.png)](https://opennoah.github.io/assets/NP1500/qemu-sdcard.png)

Screenshots from a QEMU session with the Spring Edition V1.4.0 firmware:

Boot animation:

[![qemu-desktop-xinchun.png](https://opennoah.github.io/assets/NP1500/qemu-desktop-xinchun.png)](https://opennoah.github.io/assets/NP1500/qemu-desktop-xinchun.png)

Desktop (subject apps):

[![qemu-desktop-v140.png](https://opennoah.github.io/assets/NP1500/qemu-desktop-v140.png)](https://opennoah.github.io/assets/NP1500/qemu-desktop-v140.png)

Product info (产品信息):

[![qemu-product-info.png](https://opennoah.github.io/assets/NP1500/qemu-product-info.png)](https://opennoah.github.io/assets/NP1500/qemu-product-info.png)
