# Installation

You build runbox from source, then run `install.sh`. It installs for your user only and needs no sudo.

## 1. Install the build packages

runbox needs GTK 4.18 or newer and VTE 0.80 or newer. Debian 13 (trixie) has both. On Debian 13:

```
sudo apt install libgtk-4-dev libvte-2.91-gtk4-dev pkg-config
```

The project's CI also installs `librsvg2-common`. That's the piece that lets GTK draw SVG images, like the app icon. If your icon shows up blank, install it.

Older distros won't build it. See [[Troubleshooting]].

## 2. Get Rust

The Rust version is pinned in `rust-toolchain.toml`:

```toml
[toolchain]
channel = "1.99.1"
profile = "minimal"
components = ["clippy", "rustfmt"]
```

If you use `rustup`, it reads this file and fetches the right version on the first `cargo` command. You don't have to pick a version yourself.

## 3. Build

```
git clone https://github.com/ajonesfl2600/runbox
cd runbox
cargo build --release
```

The binary lands at `target/release/runbox`.

## 4. Install

```
./install.sh
```

It prints `installed runbox to <path>` when it's done. It's safe to run again. A rerun just copies the files over the old ones.

### What it installs

`DATA` below means `$XDG_DATA_HOME` if you set it, or `~/.local/share` if you didn't.

| File | Installed to |
|---|---|
| The binary | `~/.local/bin/runbox` |
| The icon | `DATA/icons/hicolor/scalable/apps/io.github.ajonesfl2600.runbox.svg` |
| The menu entry | `DATA/applications/io.github.ajonesfl2600.runbox.desktop` |

After copying, it refreshes the icon cache (`gtk-update-icon-cache`) and the menu database (`update-desktop-database`). It only does that if those tools are on your system. If they fail, the install still counts as done.

The menu entry gets one change on the way in. Its `Exec=` line points at the full path of the installed binary, like `Exec="/home/you/.local/bin/runbox"`. So the menu works even if `~/.local/bin` isn't on your session's PATH.

### Installing a binary from somewhere else

Pass the path as the first argument:

```
./install.sh ../build/runbox
```

A relative path is read from the folder you're in when you run the command. It's not read from the repo folder.

### When it fails

| Message | Exit code | Meaning |
|---|---|---|
| `no binary at <path> (run: cargo build --release)` | 1 | No runnable file at that path. Nothing is installed. |
| `HOME has a newline in it; can't write a .desktop file` | 1 | Your home path can't go in a menu entry. |
| `data/io.github.ajonesfl2600.runbox.desktop has no Exec= line` | 1 | The repo's menu file is broken. |

## 5. Bind the hotkey

### Cinnamon

Cinnamon keeps custom shortcuts in `gsettings`. Each one has a name, a command and a key. A list called `custom-list` says which ones are active.

Order matters here. **Set the name, command and key first. Add the entry to `custom-list` last.** Cinnamon only reloads its shortcuts when that list changes. If you add it to the list first, Cinnamon may read the shortcut before it's filled in. It won't notice the later changes, and Super+R does nothing.

First, see which names are taken:

```
gsettings get org.cinnamon.desktop.keybindings custom-list
```

Pick a name that isn't in that list. This example uses `custom5`.

```
P=org.cinnamon.desktop.keybindings.custom-keybinding:/org/cinnamon/desktop/keybindings/custom-keybindings/custom5/
gsettings set $P name 'Runbox'
gsettings set $P command "$HOME/.local/bin/runbox"
gsettings set $P binding "['<Super>r']"
```

Last, set the list to the old entries plus the new one. If the list was `['custom0', 'custom1']`, run:

```
gsettings set org.cinnamon.desktop.keybindings custom-list "['custom0', 'custom1', 'custom5']"
```

Keep every old entry. Leaving one out turns that shortcut off.

### Other desktops

Open your desktop's keyboard settings and add a custom shortcut. Point it at the full path `~/.local/bin/runbox` (spelled out, like `/home/you/.local/bin/runbox`) and give it any key you like.

runbox is tested on X11. It hasn't been tested on Wayland.

## Uninstall

These are the files `install.sh` writes. Remove them, then refresh the caches.

```
DATA=${XDG_DATA_HOME:-$HOME/.local/share}
rm -f "$HOME/.local/bin/runbox"
rm -f "$DATA/icons/hicolor/scalable/apps/io.github.ajonesfl2600.runbox.svg"
rm -f "$DATA/applications/io.github.ajonesfl2600.runbox.desktop"
gtk-update-icon-cache --force --ignore-theme-index --quiet "$DATA/icons/hicolor"
update-desktop-database --quiet "$DATA/applications"
```

The last two lines are optional. Skip any tool you don't have.

If you set up the Cinnamon shortcut, take its name out of `custom-list` first, then clear its settings:

```
gsettings reset-recursively org.cinnamon.desktop.keybindings.custom-keybinding:/org/cinnamon/desktop/keybindings/custom-keybindings/custom5/
```

Use your own name in place of `custom5`.
