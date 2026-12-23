# Clean desktop menu

A mod for the right-click menu of the [Tessel](https://github.com/GloriousEggroll/tessel-desktop) desktop, for use with
tessel-mods. Its options, all on at first but the last two:

- **Remove the border** around the menu.
- **Show the Open entries as a row of icons**: terminal, file manager and web browser, with their names as tooltips.
  With it on, the menu's width is an option too, normally 170 pixels.
- **Hide Cut, Copy and Move to Trash when nothing is selected.** They act on the selected icons, so they come back once
  an icon is selected.
- **Put the icon entries into one group**, Desktop Icons, that opens under the pointer.
- **Put the wallpaper, display and settings entries into one group**, Customize: Wallpaper, Display and More Settings.
- **Add Refresh**, above Cut, Copy and Paste. It makes the desktop read its folder again. Tessel notices changes by
  itself, so there is seldom something to see.
- **Menu position**: left of the pointer, centered or right of it, for the menus of the desktop and its icons. Normally
  centered, as in Tessel itself.

Needs tessel-mods 0.1.0 or newer. Tested with tessel-shell 0.1.0-25. Not made or endorsed by the Tessel project.
