# Development and Testing

runbox has unit tests and a real GUI test. CI runs both, plus format and lint checks, on every pull request.

## Source layout

| Path | What's in it |
|---|---|
| `src/main.rs` | Argument parsing, one-window handling, `--request` startup |
| `src/ui.rs` | The popup: widgets, keys, status line, request answers |
| `src/runner.rs` | How a command becomes a process, exit-code decoding, request exit codes. No GTK, so it's easy to test. |
| `data/io.github.ajonesfl2600.runbox.desktop` | The menu entry |
| `data/icons/hicolor/scalable/apps/io.github.ajonesfl2600.runbox.svg` | The icon |
| `install.sh` | Per-user install |
| `tests/gui_xvfb.sh` | The real X11 test |
| `.github/workflows/ci.yml` | CI |

## Checks to run before you send a change

```
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release
tests/gui_xvfb.sh target/release/runbox
```

These are the same checks CI runs. Clippy treats every warning as an error.

## The GUI test

`tests/gui_xvfb.sh` runs runbox on a private X display. It types, clicks and answers prompts for real, using `xdotool`. It uses `muffin` (Cinnamon's window manager) as the window manager.

It runs inside its own D-Bus session. It never touches the desktop you're logged into.

```
tests/gui_xvfb.sh [path/to/runbox]     # default: target/release/runbox
```

### What it checks

- `install.sh` works twice in a row in a throwaway home, and handles odd home paths and relative paths.
- The installed menu entry is valid and points at the installed binary.
- The window opens fast enough, has no title bar, gets focus, and has a 1px colored border and a real background.
- The run and close keys in [[Using runbox]] do what they say.
- Prompts, hidden passwords, Ctrl+C and exit codes work.
- A second launch reuses the window.
- The whole `--request` contract: output, exit codes, scrollback, 75, 125, and that a password never reaches the caller.
- Launching from the menu entry with `gio launch` works.

### Packages it needs

On Debian 13:

```
sudo apt install xvfb xdotool x11-utils x11-apps wmctrl muffin dbus \
    desktop-file-utils libglib2.0-bin
```

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Every check passed |
| `1` | A check failed, or there's no binary at the path |
| `77` | **SKIPPED.** A tool is missing. This is **not a pass.** |

Read the output when you get 77. It prints `SKIPPED: <tool> not installed`. Install the tool and run it again. A skip means nothing was tested.

Each check prints `PASS` or `FAIL`. The last line is `N passed, M failed`.

### Settings

| Variable | Default | What it does |
|---|---|---|
| `RUNBOX_STARTUP_BUDGET_MS` | `400` | How fast the window must appear, in milliseconds. CI sets `1500` because its machine is slower. |
| `TMPDIR` | unset | Where the test keeps its scratch files. Deleted at the end. |

runbox itself reads `RUNBOX_DUMP` for this test. When it's set to a file path, runbox writes the terminal's text to that file after each command. It's only for tests.

## CI

CI runs on every pull request and on every push to `master`. It runs in the `rust:1.99.1-trixie` container (Debian 13). The usual Ubuntu runner image has GTK 4.14 and VTE 0.76, which are too old.

The steps, in order:

1. Confirm the job is on Debian 13.
2. Install the build and GUI-test packages.
3. Check out the code.
4. Check the icon file's SHA-256.
5. Validate the menu entry with `desktop-file-validate`.
6. `cargo fmt --check`
7. `cargo clippy --all-targets -- -D warnings`
8. `cargo test`
9. `cargo build --release`
10. `tests/gui_xvfb.sh target/release/runbox` with `RUNBOX_STARTUP_BUDGET_MS=1500`
11. `cargo clean`, even if a step failed.

A 77 from the GUI test fails the build on purpose. Never add `|| true` to that step.

The job has no secrets and only read access. Keep it that way, since pull request code runs in it.

## Contributing

Pull requests are welcome at https://github.com/ajonesfl2600/runbox.

- Keep every check above green.
- Add a test for new behavior. Put pure logic in `src/runner.rs` with a unit test. Put anything you'd see or click in `tests/gui_xvfb.sh`.
- If you change the `--request` contract, update [[Agent Integration]] too. Agents depend on it.
