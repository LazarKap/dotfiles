# dotfiles

Ghostty · tmux · Neovim (LazyVim) · Karabiner

| What | Where |
|---|---|
| Ghostty | `.config/ghostty/config` — Catppuccin Mocha, DejaVu Sans Mono, Option = Meta |
| tmux | `.config/tmux/tmux.conf` — prefix `Ctrl-d`, splits `v`/`h`, panes `Alt-hjkl`, colours follow Ghostty |
| Neovim | `.config/nvim` — LazyVim + oil.nvim |
| Karabiner | `.config/karabiner` — Caps Lock: Control held, Escape tapped (250 ms tap window) |
| Cheat sheets | `cheat/tmux.md`, `cheat/ghostty.md`, `cheat/nvim.md` |

## Install

```sh
brew install tmux neovim
brew install --cask ghostty font-dejavu karabiner-elements
ln -s /Applications/Ghostty.app/Contents/MacOS/ghostty /opt/homebrew/bin/ghostty  # tmux status bar reads its colours

git clone git@github.com:LazarKap/dotfiles.git ~/dotfiles
ln -s ~/dotfiles/.config/tmux     ~/.config/tmux
ln -s ~/dotfiles/.config/ghostty  ~/.config/ghostty
ln -s ~/dotfiles/.config/nvim     ~/.config/nvim
ln -s ~/dotfiles/.config/karabiner ~/.config/karabiner  # symlink the dir, not the file: Karabiner rewrites karabiner.json

nvim   # let LazyVim install plugins
```

Karabiner does nothing until both approvals are granted: the driver extension under
System Settings → Privacy & Security (scroll to the bottom), then Input Monitoring for
Karabiner-Elements and its helpers. Launch the app once after that — the remapping runs in
`Karabiner-Core-Service`, so the GUI can be closed but the service has to have started.

Edit the files in `~/dotfiles`, commit, push. The symlinks mean the live config is the repo.

tmux and Ghostty configs started from [doza-daniel/dotfiles](https://github.com/doza-daniel/dotfiles/tree/macbook).
