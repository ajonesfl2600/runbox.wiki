# Agent Integration

`runbox --request "<cmd>"` lets an AI agent or a script ask you to run a command. The command shows up in your popup. It only runs when you press Enter.

You can edit it first, or press Esc to say no. The caller waits the whole time. Then it gets the output on stdout and exits with the command's exit code.

This page is the full contract. It's written so an agent can read it and use runbox correctly.

## The short version

```
runbox --request "sudo apt update"
echo "exit code: $?"
```

1. The popup opens (or comes to the front). The command is in the command line and the status line turns yellow.
2. You read it. You can change it.
3. Enter runs it. Esc declines it.
4. The caller gets the output and the exit code.

## The contract

### Command line

```
runbox --request "<command>"
```

`--request` takes exactly one argument: the whole command as one string. A missing, empty or all-space command is a bad argument. So is any extra argument.

`runbox --help` (or `-h`) prints usage and exits 0.

### Blocking

The call blocks until one of these happens:

- the command finishes,
- you press Esc to decline,
- you close the window.

There's no timeout inside runbox. It waits as long as you take. If your agent's shell tool has a time limit, give this call a long one.

If no runbox window is open, the call starts one first. It waits up to 5 seconds for the window to come up.

### stdout

On a run, stdout gets everything the run showed in the terminal, as plain text:

- The first line is `$ <command>`, which is the first line of the command that **actually ran**. If the human edited it, you see the edited version here.
- Then all the output, scrollback included.
- It stops just before the `[exit N]` line. Trailing blank space is trimmed and one newline is added.

Text typed at a hidden prompt (like a `sudo` password) is never on screen, so it's never in stdout.

stdout is empty when the command didn't run (declined, busy, bad arguments).

One edge case. The terminal holds 10,000 lines of scrollback. If a run prints more than that, its first line scrolls away and runbox can't find where the run started. After 5 seconds it gives up and sends the whole terminal contents instead. The stderr line says so.

### stderr

The last line on stderr always starts with `runbox:`.

| stderr line | When |
|---|---|
| `runbox: exit N` | The command ran and exited with code N |
| `runbox: killed by signal N` | The command was killed by signal N |
| `runbox: exit N (couldn't find the run's end; whole window sent)` | See the edge case above. The note is added after either of the first two forms. |
| `runbox: declined` | The human pressed Esc, or closed the window, before running it |
| `runbox: window closed before the command finished` | The command started, then the window was closed |
| `runbox: busy: a command is already running in runbox` | Busy |
| `runbox: busy: another request is already waiting in runbox` | Busy |
| `runbox: bad arguments: <args>` (then the usage text) | Bad arguments |
| `runbox: no session bus: ...` or `runbox: the window didn't start within 5 s` | runbox couldn't open its window |

### Exit codes

| Code | Meaning | What the caller should do |
|---|---|---|
| `0` | The command ran and worked | Read stdout |
| `1` to `255` (not listed below) | The command's own exit code | Read stdout to see what went wrong |
| `128 + N` | Killed by signal N. Ctrl+C gives `130`. | The human stopped it. Don't retry on your own. |
| `125` | Declined, the window closed before the command finished, or the window couldn't start | Treat it as "the human said no" |
| `75` | Busy. Another request is waiting, or a command is running. | Retry later |
| `2` | Bad arguments | Fix the call |

These codes can clash with a command's own exit code. A command that exits 2, 75 or 125 by itself looks the same as runbox's own code. Use the stderr line to tell them apart. `runbox: exit 2` means the command did it.

### Where the command runs

The command runs in the popup's terminal, not in the caller's process:

- through the window's login shell (`$SHELL -lc`, or `/bin/bash`),
- in the **home folder**, not the caller's folder,
- with the window process's environment, not the caller's.

So use full paths, or start with a `cd`:

```
runbox --request "cd /srv/app && make deploy"
```

### After the run

The window stays open after a request runs. If the human declines with Esc, the window closes.

## Agent etiquette

These are the habits that make runbox pleasant to use with an agent.

1. **Say why first.** Before you call `--request`, tell the human what the command does and why you need it. They should never see a command pop up with no warning.
2. **One request at a time.** Wait for the answer before sending another. A second request while one waits gets `75`.
3. **Handle `75` by waiting.** The human may be busy with another command. Try again later, or ask them. Don't loop fast.
4. **Treat `125` as no.** The human declined or closed the window. Don't send the same command again on your own. Ask what they want instead.
5. **Check the first line.** The human may have edited the command. The `$ ...` line shows what really ran.
6. **Keep it to one job.** A short command is easier to check than a long script. Ask for the step that needs the human (like `sudo`). Do the rest yourself.

## Examples

### Bash wrapper

```bash
#!/usr/bin/env bash
# ask-to-run: put a command in the user's runbox popup and report the result.
# Usage: ask-to-run "<command>"
set -u
out=$(mktemp); err=$(mktemp)
trap 'rm -f "$out" "$err"' EXIT

runbox --request "$1" >"$out" 2>"$err"
rc=$?
note=$(grep '^runbox:' "$err" | tail -1)

case "$note" in
    "runbox: busy:"*)          echo "runbox is busy, try again later" >&2; exit 75 ;;
    "runbox: declined"*)       echo "the user declined" >&2; exit 125 ;;
    "runbox: window closed"*)  echo "the window closed before it finished" >&2; exit 125 ;;
    "runbox: bad arguments"*)  cat "$err" >&2; exit 2 ;;
esac
cat "$out"
echo "$note" >&2
exit "$rc"
```

### Python

```python
import subprocess

def ask_to_run(command: str) -> tuple[int, str, str]:
    """Put a command in the user's runbox popup. Blocks until they act.

    Returns (exit_code, output, runbox_note).
    """
    result = subprocess.run(
        ["runbox", "--request", command],
        capture_output=True,
        text=True,
    )
    lines = [l for l in result.stderr.splitlines() if l.startswith("runbox:")]
    note = lines[-1] if lines else ""
    return result.returncode, result.stdout, note


code, output, note = ask_to_run("sudo apt update")
if note.startswith("runbox: busy"):
    print("runbox is busy. Try again later.")
elif note in ("runbox: declined", "runbox: window closed before the command finished"):
    print("The user said no. Ask them what they want instead.")
elif note.startswith("runbox: bad arguments"):
    print("Bad call:", note)
else:
    print(f"exit {code}")
    print(output)
```

Passing the command as a list item, not through a shell, keeps your own quoting out of the way. runbox hands the string to the shell unchanged.

## Security

runbox is an **approval step**. It is not a sandbox.

When you press Enter, the command runs as you, with your full rights. If you type your `sudo` password, it runs as root. runbox doesn't check, limit or rewrite the command.

So the safety comes from you:

- **Read the whole command before you press Enter.** Scroll the command line if it's long. Watch for `;`, `&&`, `|` and `$(...)`, which can hide a second command.
- **Esc is always safe.** Nothing runs, and the caller gets `125`.
- **Ctrl+C and Ctrl+W are your brakes** if something looks wrong once it starts.

What the caller gets back:

- Text typed at a hidden prompt (a `sudo` password, `read -s`) isn't shown on screen, so it's never sent back.
- **Everything else on screen is sent back.** If a command prints a secret, like `cat ~/.ssh/id_rsa` or an API token, the caller gets it. Decline commands that print things you wouldn't hand over.

Other programs on your desktop can also call `runbox --request`. That's how agents use it. Any program running as you can put a command in the box, but it still can't run without your Enter.
