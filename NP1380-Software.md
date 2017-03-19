# Open source base system
Package | Progress | Comment
----|----|----
U-Boot | Planned |
kernel | Experimental | Stable version 4.10.1
busybox | Working | [Debian 1:1.22.0-9+deb8u1](https://packages.debian.org/source/jessie/busybox)

# Reverse engineering
Package | Progress | Comment
----|----|----
upgrade.bin extraction | Partially working | Able to segment sections, not yet able to extract ubifs images.
upgrade.bin creation | Partially working | Able to generate upgrade.bin by using a previously leaked program, but ubifs checksum is incorrect. Structure of upgrade.bin is known, apart from checksum algorithms.
Customise upgrade | Working | By modifying initramfs packed in the upgrade kernel.