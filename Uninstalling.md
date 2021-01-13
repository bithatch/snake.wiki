There is currently no uninstaller, but the following should work in the meantime from a terminal.

```bash
rm -fr ~/path/to/where/you/installed/snake
rm -f ~/.local/share/applications/snake-razer.desktop
rm -f ~/.local/share/pixmaps/snake-razer.png
rm -f ~/.config/autostart/snake-razer.desktop
```

If you want to clear all Snake preferences, profiles etc ..

```bash
rm -fr ~/.java/.userPrefs/uk/co/bithatch/snake
```