# Building a static qemu for Windows with MSYS2

This builds a self-contained `qemu-system-mipsel.exe` on Windows itself
(using the MSYS2 UCRT64 toolchain) that links everything in statically:
the running exe imports only Windows system DLLs (KERNEL32, USER32, ...),
so no MSYS2 install or PATH entry is needed at run time.

Verified with QEMU 11 (OpenNoah fork, see [QEMU Emulation](QEMU-Emulation)),
MSYS2 UCRT64 with GCC 16.2, meson 1.12, ninja 1.13, Python 3.14.
Commands are hints and must be adapted to your local environment.

## Install the toolchain

In the MSYS2 **UCRT64** shell:

```shell
pacman -S base-devel git python \
    mingw-w64-ucrt-x86_64-gcc \
    mingw-w64-ucrt-x86_64-meson \
    mingw-w64-ucrt-x86_64-ninja \
    mingw-w64-ucrt-x86_64-pkgconf \
    mingw-w64-ucrt-x86_64-glib2 \
    mingw-w64-ucrt-x86_64-pixman \
    mingw-w64-ucrt-x86_64-zlib \
    mingw-w64-ucrt-x86_64-libssh \
    mingw-w64-ucrt-x86_64-lzo2 \
    mingw-w64-ucrt-x86_64-bzip2 \
    mingw-w64-ucrt-x86_64-zstd \
    mingw-w64-ucrt-x86_64-libusb \
    mingw-w64-ucrt-x86_64-libepoxy \
    mingw-w64-ucrt-x86_64-spice-protocol
```

The ucrt64 packages above ship full static archives (`libfoo.a`) as well
as the DLLs, which is what `--static` picks up. The `spice` package
itself is NOT needed: it is a DLL-only build of spice-server, and the
static exe gets its own static spice-server built from source below.

One caveat: make sure the `gtk-vnc` package is NOT installed. It provides
`gvnc-1.0.pc` (DLL-only libgvnc), which makes meson try to build the
optional `vnc-display-test` qtest that then fails to link in a static
build (no static libgvnc exists). The main qemu exe is not affected —
it is linked before that target — but the build ends with a failure.
If `gtk-vnc` is installed and not needed, remove it together with
`virt-viewer`, which depends on it:

```shell
pacman -R --noconfirm mingw-w64-ucrt-x86_64-virt-viewer \
    mingw-w64-ucrt-x86_64-gtk-vnc
```

## Build spice-server (static)

Download
[spice-server 0.16.0](https://www.spice-space.org/download/releases/spice-server/spice-0.16.0.tar.bz2)
and build it as a static library into a scratch prefix:

```shell
export PKG_CONFIG_PATH=<msys2>/ucrt64/lib/pkgconfig

# glib and gobject gate their export attributes on SEPARATE static
# macros; with only one defined the archive ends up referencing
# __imp_* import symbols that no static .a provides
export CFLAGS="-DGLIB_STATIC_COMPILATION -DGOBJECT_STATIC_COMPILATION"
export CXXFLAGS="$CFLAGS"

tar xjf spice-0.16.0.tar.bz2
cd spice-0.16.0
meson setup build \
    --buildtype=release \
    -Ddefault_library=static \
    -Dgstreamer=no -Dlz4=false -Dsasl=false -Dmanual=false -Dtests=false \
    -Dsmartcard=disabled \
    --prefix=<prefix>/spice-static
ninja -C build
ninja -C build install
```

## Build qemu

```shell
export PKG_CONFIG_PATH=<prefix>/spice-static/lib/pkgconfig

# libssh headers use __declspec(dllimport) unless LIBSSH_STATIC is
# defined; without it the objects reference __imp_ssh_* which the
# static libssh.a does not provide
export CFLAGS="-DLIBSSH_STATIC"
# spice-server is C++; its static archive needs the C++ runtime at
# final link
export LDFLAGS="-lstdc++"

cd <qemu-source>
mkdir build && cd build
../configure \
    --target-list=mipsel-softmmu \
    --static \
    -Dvnc=enabled \
    -Dvnc_sasl=disabled \
    -Dspice=enabled \
    -Dgtk=disabled \
    -Dsmartcard=disabled \
    -Dusb_redir=disabled \
    -Dgnutls=disabled \
    -Ddebug=false \
    -Dstrip=true \
    -Dwerror=false \
    -Db_pie=false \
    -Ddocs=disabled
ninja
```

VNC SASL is disabled because MSYS2's `cyrus-sasl` package ships no static
`libsasl2.a` (import library only); it is the one disabled feature that
has no static counterpart. The rest (gtk, smartcard, usb_redir, gnutls)
are not needed for local NP1500 use and are dropped to keep the static
dependency tree small — MSYS2 does provide static gnutls if TLS is ever
wanted.

## Install runtime data

QEMU's VNC server loads its keymap at run time from
`<exedir>/share/keymaps/<lang>` and **refuses to start the VNC server**
if the file is missing (the whole emulator exits at startup when `-vnc`
is given). Meson does not create that directory in the build tree:

```shell
# in the build dir, next to qemu-system-mipsel.exe
mkdir -p share/keymaps
cp ../pc-bios/keymaps/en-us share/keymaps/
```

Copy only the language(s) you pass to `-k`; 28 KB each.

## Verify

```shell
objdump -p qemu-system-mipsel.exe | grep 'DLL Name'
# expect only Windows system DLLs: KERNEL32, USER32, GDI32, ADVAPI32,
# WS2_32, WLDAP32, IPHLPAPI, bcrypt, CRYPT32, Secur32, ole32, OLEAUT32,
# SETUPAPI, SHELL32, IMM32, VERSION, WINMM and api-ms-win-* shims.
# No msys64/lib*.dll entries.

# run with no MSYS2 on PATH at all
env PATH="/c/Windows/System32:/c/Windows" ./qemu-system-mipsel.exe -version
```

The deliverable is the exe (about 43 MB) plus the 28 KB keymap file;
`qemu-img.exe` is built as well.

## Feature trade-offs

| kept | disabled |
|---|---|
| SPICE 0.16.0 (statically linked) | gnutls/TLS |
| VNC (no SASL auth) | VNC SASL |
| libssh 0.12 (SSH/SCP drives) | GTK UI |
| libusb (USB passthrough) | smartcard |
| lzo / bzip2 / zstd / zlib compression | USB redirection (`usb_redir`) |

For cross compiling from Linux instead, see
[Cross-compiling qemu for mingw-w64](QEMU-Windows-Cross).
