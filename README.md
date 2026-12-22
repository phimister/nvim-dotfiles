# My Neovim Config
A minimal Neovim config built around [mini.nvim][mini]. *Heavily* inspired by [echasnovski/nvim][1] and [pkazmier/nvim][2].

[mini]: https://nvim-mini.org/mini.nvim/
[1]: https://github.com/echasnovski/nvim
[2]: https://github.com/pkazmier/nvim

Configured for `NVIM v0.13.0` (compatible with 0.12+), this includes:
- The `mini.nvim` suite
- `nvim-treesitter`, with:
    - `nvim-treesitter-textobjects`
    - `nvim-treesitter-context`
- LSP with `lspconfig` and `Mason`
- `friendly-snippets`
- Built-in `:Undotree` (`<Leader>eu`)

**Packages managed with the built-in `vim.pack` plugin manager. The `nvim-pack-lock.json` lockfile is committed for reproducible installs.**

> [!NOTE]
> The plugin update/clean keybindings (`<Leader>ou`/`<Leader>oc`) use `vim.pack.*` Lua calls for 0.12 compatibility. On Neovim 0.13+, these can be replaced with the built-in `:packupdate` and `:packdel ++all` commands instead.

## Migrating from the old `mini.deps` config

Run these steps on every machine using this config:

1. Pull this config. It includes `nvim-pack-lock.json`, so plugins install at the same revisions as everywhere else.
2. Remove the old plugins and tree-sitter data for a clean reinstall. (The old setup left query symlinks pointing
   into the plugin directory, so parsers and queries are wiped together to avoid dangling references. Rebuilding
   needs a C compiler and network; takes a few minutes.)
    ```sh
    rm -rf ~/.local/share/nvim/site/pack/deps \
           ~/.local/share/nvim/site/parser \
           ~/.local/share/nvim/site/parser-info \
           ~/.local/share/nvim/site/queries
    ```
3. Launch nvim, accept the `vim.pack` install confirmation, then restart (`<Leader>or`). Tree-sitter parsers
   reinstall automatically in the background — highlighting appears once compilation finishes (progress:
   `:checkhealth nvim-treesitter` or `:TSLog`).
4. Verify: `:checkhealth vim.pack`, `:checkhealth lsp`, and open a code file to confirm highlighting.

