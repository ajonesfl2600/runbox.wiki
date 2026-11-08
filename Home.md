# runbox

runbox is a small popup for running one shell command on Linux. You press a hotkey, type or paste a command, and press Enter. It runs in a real terminal inside the popup.

That last part matters. `sudo` can ask for your password. `apt` can ask `[Y/n]`. Colors, progress bars and Ctrl+C all work, because it's a real terminal and not a text box.

runbox is built with GTK4 and VTE. It has no title bar, just a thin colored border. On Cinnamon (X11) it's meant to sit on Super+R.

## Who it's for

**People at a Linux desktop.** You want to run one command without opening a terminal, finding a tab and closing it again. Press Super+R, run it, press Esc.

**People who use AI agents or scripts.** An agent can put a command in your popup with `runbox --request "<cmd>"`. Nothing runs until you press Enter. You can edit the command first, or press Esc to say no. The agent gets the output and the exit code back.

```
runbox --request "sudo apt update"
```

Think of it like a waiter handing you the bill. They bring it to the table. You read it, and you decide whether to sign.

## Quick facts

| Item | Value |
|---|---|
| Platform | Linux desktop. Tested on Cinnamon with X11. Wayland is untested. |
| Toolkit | GTK 4.18+ and VTE 0.80+ (Debian 13 has both) |
| Language | Rust, version pinned in `rust-toolchain.toml` (1.99.1) |
| App ID | `io.github.ajonesfl2600.runbox` |
| Installs to | `~/.local/bin/runbox` (no sudo) |
| Request exit codes | command's own code, or `125` declined, `75` busy, `2` bad arguments |

## Pages

- [[Installation]]: build it, install it, bind the hotkey, remove it.
- [[Using runbox]]: keys, the status line and what `[exit N]` means.
- [[Agent Integration]]: the full `--request` contract, with examples and the security notes.
- [[Troubleshooting]]: common problems and fixes.
- [[Development and Testing]]: tests, CI and how to send a change.
- [[FAQ]]

Source code: https://github.com/ajonesfl2600/runbox
