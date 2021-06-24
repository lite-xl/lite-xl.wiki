# Building Lite XL with MinGW-w64 on Archlinux

> This method is also tested on WSL2 with [ArchWSL](https://github.com/yuk7/ArchWSL).

## Install cross-compiler
```sh
pacman -S mingw-w64-gcc
```

## Install dependencies

```sh
# mingw-w64-freetype2 comes with harfbuzz, which have a bunch of deps that eventually led to wine. What?
yay -S mingw-w64-{meson,pcre2,sdl2,freetype2-bootstrap}
```

## Meson build config

Replace [line 13 of `meson.build`](https://github.com/lite-xl/lite-xl/blob/88704c6ecbdf5b5b4c1e3e727457ecfc5594c8c8/meson.build#L13) with:
```diff
-sdl_dep = dependency('sdl2', method: 'config-tool')
+sdl_dep = dependency('sdl2', method: 'pkg-config')
```

## Generating cross file 

```sh
meson-cross-file-generator --arch x86_64-w64-mingw32 --output-file x86_64-win.ini --need-exe-wrapper
```

## Build

```sh
meson setup buildmingw --cross-file x86_64-win.ini
# or alternatively: ninja -C buildmingw
meson compile -C buildmingw
```
