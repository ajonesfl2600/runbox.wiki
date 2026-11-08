# Troubleshooting

## The hotkey does nothing

On Cinnamon, the usual cause is the order you set things in. Cinnamon only reloads custom shortcuts when `custom-list` changes. If you added the entry to the list before setting its name, command and key, Cinnamon may have read it half-empty. It won't look again until the list changes.

Fix it by changing the list again. Take the entry out, then put it back:

```
gsettings get org.cinnamon.desktop.keybindings custom-list
# set the list without your entry, then with it
```

Also check the shortcut itself:

```
P=org.cinnamon.desktop.keybindings.custom-keybinding:/org/cinnamon/desktop/keybindings/custom-keybindings/custom5/
gsettings get $P command
gsettings get $P binding
```

The command should be the full path to `~/.local/bin/runbox`. The binding should be `['<Super>r']`. Use your own name in place of `custom5`.

Next, make sure runbox starts by hand:

```
~/.local/bin/runbox
```

If that opens the popup, the problem is the shortcut. If it doesn't, check the error it prints.

## I can't see the window on a dark background

runbox has no title bar. It does have a 1px border in your theme's accent color (the color used for selected items). On a dark wallpaper it's thin, but it's there on all four sides.

If the border looks black or gray, your theme's accent color may be black or gray too.

## "busy" (exit 75)

A `runbox --request` call exits 75 when runbox can't take it right now. The stderr line says which case:

| stderr | What to do |
|---|---|
| `runbox: busy: a command is already running in runbox` | Wait for the command in the popup to finish, then retry |
| `runbox: busy: another request is already waiting in runbox` | Press Enter or Esc on the request in the popup, then retry |

See [[Agent Integration]] for the full list of exit codes.

## The build fails on an older distro

runbox needs **GTK 4.18** and **VTE 0.80** or newer. Debian 13 has them. Many older distros don't, and the build stops with an error that names `gtk4` or `vte-2.91-gtk4`.

Check what you have:

```
pkg-config --modversion gtk4 vte-2.91-gtk4
```

If either is too old, build on Debian 13 or in a Debian 13 container. The project's own CI builds in the `rust:1.99.1-trixie` image for this reason.

## The icon is missing

Run `install.sh` again. It installs the icon and then refreshes the icon cache:

```
./install.sh
```

If it's still missing, refresh the cache by hand:

```
DATA=${XDG_DATA_HOME:-$HOME/.local/share}
gtk-update-icon-cache --force --ignore-theme-index "$DATA/icons/hicolor"
```

Then check these:

- The file exists at `DATA/icons/hicolor/scalable/apps/io.github.ajonesfl2600.runbox.svg`.
- `librsvg2-common` is installed. GTK needs it to draw SVG icons.
- You logged out and back in, if your menu or panel still shows the old icon.

## A request hangs

That's normal. `runbox --request` waits until you press Enter or Esc, or close the window. Look for the popup. The status line will be yellow.

## The command can't find my files

Commands run in your home folder, not in the folder you called from. Use full paths, or start with `cd /path && ...`.
