# Known Issues

A few things worth knowing before you assume something is broken.

---

## Hyprland crashes

Hyprland crashes sometimes. This is mostly a Hyprland thing, not an ii-eve thing — the compositor has always had a habit of finding opportunities to fall over. If you hit a consistent, reproducible crash, it's worth checking if it also happens on a clean ii-vynx or upstream dots install. If it does, report it to Hyprland. If it's specific to ii-eve, open an issue.

---

## Config resets after updates

If you update and something in your shell config stops working — things look wrong, a feature disappeared, the shell won't start — the most likely cause is that the config file structure changed upstream and your local `config.json` is now out of date.

To fix it:

1. Kill the shell: `pkill qs`
2. Delete (or rename) `~/.config/illogical-impulse/config.json`
3. Restart: `eve run`

The shell will generate a fresh config. Back up the old one first if you had custom values in there.

This doesn't happen often, but it does happen — especially right after big upstream merges.

---

## This is a personal fork

ii-eve is my daily driver setup. It works for me. That said, it's still a personal fork, which means:

- Some things might be tuned to my hardware or preferences and not make sense for everyone
- I'll fix bugs I actually run into; bugs I haven't hit might sit for a while
- Breaking changes happen if I decide I want something different

If something is genuinely broken and reproducible, open an issue and I'll look at it. If it's just not to your taste — that's what forks are for.
