# aeris-dark-theme

Aeris theme for [Omarchy](https://omarchy.org/): pink and cyan accents on a
near-black background.

![Aeris theme preview](preview.png)

## Installation

```sh
omarchy theme install https://github.com/woofasa/aeris-dark-theme.git
```

The theme is applied immediately. When installing from a git repository,
Omarchy skips every `*.lua` file, so install the theme-set hooks once (or copy
the Lua files by hand, see below).

## Hook installation

Install the theme-set hooks once so every Omarchy theme switch:

- copies `opencode-desktop.json` into OpenCode's themes directory as
  `omarchy.json`
- copies `zed.json` into Zed's themes directory as `omarchy.json`
- syncs `looknfeel.lua` and `neovim.lua` into the Hyprland and Neovim configs,
  restoring the previous files on themes that do not ship them

```sh
T=~/.config/omarchy/themes/aeris-dark
omarchy hook install theme-set "$T/hooks/theme-set.d/20-opencode-desktop"
omarchy hook install theme-set "$T/hooks/theme-set.d/30-theme-lua"
omarchy hook install theme-set "$T/hooks/theme-set.d/40-zed"
```

The Lua hook keeps the original files in `~/.local/state/omarchy/theme-lua/`.

## Manual installation of Lua files

The hook above handles this automatically. To copy the files by hand instead,
they stay in the cloned theme directory, `~/.config/omarchy/themes/aeris-dark/`.
Copy them into place:

```sh
T=~/.config/omarchy/themes/aeris-dark

# Neovim (LazyVim): aeris-dark.nvim plugin and colorscheme.
# For a repository install a plain copy is needed, not a symlink.
cp "$T/neovim.lua" ~/.config/nvim/lua/plugins/theme.lua

# Hyprland: gaps, rounding, blur and border colors (cyan).
# Overwrites an existing ~/.config/hypr/looknfeel.lua, so back it up first.
cp "$T/looknfeel.lua" ~/.config/hypr/looknfeel.lua
hyprctl reload
```

Requires LazyVim and network access to GitHub for the `woofasa/aeris-dark.nvim`
plugin.

## OpenCode Desktop

`opencode-desktop.json` is a theme in the
[OpenCode desktop theme format](https://opencode.ai/desktop-theme.json). After
installing the hook above, choose **Aeris Dark** under
**Settings -> Appearance -> Theme** in OpenCode Desktop.

## Zed

`zed.json` is a theme in the
[Zed theme format](https://zed.dev/docs/themes). After installing the hook
above, choose **Aeris Dark** in Zed's theme selector. To install it by hand,
copy the file to `~/.config/zed/themes/omarchy.json`.

## Contents

- `colors.toml` - theme palette
- `shell.toml` - Omarchy bar and menu styling
- `icons.theme` - icon theme (`Yaru-sage`)
- `neovim.lua` - Neovim plugin spec (applied by the Lua hook or manually)
- `looknfeel.lua` - Hyprland look and feel (applied by the Lua hook or manually)
- `opencode-desktop.json` - OpenCode Desktop theme (applied by the OpenCode hook)
- `zed.json` - Zed theme synced with the Neovim palette (applied by the Zed hook)
- `hooks/theme-set.d/20-opencode-desktop` - theme-set hook syncing the OpenCode Desktop theme
- `hooks/theme-set.d/30-theme-lua` - theme-set hook syncing `looknfeel.lua` and `neovim.lua`
- `hooks/theme-set.d/40-zed` - theme-set hook syncing the Zed theme
- `backgrounds/` - wallpapers, cycle with `omarchy theme bg next`
- `preview.png` - preview shown in the theme picker
