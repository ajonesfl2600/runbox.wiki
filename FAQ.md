# FAQ

## Why not just open a terminal?

You can. runbox is for the one-off command. Press Super+R, run it, press Esc, and you're back where you were. There are no tabs to close or windows to find.

It's also the piece that lets an agent ask you to run something. A terminal can't hold a command and wait for your OK. runbox can.

## Does it work on Wayland?

It's untested. runbox is built and tested on X11 under Cinnamon. It may work on Wayland, but nobody has checked yet. If you try it, please report what happens.

## Is it safe to let an agent use it?

It's as safe as your reading. runbox shows you the command and waits for your Enter. That's the whole safety step. It's not a sandbox, and once you press Enter the command runs with your full rights.

So read every command before you run it. Press Esc if you're unsure. Remember that anything the command prints goes back to the agent, except text you type at a hidden prompt. See the [Security](Agent-Integration#security) section.

## Which agents work with it?

Any agent or script that can run a shell command and wait for it to finish. It calls `runbox --request "<cmd>"`, reads stdout and checks the exit code. That's all.

The call can wait a long time, because it waits for you. If the agent's shell tool has a time limit, give this call a long one.

## Can an agent run something without me?

No. A requested command only runs when you press Enter (or Ctrl+Enter, Alt+R, or click Run) in the popup. Esc declines it.

## Does the agent see my sudo password?

No. A password typed at a hidden prompt isn't shown on screen, and runbox only sends back what's on screen.

## What if I edit the requested command?

What you edited is what runs. The first line the agent gets back is `$ <command>` as it actually ran, so it can see the change.

## Can I run two commands at once?

No. runbox runs one command at a time in one window. A request that comes in while a command runs gets exit code `75` (busy).

## Why does it run my command in my home folder?

It's a popup, not a tab in some project folder. Every run starts in your home folder through your login shell, like a new terminal tab. Use `cd /path && ...` if you need another folder.

## Who wrote it?

Adam Jones.
