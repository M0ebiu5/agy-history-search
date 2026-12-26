# agy-history-search

Fuzzy-search Antigravity CLI (`agy`) prompt history (`~/.gemini/antigravity-cli/history.jsonl`) with `fzf` and paste the selected prompt into the active Wayland window.

## Features

- **MRU pick ordering**: Previously picked prompts are shown first (most recently picked at the top), stored in `${XDG_STATE_HOME:-~/.local/state}/agy-history-search/picked.json`.
- **Tiered search ranking**: Exact phrase matches first, then all-terms matches, then fuzzy subsequence matches, with yellow match highlighting in both the list and preview pane.
- **Deduplicated newest-first history**: Deduplicates by exact prompt text.
- **Instant paste**: Copies selection via `wl-copy` and pastes into the previously focused window with `wtype` (`Ctrl+Shift+V`).

## Requirements

- Python 3.10+
- `fzf`
- `wl-clipboard` (`wl-copy`)
- `wtype`

## Install

```bash
ln -s "$PWD/agy-history-search" ~/.local/bin/agy-history-search
ln -s "$PWD/agy-ctrl-r" ~/.local/bin/agy-ctrl-r
```

## Hyprland / Omarchy keybindings

In `~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + SHIFT + R", "agy prompt history search", "foot --app-id=TUI.float -e ~/.local/bin/agy-history-search")
-- Optional: override Ctrl+R when agy is foreground (passes Ctrl+R through everywhere else)
o.bind("CTRL + R", "Smart Ctrl+R (agy history search)", "~/.local/bin/agy-ctrl-r")
```
