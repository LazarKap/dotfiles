# AGENTS.md

Personal terminal setup: Ghostty, tmux, Neovim (LazyVim + oil), Karabiner. Used on two Macs (work and private).

## How it is wired

- `~/.config/ghostty`, `~/.config/tmux` and `~/.config/nvim` are symlinks into this repo. Editing a file here changes the live config at once; there is no install step.
- Karabiner is in the repo but may not be symlinked on every machine. Check `~/.config/karabiner` before assuming the repo file is live.
- Install steps for a new machine are in `README.md`. Keep them in step with any new tool or symlink.

## Layout

| Path | What |
|---|---|
| `.config/ghostty/config` | Ghostty |
| `.config/tmux/tmux.conf` | tmux, prefix `Ctrl-d` |
| `.config/nvim/lua/config/` | options, keymaps, autocmds |
| `.config/nvim/lua/plugins/` | one file per plugin group |
| `.config/karabiner/karabiner.json` | key remaps |
| `cheat/` | cheat sheets for tmux, Ghostty, nvim |

## Rules

- Both machines push here. Always `git pull --rebase` before committing; never force-push.
- A pull changes the live config of the machine it runs on. Say what will change (colorscheme, keymaps) before pulling.
- No secrets, tokens, work hostnames or company identifiers. Shell rc files and git identity stay out of this repo.
- A keybinding change also updates the matching file in `cheat/`.
- Do not rebind `Ctrl-s` in `tmux.conf`; slk uses it.
- `lazy-lock.json` changes only when plugins were actually updated; commit it separately.
- Minimal comments: one terse line where the reason is not obvious.

## Check a change

- tmux: `tmux source-file ~/.config/tmux/tmux.conf`
- nvim: `nvim --headless "+Lazy! sync" +qa` exits clean, then open nvim once
- Ghostty: reload config (`Cmd-Shift-,`) and look for an error banner

## Commits

`prefix: short description`, prefixes `add` `fix` `update` `remove` `refactor` `chore`. No body unless the reason is not obvious. No AI attribution lines.
