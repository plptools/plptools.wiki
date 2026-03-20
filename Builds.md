You can find an overview of how to build plptools on the project [README](https://github.com/plptools/plptools/blob/main/README.md). This page attempts to provide additional platform-specific build information.

# macOS

Building for macOS can be a little awkward as Xcode ships some CLI tools, necessitating a some path manipulation to ensure the correct tools are used over Xcode's built-in versions.

1. Bootstrap and configure the project:

   ```shell
   PATH="$(brew --prefix coreutils)/libexec/gnubin:$(brew --prefix m4)/bin:$PATH" ./bootstrap --skip-po
   CPPFLAGS="-I$(brew --prefix gettext)/include -I$(brew --prefix readline)/include" LDFLAGS="-L$(brew --prefix gettext)/lib -L$(brew --prefix readline)/lib" ./configure
   ```

2. Then make:

   ```shell
   make
   ```


# Haiku

Building on Haiku works with some caveats. There is a small bug with RegEx that makes `./configure` crash (see https://github.com/plptools/plptools/issues/23), which can be worked around with `--with-included-regex`.

1. Install prerequisites:

   ```shell
   pkgman install libtool gnupg gettext readline_devel
   ```

2. Bootstrap and configure:

   ```shell
   ./bootstrap --skip-po
   ./configure --with-included-regex
   ```

3. Then make:

   ```shell
   make
   ```

## Issues

- Haiku's `usb_serial` drivers do not implement RS232 hardware control lines (see https://dev.haiku-os.org/ticket/19622), so USB RS232 adapters won't work with plptools. Physical serial ports work fine.
- `plpfuse` won't compile when `userland_fs` is installed (if it isn't installed, `plpfuse` is skipped).
