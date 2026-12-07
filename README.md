# tmux

My tmux configuration.

The active config is **`tmux/tmux_unified.conf`**: a single file that works on
tmux 2.7 through 3.8. It is deployed as `~/.tmux.conf`.

## Supported versions

| Distribution | tmux |
|--------------|------|
| AlmaLinux 8  | 2.7  |
| AlmaLinux 9  | 3.2a |
| AlmaLinux 10 | 3.3a |
| Ubuntu 24.04 | 3.4  |
| Arch Linux   | 3.8  |

Compatibility is handled inside the config file:

- options introduced after 2.7 (or removed after it) are set with `-q`, so
  older tmux versions skip them without reporting a config error;
- no `{ }` command blocks are used, because those require tmux 3.0 — quoted
  `if-shell` strings are used instead;
- behaviour differences (default terminal, truecolor, SSH prefix) are handled
  with `if-shell`.

## Install

```bash
./__deploy.sh              # local:  ~/.tmux/ and ~/.tmux.conf
./__deploy.sh user@host    # remote: same layout
```

The deploy rsyncs `tmux/` to `~/.tmux/` and copies `tmux/tmux_unified.conf`
to `~/.tmux.conf` — it is the only config entry point now. The per-version
`tmux_<version>.conf` files have been removed.

## Layout

- `tmux/tmux_unified.conf` — the config, deployed as `~/.tmux.conf`
- `tmux/railscasts.conf` — default theme
- `tmux/catppucin.conf`, `tmux/solarized_dark.conf`, `tmux/solarized_light.conf` — alternative themes
- `tmux/status_bar.sh` — status line
- `tmux/tmux_completion.sh` — bash completion helpers (sourced from `~/.bashrc`)
- `tmux/git-status.sh`, `tmux/remotecopy.sh` — helper scripts, not referenced by the unified config
- `__deploy.sh` — local/remote install helper

## Theme

The theme is loaded by the last line of `tmux_unified.conf`:

```tmux
source-file ~/.tmux/railscasts.conf
```

Point it at another file from the list above and reload. All theme files load
without errors on every supported tmux version.

## Keys

Prefix is `C-a` locally and switches to `C-b` over SSH (so `C-a` stays
available for readline inside remote shells).

| Key | Action |
|-----|--------|
| `prefix r` | reload config |
| `prefix b` | toggle status bar |
| `prefix m` / `M` | mouse on / off |
| `prefix \|` / `_` | split hard vertical / hard horizontal |
| `prefix &` / `!` | split soft vertical |
| `prefix -` | split soft horizontal |
| `prefix c`, `p`, `n` | new / previous / next window |
| `prefix C-s`, `C-f` | new session / find session |
| `prefix q`, `Q` | list+kill session / kill server |
| `prefix k`, `K` | kill pane / kill window |
| `prefix y` | send buffer to the nc clipboard listener (see below) |
| `Ctrl-h/j/k/l`, `Shift-arrows` | move panes (deferred to Neovim when `@pane-is-vim` is set) |
| `Alt-h/j/k/l` | resize panes |
| `Shift-PageUp` | copy mode |

Copy mode uses vi keys. `y`/`Y` pipe to `wl-copy`, which must exist on the
machine running tmux; if it does not, use `prefix y` (the nc listener) instead.

## Remote Copy Setup

To enable remote copy (copy from remote tmux in ssh):

### SSH Configuration

Add to your `.ssh/config`:

```conf

Host *
    RemoteForward 5556 localhost:5556
```

### On Local Machine

Run this command to listen for clipboard data (X11):

```bash
while (true); do nc -l 5556 | xsel -b -i; done
```

On Wayland, use `wl-copy` instead:

```bash
while (true); do nc -l 5556 | wl-copy; done
```

### On Remote Machine

Use `Ctrl-b y` in tmux (the remote prefix is `C-b`) to send the current
buffer to the local clipboard. The remote side needs a netcat that supports
`-N` (OpenBSD nc or nmap-ncat).
