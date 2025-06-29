---
title: Sidebar
---

Building for macOS can be a little awkward as Xcode ships some CLI tools, necessitating a some path manipulation to ensure the correct tools are used over Xcode's built-in versions.

Bootstrap and configure the project:

```shell
PATH="$(brew --prefix coreutils)/libexec/gnubin:$(brew --prefix m4)/bin:$PATH" ./bootstrap --skip-po
CPPFLAGS="-I$(brew --prefix gettext)/include -I$(brew --prefix readline)/include" LDFLAGS="-L$(brew --prefix gettext)/lib -L$(brew --prefix readline)/lib" ./configure
```

Then make:

```shell
make
```
