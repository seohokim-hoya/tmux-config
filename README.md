# Minimal tmux Configuration

A lightweight, Neovim-inspired tmux setup with:

- `C-a` as prefix
- Vim-style pane navigation
- Mode-aware status bar (INSERT / CMD / COPY)
- Session persistence via TPM
- Catppuccin theme (Mocha)
- Auto-save & auto-restore (continuum)

---

## Features

### Navigation

- `C-a |` → vertical split
- `C-a -` → horizontal split
- `C-a c` → new window (same cwd)
- `h j k l` → pane navigation
- `Alt + h/j/k/l` → resize panes

### Copy Mode (Vi-style)

- `C-a [` → enter copy mode
- `v` → start selection
- `V` → line selection
- `y` → yank selection
- `q` → exit copy mode

Status bar indicates mode:

- `INS` → normal input
- `CMD` → prefix active
- `COPY` → copy mode

---

## Plugins (via TPM)

- tmux-sensible
- tmux-resurrect
- tmux-continuum
- catppuccin/tmux

---

## Installation

```bash
sudo apt install tmux git
git clone https://github.com/seohokim-hoya/tmux-config ~/.tmux
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

tmux source ~/.tmux/.tmux.conf

tmux
````

Start tmux and press:

```
C-a + I
```

to install plugins.

---

## Notes

* Continuum auto-saves every 5 minutes.
* Sessions are restored automatically.
* Designed to stay minimal while providing modern workflow features.


