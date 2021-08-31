Lite XL is written in Lua - running on a custom rendering engine. We try to minimize dependencies. As such, some features that may seem common or easy to implement might be missing. 

This is a non-exhaustive list of those aforementioned features.

### Hardware accelerated rendering
In [this discussion](https://github.com/lite-xl/lite-xl/discussions/450), franko expressed that he wouldn't want to touch OpenGL for the time being. None of the contributors has significant experience in this. 

Not only that, hardware acceleration is hard to get right. In the same discussion, I brought up my own NanoVG fork which uses OpenGL naively. The performance improvement at best was 50% (with a good driver) and at worst was -200% (with terrible driver). These numbers are just guesses, but they show you how different the results can be with different drivers. Instead of investing time in GPU rendering, we decided to invest time in optimizing the software renderer and the Lua code instead. 

---

### System fonts
This would require linking fontconfig on Linux and GDI on Windows. We're here for Lite XL, not Heavy XXL. Currently, we have the [fontconfig plugin](https://github.com/lite-xl/lite-plugins/blob/master/plugins/fontconfig.lua). Fontconfig is installable on Windows via [Windows builds](https://github.com/takase1121/mingw-w64-fontconfig) or MacPorts on MacOS. This made it cross platform to a certain degree. In the future API may be added to read metadata off fonts and we can write fontconfig alternative in Lua (though I strongly recommend using fontconfig).

---

### Opening UNC paths (network drives, opening WSL2 files from lite on Windows)
The path handling part of Lite XL only deals with POSIX and Windows paths. UNC paths are not supported. We also don't know how Lite XL will behave in these situations.

---

### Inter-window communication
This is by far the hardest to achieve without a widget toolkit (Qt, GTK). On Wayland, inter-window communication are handled by the widget toolkit themselves. Without linking to Qt or GTK, it wouldn't be possible. An alternative approach is to create our own IPC mechanism, but that is way out of our scope.
