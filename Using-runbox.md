# Using runbox

Press your hotkey (Super+R if you followed [[Installation]]). The popup opens with the cursor in the command line. Type or paste a command and press Enter.

The output shows in the terminal below. When the command is running, your keys go to the terminal, so you can answer its prompts. When it ends, the cursor jumps back to the command line with the old command selected. Type to replace it, or press Enter to run it again.

## Keys

| Key | When | What it does |
|---|---|---|
| Enter | idle | Run the command |
| Ctrl+Enter | idle | Run the command |
| Alt+R | idle | Run the command |
| Click **Run** | idle | Run the command |
| Any key | running | Goes to the command, so you can answer `[Y/n]` or type a password |
| Ctrl+C | running | Interrupt the command |
| Esc | idle | Close the window |
| Esc | running | Goes to the command (so `less` and `vim` still work). It does not close. |
| Ctrl+Q or Ctrl+W | idle | Close the window |
| Ctrl+Q or Ctrl+W | running | First press warns you. A second press within 3 seconds kills the command and closes. |
| Ctrl+Shift+C | any time | Copy the selected output |
| Ctrl+Shift+V | running | Paste into the running command |

Killing on close sends a hangup signal (SIGHUP) to the command's whole process group.

## How a command runs

runbox runs your command through your login shell:

```
$SHELL -lc '<your command>'
```

If `$SHELL` isn't set, it uses `/bin/bash`. The `-l` means you get the same PATH and profile as a new terminal tab.

A few more details:

- It starts in your home folder.
- It sets `TERM=xterm-256color` and `COLORTERM=truecolor`.
- The terminal keeps 10,000 lines of scrollback.
- You can paste a script with more than one line. It all goes to the shell as one command.

## One window only

There's only ever one runbox. If it's already open and you press the hotkey again, you get the same window back. No second copy starts.

## The status line

The line at the bottom tells you what state runbox is in.

| Color | Text | Meaning |
|---|---|---|
| Dim | `Enter / Alt+R run · Esc close · ...` | Idle, waiting for a command |
| Dim | `Running: <command> (Ctrl+C interrupt · Ctrl+W twice kill)` | A command is running |
| Dim | `exit 0 · Enter / Alt+R run ...` | The last command worked |
| Red | `exit N · ...` or `killed by signal N · ...` | The last command failed or was killed |
| Red | `Command still running. Press Ctrl+W again within 3 s to kill it and close.` | You pressed Ctrl+W or Ctrl+Q once while it was running |
| Red | `could not start: <error>` | The shell couldn't be started |
| Yellow, bold | `Requested command: check it (edit if needed), Enter to run · Esc to decline` | A program asked you to run this command. See [[Agent Integration]]. |

## What the terminal shows

Each run starts with a cyan line showing the command:

```
$ sudo apt update
```

Each run ends with a result line:

| Line | Color | Meaning |
|---|---|---|
| `[exit 0]` | green | The command worked |
| `[exit N]` | red | The command ended with exit code N (not 0) |
| `[killed by signal N]` | red | The command was stopped by a signal. Ctrl+C is signal 2. |

Old runs stay above the new ones, so you can scroll back.
