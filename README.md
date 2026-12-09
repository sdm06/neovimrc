# Neovim config

## Requirements

- Neovim 0.11+
- `git`, `rg` (ripgrep), `fd`
- `node`/`npm` on `PATH` (Mason uses npm to install some language servers)
- `wl-clipboard` on Wayland (or `xclip` on X11) for system clipboard support

Formatters are run on save. Missing external formatters are skipped and LSP
formatting is used as a fallback.

## Language support

| Language                  | LSP                                    | Formatter                   |
| ------------------------- | -------------------------------------- | --------------------------- |
| JavaScript / TypeScript   | `vtsls`                                | Prettier, else LSP          |
| HTML / CSS / SCSS         | `html`, `cssls`                        | Prettier, else LSP          |
| Tailwind CSS              | `tailwindcss`                          | —                           |
| Go                        | `gopls`                                | `gofmt`                     |
| Rust                      | `rust_analyzer`                        | `rustfmt`                   |
| Zig                       | `zls`                                  | `zig fmt`                   |
| Lua                       | `lua_ls`                               | `stylua`                    |
| Python (disabled)         | uncomment in `lazy/lsp.lua`            | uncomment in `lazy/conform.lua` |

## Layout

```
init.lua
lua/sdm/
  init.lua        -- autocommands, LSP keymaps
  set.lua         -- editor options
  remap.lua       -- global keymaps
  lazy_init.lua   -- lazy.nvim bootstrap
  lazy/           -- plugin specs (one file per concern)
```

## Useful keymaps

- `<leader>pv` — file explorer
- `<leader>pf` — find files
- `<C-p>` — git files
- `<leader>ps` — grep
- `<leader>gs` — git status
- `<leader>f` — format buffer
- `<C-e>` — Harpoon menu
- `<leader>tt` — Trouble diagnostics
- `<leader>u` — undo tree
