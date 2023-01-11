```lua
if vim.fn.has('win32') == 1 then
  vim.cmd([[let &shell = '"C:/Program Files/PowerShell/7/pwsh.exe"']])
end

```