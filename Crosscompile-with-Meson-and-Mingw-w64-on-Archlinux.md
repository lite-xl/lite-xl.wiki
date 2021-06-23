# Building Lite XL with MinGW-w64 on Archlinux

## Install dependencies

```sh
yay -S mingw-w64-meson mingw-w64-pcre2 mingw-w64-sdl2
```

## Meson build config

replace line 13 of `meson.build` with

```meson
sdl_dep = dependency('sdl2', method: 'pkg-config')
```

## Meson crosscompile ini configuration

```sh
meson-cross-file-generator --arch x86_64-w64-mingw32 --output-file x86_64.ini --need-exe-wrapper
```

## Build

```sh
meson setup buildmingw --cross-file x86_64.ini
meson compile -C buildmingw
```
