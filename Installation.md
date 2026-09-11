# Compile from source

First of course clone the repo:
```
git clone https://github.com/felixfung/skippy-xd.git
cd skippy-xd
```

## Build dependencies

Build tools:
```
pkg-config
make
meson+ninja
```

Prior to compilation, these static libraries are required at compile time:
```
libX11
libxft
libxrender
libxcomposite
libxdamage
libxfixes
libxext
```

In addition, these static libraries are optional at compile time:
```
libgif
libpng
libjpeg
libxinerama
libchipmunk
```

## make

Use `make` to build relevant files.
```
make
```

All optional library dependencies are assumed to be compiled by default. To disable compiling with optional dependency, enable these parameters:
```
CFG_NO_PNG
CFG_NO_JPEG
CFG_NO_GIF
CFG_NO_XINERAMA
CFG_NO_CHIPMUNK
```

For example,
```
make CFG_NO_PNG=1 CFG_NO_JPEG=1 CFG_NO_GIF=1 CFG_NO_XINERAMA=1 CFG_NO_CHIPMUNK=1
```

Optionally run make install to install relevant files
```
make install
```

## meson

Use `meson` to build relevant files.
```
meson setup build
```

All optional library dependencies are assumed to be compiled by default. To disable compiling with optional dependencies, use these parameters:
```
meson setup build -Dskippy_gif=disabled -Dskippy_jpeg=disabled -Dskippy_png=disabled -Dskippy_xinerama=disabled -Dskippy_chipmunk=disabled
```

Alternatively run this to automatically detect whether optional library dependencies are installed in the system, and compile accordingly:
```
meson setup build -Dskippy_gif=auto -Dskippy_jpeg=auto -Dskippy_png=auto -Dskippy_xinerama=auto -Dskippy_chipmunk=auto
```

Compile with
```
meson compile -C build
```

Optionally run this command to install relevant files
```
meson install -C build
```

## Check

Run this to verify compiled dependency
```
skippy-xd --help
```

Example relevant output:
```
GIF support: Yes
  Compiled with giflib 6.1.3.

JPEG support: Yes
  Compiled with libjpeg-turbo 3.1.4.1.
  JPEG API compatibility level: 80.

PNG support: Yes
  Compiled with libpng 1.6.58.
  Compiled with zlib 1.3.2.

Multi-monitor support: Yes
  Compiled with xinerama.

Cosmos support: Yes
  Compiled with chipmunk2d 7.0.3.
```

# Install from your distro/favourite package manager

See https://github.com/felixfung/skippy-xd/wiki/Adoption#distro-adoption or check your favoured distro to check for availability and installation procedure. Better yet, share the good news of skippy-xd, and become the packager!

# Environment specific setup

See https://github.com/felixfung/skippy-xd/wiki/Adoption#compatible-desktop-environmentswindow-managers for configurations specific to your environment.
