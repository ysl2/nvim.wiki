```lua
vim.g.neovide_cursor_animation_length = 0

vim.g.everforest_transparent_background = 2
local x = 0.7 -- The larger, the more opaque. Use 0.6 for README.md
vim.g.neovide_transparency = x
vim.opt.winblend = 100 * (1 - x)
require('nvim-transparent').setup({
  enable = true
})
```