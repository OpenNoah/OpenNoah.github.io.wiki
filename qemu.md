# QEMU Noah device emulation

Supported boards: \
NP1380

Here using NP1380 as an example:

## Build bootrom

Download source code from: \
<https://github.com/OpenNoah/nandboot/tree/bootrom_jz4740>

Build file `build/bootrom.bin`:

```shell
make clean
make
```

## Create initial NAND image

Download upgrade.bin from official website: \
<https://downloads.youxuepai.com/source/list.shtml#80&name=NP1380>

Get scripts from: \
<https://github.com/OpenNoah/NoahSplit> \
See: `scripts/upgrade_to_nand_dump.sh`

### Build mkpkg tool

```shell
make mkpkg
```

### Extract data sections from upgrade.bin

```shell
./mkpkg --type=np1000 --extract upgrade.bin upgrade.pkg
```

### Create NAND image

```shell
./scripts/create_nand_dump.py -s 2147483648 -p 4096 -o 128 upgrade.pkg nand.bin
```

### (Optional) Convert NAND image to qcow2 format

```shell
qemu-img convert -f raw -O qcow2 nand.bin nand.qcow2
```

## Create SD card image

TODO

## Build QEMU

Download source code from: \
<https://github.com/OpenNoah/qemu>

```shell
./configure --target-list=mipsel-softmmu,mipsel-linux-user --disable-docs
make -j8
```

## Start QEMU

```shell
./qemu-system-mipsel \
    -M noah_np1380 -cpu JZ4740 \
    -d guest_errors,unimp -S \
    -bios bootrom.bin \
    -parallel null \
    -serial vc \
    -monitor vc \
    -blockdev driver=file,node-name=nand_base,filename=nand.qcow2 \
    -blockdev qcow2,node-name=nand,file=nand_base \
    -device ingenic-emc-nand,drive=nand,nand-id=ecd514b674,cs=1,page-size=4096,oob-size=128 \
    -global ingenic-emc-sdram.bank0-size=0x04000000 \
    -display vnc=:10
```

This starts a VNC server at port `5910`.

Connect to VNC server, run `c` command in QEMU console to start booting. \
(WIP) Press right arrow key within 1 second to start firmware flashing process.

## VirtualNOAH project (deprecated)

See: \
<https://github.com/OpenNoah/virtualnoah>
