# eve CLI

`eve` is a small command-line tool that comes with ii-eve. It's the same `setup-ii-eve.sh` script, just symlinked to `~/.local/bin/eve` so you can call it from anywhere as a regular command.

The setup script installs it automatically. If it's not in your PATH, make sure `~/.local/bin` is included — the script will tell you if something's off.

---

## Commands

```
eve run
```
Starts the Quickshell shell (`qs -c ii`). Use this if the shell isn't running and you want to bring it up.

```
eve restart
```
Kills the running shell and starts it again. Handy when something gets stuck or you want a clean reload.

```
eve update
```
Pulls the latest changes from the repo and re-runs the install step. Same as hitting the update button in the shell, but from the terminal.

```
eve hyprset <key> <value>
```
Makes a permanent change to your Hyprland config. Unlike `hyprctl keyword`, which only lasts until you restart Hyprland, `hyprset` writes the change to the config file so it sticks. Use it when you want something to persist across reboots.

```
eve remove-cli
```
Removes the `eve` symlink from `~/.local/bin`. Doesn't touch anything else.

---

## Setup script flags

When you run `./setup-ii-eve.sh` directly (not through the `eve` symlink), it accepts a few flags:

| Flag | What it does |
|------|-------------|
| `--no-pull` | Skip the `git pull` — installs from whatever's already checked out locally |
| `--no-backup` | Skip backing up your existing config before overwriting |
| `--force-install` | Skip the check for an existing illogical-impulse install |
| `--full-install` | Install the original end-4 dots first, then ii-eve on top |
| `--no-confirm` | Skip all confirmation prompts |
| `-v` / `--verbose` | More output, useful for debugging |

Most of the time you don't need any flags — just run the script and it does the right thing.
