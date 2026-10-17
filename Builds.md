You can find an overview of how to build plptools on the project [README](https://github.com/plptools/plptools/blob/main/README.md). This page attempts to provide additional platform-specific build information.

# macOS

Building for macOS can be a little awkward as Xcode ships some CLI tools, necessitating a some path manipulation to ensure the correct tools are used over Xcode's built-in versions.

## Development

Since macOS builds require quite some environment wrangling, we provide a convenience script for configuring macOS machines for development purposes that performs the `bootstrap` and `configure` steps, disables optimization, and runs `make` under `compiledb` to ensure there are updated symbols for language servers:

```sh
build-aux/configure-mac-development.sh
```

For subsequent builds, it is sufficient to call `make`:

```sh
make -j8
```

## Release

1. Bootstrap and configure the project:

   ```sh
   PATH="$(brew --prefix coreutils)/libexec/gnubin:$(brew --prefix m4)/bin:$PATH" ./bootstrap --skip-po
   CPPFLAGS="-I$(brew --prefix gettext)/include -I$(brew --prefix readline)/include" LDFLAGS="-L$(brew --prefix gettext)/lib -L$(brew --prefix readline)/lib -F/Library/Filesystems/macfuse.fs/Contents/Frameworks" ./configure
   ```

   The `-F/Library/Filesystems/macfuse.fs/Contents/Frameworks` linker flag is only required if you want to build `plpfuse` but will be safely ignored if MacFuse isn't installed.

2. Then make:

   ```sh
   make -j8
   ```


# Haiku

Building on Haiku works with some caveats. There is a small bug with RegEx that makes `./configure` crash (see https://github.com/plptools/plptools/issues/23), which can be worked around with `--with-included-regex`.

1. Install prerequisites:

   ```sh
   pkgman install libtool gnupg gettext readline_devel
   ```

2. Bootstrap and configure:

   ```sh
   ./bootstrap --skip-po
   ./configure --with-included-regex
   ```

3. Then make:

   ```sh
   make
   ```

> [!NOTE]
> - Haiku's `usb_serial` drivers do not implement RS232 hardware control lines (see https://dev.haiku-os.org/ticket/19622), so USB RS232 adapters won't work with plptools. Physical serial ports work fine.
> - `plpfuse` won't compile when `userland_fs` is installed (if it isn't installed, `plpfuse` is skipped).

# FreeBSD

- Install dependencies:

  ```sh
  sudo pkg install -y m4 libtool git gnupg pkgconf automake autoconf gettext gmake
  ```

- Build:

  ```sh
  ./bootstrap --skip-po
  LDFLAGS="-L/usr/local/lib/" ./configure
  gmake
  ```

# NetBSD

- Install dependencies:

  ```sh
  sudo pkgin -y install m4 libtool gnupg2 pkgconf autoconf automake gettext coreutils gmake git
  ```

  coreutils is required to work around `gnulib/gnulib-tool: 'join' program is buggy. Consider installing GNU coreutils.`

- Build

  ```sh
  ./bootstrap --skip-po
  LDFLAGS="-L/usr/pkg/lib -Wl,--rpath=/usr/pkg/lib" ./configure
  gmake
  ```

# OpenBSD

> [!WARNING]
> plptools on OpenBSD is not yet classed as stable.

## Packages

- m4
- libtool
- gnupg
- autoconf
- automake
- gettext-tools
- readline
- gmake (otherwise man files won't build)

## Build

```sh
./bootstrap --skip-po
CPPFLAGS="-I/usr/local/include/ereadline/" ./configure
gmake
```

## Notes

On a fresh build, you need to set `AUTOCONF_VERSION` and `AUTOMAKE_VERSION` environment variable.

```sh
export AUTOCONF_VERSION="2.72"
export AUTOMAKE_VERSION="1.18"
```
