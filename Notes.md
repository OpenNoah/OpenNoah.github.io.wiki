[Cross debootstrap](https://wiki.debian.org/EmDebian/CrossDebootstrap#QEMU.2Fdebootstrap_approach):
```
dd if=/dev/null of=rootfs_debian.img bs=4M seek=256
mkfs.ext4 -F rootfs_debian.img
mkdir rootfs_debian
mount -t ext4 rootfs_debian.img rootfs_debian
qemu-debootstrap --arch mipsel stretch rootfs_debian http://deb.debian.org/debian/
```
