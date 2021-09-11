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

## Generating cross file 

```sh
meson-cross-file-generator --arch x86_64-w64-mingw32 --output-file x86_64-win.ini --need-exe-wrapper
```

## Editing cross file to pick up SDL2
```
add this line under the `[binaries]` section of the cross file:
```ini
sdl2-config = 'x86_64-w64-mingw32-sdl2-config'
```

## Build

```sh
meson setup buildmingw --cross-file x86_64-win.ini
# or alternatively: ninja -C buildmingw
meson compile -C buildmingw
```
