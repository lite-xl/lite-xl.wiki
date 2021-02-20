This was originally posted as an issue ([#11 - Configuration for plugin and color theme](https://github.com/franko/lite-xl/issues/11)) by [MarcusE1W](https://github.com/MarcusE1W)

---

Here are two sections that might be helpful for others. Not 100% sure if this is a good way of doing things. 

## Themes
Clone all themes and link them to `~/.config/lite-xl/colors`.

```
cd ~/.config/lite-xl
git clone https://github.com/rxi/lite-colors
rm -r colors
ln -s lite-colors/colors .
```

Change the theme in lite.
- open `find-command` -> `Ctrl + Shift + P`
- select: `Core: Open User Module`
- to select e.g. the `monokai.lua` Theme use this line:
  `core.reload_module("colors.monokai")`

## Plugins

Download all plugins form the lite-plugin repository

```
cd ~/.config/lite-xl
git clone https://github.com/rxi/lite-plugins
```

[Edit}
Alternative:
```
cd ~/.config/lite-xl
https://github.com/franko/lite-plugins
```

As not all plugins are required all the time, only the selected ones could be linked to the `plugins` folder.

e.g. to add the plugin `colorpreview` link the required plugin from the lite-plugins folder tot he plugins folder.

```
cd ~/.config/lite-xl/plugins
ln -s ../lite-plugins/plugins/colorpreview.lua .
```

To update all plugins
```
cd ~/.config/lite-xl/lite-plugins
git pull
```
As the plugins are linked to the `plugins` folder they update with the pull.
