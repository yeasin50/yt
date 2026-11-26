---
title: "Transparent terminal+nvim"
date: 2026-11-25T20:00:00+06:00
description: "How to make terminals, nvim transparent"
draft: false
weight: 100
tags: ["dotfiles", "terminal", "nvim"]
---

Transparent Neovim in wezterm/kitty - x11(picom)

> [checkout dotfiles](https://github.com/yeasin50/.dotfiles)

{{< youtube FQiE59mwlOI  >}}

### picom

You need to install [picom](https://picom.app/) for this.

```bash
backend = "glx";
vsync = false;
use-damage = true;
glx-no-stencil = true;
glx-no-rebind-pixmap = true;


shadow = false;
shadow-radius = 10;
shadow-offset-x = -8;
shadow-offset-y = -8;
shadow-opacity = 0.35;


fading = false # i don't like animation delay
# fade-in-step = 0.03;
# fade-out-step = 0.03;
# fade-delta = 5;


transparent-clipping = false;
inactive-opacity = 1.0;
active-opacity = 1.0;
frame-opacity = 1.0;

blur-method = "dual_kawase";
blur-strength = 4;
blur-background = true;
blur-background-frame = false;
blur-background-fixed = true;

blur-background-exclude = [
  "class_g != 'org.wezfurlong.wezterm' && class_g != 'wezterm' && class_g != 'kitty'"
];

corner-radius = 0;
detect-rounded-corners = false;
rounded-corners-exclude = [
  # "class_g = 'Polybar'",
  # "class_g = 'Rofi'",
];

animations = false;
# animation-for-open-window = "zoom";
# animation-for-unmap-window = "zoom";

# Misc

mark-wmwin-focused = true;
mark-ovredir-focused = true;
detect-client-opacity = true;
detect-transient = true;
detect-client-leader = true;

unredir-if-possible = false;

```

### wezterm config

My current [wezterm config](<>)

```lua
front_end = "WebGpu",
color_scheme = get_color_scheme(),
-- color_scheme = "Catppuccin Mocha",
term = "xterm-256color",
window_background_opacity = 0.85,
text_background_opacity = 0.45,
```

### kitty config

Just put this inside your kitty.conf. picom will handle rest

```conf
background_opacity 0.85
```

### Nvim config

First put this inside your `init.lua`

```lua
--->> Transparent theme config
-- for wallust or capicino
-- vim.opt.termguicolors = true  --- already handling from terminal, you can may need it to enable
-- -- Transparent background
vim.cmd([[
  highlight Normal guibg=NONE ctermbg=NONE
  highlight NormalNC guibg=NONE ctermbg=NONE
  highlight SignColumn guibg=NONE ctermbg=NONE
  highlight VertSplit guibg=NONE ctermbg=NONE
  highlight StatusLine guibg=NONE ctermbg=NONE
]])
--- << End of  Transparent theme
```

Then your `theme.lua` or whatever file/place you config your theme

```lua
return {
	"folke/tokyonight.nvim",
	lazy = false,
	priority = 1000,
	opts = {
		style = "storm", -- Theme variant: "storm", "night", "moon", "day"
		transparent = true,
		styles = { sidebars = "transparent", floats = "transparent" },
	},
	config = function()
		vim.cmd("colorscheme tokyonight")
	end,
}
```

I am using `neo-tree` so I need to config this as well
Just put this inside your neo-tree config function

```lua
-- Transparent Neo-tree background
local function transparent_neo_tree()
    for _, group in ipairs({
        "NeoTreeNormal",
        "NeoTreeNormalNC",
        "NeoTreeEndOfBuffer",
        "NeoTreeWinSeparator",
        "NeoTreeCursorLine",
        "NeoTreeSignColumn",
    }) do
        vim.api.nvim_set_hl(0, group, {
            bg = "NONE",
            ctermbg = "NONE",
        })
    end
end

transparent_neo_tree()
```
