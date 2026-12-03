# Cross-compiling qemu for mingw-w64

Building from debian 13 (trixie).

Commands given here are just hints, must be adapted to your local environment.

## Install cross-compiler

```shell
apt install mingw-w64 mingw-w64-common
```

## Install meson build system

Meson version from debian bookworm is too old, so install newer version via pipx:

```shell
pipx install meson
# Python module 'packaging' required by glib build
# meson build picks up python executable from pipx meson install
# so install 'packaging' module into meson venv
pipx inject meson packaging
```

Then create a meson config file for mingw-w64 cross compiling, here's an example: \
`meson-x86_64-w64-mingw32.txt`

```ini
[host_machine]
system = 'windows'
cpu_family = 'x86_64'
cpu = 'x86_64'
endian = 'little'

[built-in options]
c_args = []
c_link_args = []

[binaries]
c = 'x86_64-w64-mingw32-gcc'
cpp = 'x86_64-w64-mingw32-g++'
ar = 'x86_64-w64-mingw32-ar'
ld = 'x86_64-w64-mingw32-ld'
objcopy = 'x86_64-w64-mingw32-objcopy'
strip = 'x86_64-w64-mingw32-strip'
pkg-config = 'x86_64-w64-mingw32-pkg-config'
windres = 'x86_64-w64-mingw32-windres'
```

## Install support packages

See instructions: <https://qemu.weilnetz.de/debian>

```shell
# Install repo keys
(cd /etc/apt/trusted.gpg.d && wget https://qemu.weilnetz.de/debian/weilnetz.gpg)
# Required by gettext
# Otherwise build fails with:
# cannot export iconv_ostream_create: symbol not defined
apt install mingw64-x86-64-win-iconv
# Required by qemu spice/vnc server
apt install mingw64-x86-64-pixman
```

Unfortunately some libraries from this repo is too old for supporting latest version of qemu, so build them manually:

Prepare a rootfs directory like `/home/zhiyb/build/mingw/rootfs`

### zlib

<https://zlib.net/zlib-1.3.2.tar.gz>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

mkdir -p build
cd build
CHOST=x86_64-w64-mingw32 ../configure --prefix=/home/zhiyb/build/mingw/rootfs
make -j$(nproc)
make install
```

### libffi

<https://github.com/libffi/libffi/releases/download/v3.5.2/libffi-3.5.2.tar.gz>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

mkdir -p build
cd build
../configure --host=x86_64-w64-mingw32 --prefix=/home/zhiyb/build/mingw/rootfs --disable-docs
make -j$(nproc)
make install
```

### pcre2

<https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.44/pcre2-10.44.tar.bz2>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

mkdir -p build
cd build
../configure --host=x86_64-w64-mingw32 --prefix=/home/zhiyb/build/mingw/rootfs
make
make install
```

### gettext

<https://ftp.gnu.org/pub/gnu/gettext/gettext-0.22.5.tar.gz>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

mkdir -p build
cd build
../configure --host=x86_64-w64-mingw32 --prefix=/home/zhiyb/build/mingw/rootfs
make
make install
```

### glib

<https://gitlab.gnome.org/GNOME/glib/-/archive/2.86.5/glib-2.86.5.tar.bz2>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

rmdir subprojects/gvdb
meson setup \
    --cross-file /opt/toolchains/meson-x86_64-w64-mingw32.txt \
    --prefix=/home/zhiyb/build/mingw/rootfs \
    --buildtype release --default-library static \
    build
meson compile -C build
meson install -C build
```

### libjpeg

<https://ijg.org/files/jpegsrc.v10.tar.gz>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

mkdir -p build
cd build
../configure --host=x86_64-w64-mingw32 --prefix=/home/zhiyb/build/mingw/rootfs
make
make install
```

### spice-protocol

<https://www.spice-space.org/download/releases/spice-protocol-0.14.5.tar.xz>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig

meson setup \
    --cross-file /opt/toolchains/meson-x86_64-w64-mingw32.txt \
    --prefix=/home/zhiyb/build/mingw/rootfs \
    --buildtype release --default-library static \
    build
meson compile -C build
meson install -C build
```

### openssl

<https://github.com/openssl/openssl/releases/download/openssl-4.0.0/openssl-4.0.0.tar.gz>

```shell
mkdir build
cd build
../Configure mingw64 --cross-compile-prefix=x86_64-w64-mingw32- --prefix=/home/zhiyb/build/mingw/rootfs
make -j10
make install
```

### spice-server

<https://www.spice-space.org/download/releases/spice-server/spice-0.16.0.tar.bz2>

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig:/home/zhiyb/build/mingw/rootfs/lib64/pkgconfig:/home/zhiyb/build/mingw/rootfs/share/pkgconfig

meson setup \
    --cross-file /opt/toolchains/meson-x86_64-w64-mingw32.txt \
    --prefix=/home/zhiyb/build/mingw/rootfs \
    --buildtype release --default-library static \
    -Dgstreamer=no -Dlz4=false -Dsasl=false -Dmanual=false -Dtests=false \
    build
meson compile -C build
meson install -C build
```

## Build qemu

```shell
export PKG_CONFIG_PATH=/home/zhiyb/build/mingw/rootfs/lib/pkgconfig:/home/zhiyb/build/mingw/rootfs/lib64/pkgconfig:/home/zhiyb/build/mingw/rootfs/share/pkgconfig
export CFLAGS="-I/home/zhiyb/build/mingw/rootfs/include"
export LDFLAGS="-L/home/zhiyb/build/mingw/rootfs/lib -lstdc++"

mkdir -p build
cd build
../configure --target-list=mipsel-softmmu \
    --cross-prefix=x86_64-w64-mingw32- \
    --prefix=/home/zhiyb/build/mingw/rootfs \
    --static \
    --enable-strip \
    --disable-docs \
    --disable-plugins \
    --disable-debug-info \
    --enable-vnc \
    --enable-spice
make -j$(nproc)
make install
```

Since this is a static build, to run it we only need the `qemu-system-mipsel.exe` file.
