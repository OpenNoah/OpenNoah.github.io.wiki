[Cross debootstrap](https://wiki.debian.org/EmDebian/CrossDebootstrap#QEMU.2Fdebootstrap_approach):
```
# Create rootfs image of size 1GiB
dd if=/dev/null of=rootfs_debian.img bs=4M seek=256
# Format rootfs image to ext4
mkfs.ext4 -F rootfs_debian.img
# Mount rootfs image
mkdir rootfs_debian
mount -t ext4 rootfs_debian.img rootfs_debian
# Create base system
qemu-debootstrap --arch mipsel stretch rootfs_debian http://deb.debian.org/debian/
```
