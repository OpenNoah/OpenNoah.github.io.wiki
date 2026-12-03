# QEMU Noah device emulation

For building QEMU natively on Windows (MSYS2), check out this page: [Building a static qemu for Windows with MSYS2](QEMU-Windows-Native)

For cross compiling QEMU for Windows, check out this page: [Cross-compiling qemu for mingw-w64](QEMU-Windows-Cross)

This page describes steps common to all devices.

For device-specific steps, see:

* [NP1100](NP1100-Emulation)
* [NP1380](NP1380-Emulation)
* [NP2150](NP2150-Emulation)
* [NP2300+](NP2300+-Emulation)
* [NP6800](NP6800-Emulation)
* [NP6800+](NP6800+-Emulation)
* [NP7000](NP7000-Emulation)
* [NP7000+](NP7000+-Emulation)

# Build bootrom

Download source code from: \
<https://github.com/OpenNoah/bootrom>

Build file `zig-out/bin/*.bin`:

```shell
zig build --release=small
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
<https://downloads.youxuepai.com/source/list.shtml>

Get scripts from: \
<https://github.com/OpenNoah/tools>

## Create SD card image

To flash firmware, we need to create a SD card image with `upgrade.bin` file.

See: `qemu/create_mmc_image.sh` \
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

### Create qcow2 overlay files

Optionally create qcow2 overlay files, as snapshots, like this:

```shell
qemu-img create -f qcow2 -F qcow2 -b mmc.qcow2 mmc_overlay.qcow2
```

# Build QEMU

Download source code from: \
<https://github.com/OpenNoah/qemu>

```shell
mkdir -p build
cd build
../configure --target-list=mipsel-softmmu \
    --enable-strip \
    --disable-docs \
    --disable-plugins \
    --disable-debug-info \
    --enable-vnc \
    --enable-spice
make -j$(nproc)
```

## VirtualNOAH project (deprecated)

See: \
<https://github.com/OpenNoah/virtualnoah>
