# kickstart-modular.nvim: our copy of the Neovim starter configuration

Upstream is [dam9000/kickstart-modular.nvim](https://github.com/dam9000/kickstart-modular.nvim), a Neovim configuration split into small files. It follows [nvim-lua/kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim).
Our copy is the Neovim configuration we use every day.

Mode: merge. Upstream branch: `master`. **An agent only prepares a sync here, as a draft pull request. The owner merges it.**

## What differs on purpose

| Change | Where | Why | How to check |
| --- | --- | --- | --- |
| `snacks.nvim` does the searching, indent lines, the column with line numbers and signs, notifications, buffer closing, file renaming and opening of a line on GitHub. It also switches heavy features off in very large files. Telescope and indent-blankline are gone | `lua/kickstart/plugins/snacks.lua`, `lua/plugins.lua`, `lua/pack.lua` (the Telescope build step is removed), `lua/kickstart/plugins/which-key.lua` (names for the new key groups) | Reason not recorded ([`c08bb1d`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/c08bb1d9f8b8a43c42f8d027145fb20d6d3d350d)) | `<leader>sf` finds files, `grd` goes to a definition. `rg "plugins\.(telescope\|indent_line)" lua` finds nothing |
| Opening a line on GitHub works when the remote uses an SSH alias such as `git@github-name:` | `lua/kickstart/plugins/snacks.lua` (`gitbrowse.remote_patterns`). The list replaces the plug-in's own, so it repeats those entries | The alias is not a web address ([`8e5a5a8`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/8e5a5a8edac6bd010338b51d0428e53a6f99ba8a), comment in the file) | The first pattern maps `git@github-…:` to `https://github.com/` |
| Over SSH, copied text and GitHub links go to the clipboard of the computer you sit at | `lua/options.lua` (`vim.g.clipboard = 'osc52'`), `lua/kickstart/plugins/snacks.lua` (`gitbrowse.open`) | On a Mac, Neovim uses the server's clipboard and browser instead ([`4660fb1`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/4660fb18834419ae13e9a0abf1494357b88eeae6), comments in both files) | `rg SSH_TTY lua` finds both places |
| Mason is gone. Language servers and formatters come from `PATH`, and a server that is not installed is skipped. More servers and formatters are switched on. For Python, `pyright` answers `K` and `ruff` does not | `lua/kickstart/plugins/lspconfig.lua` (`servers` and the loop after it), `lua/kickstart/plugins/conform.lua` (`formatters_by_ft`) | Mason would install a second copy of tools the computer already has, in another version ([`d0f0706`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/d0f0706bea5efc0ca582dced400600dcf9fb57b8), comment in the file) | `rg "require\('mason" lua/kickstart/plugins/lspconfig.lua` finds nothing. `:checkhealth vim.lsp` lists the servers |
| Renaming a file updates the imports that point to it | `lua/kickstart/plugins/lspconfig.lua` (`vim.lsp.config('*', …)` with `fileOperations`, and the `vtsls` settings) | Neovim switches this off by default, so a rename changed no imports ([`d0f0706`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/d0f0706bea5efc0ca582dced400600dcf9fb57b8), comment in the file) | `<leader>cR` on a TypeScript file. This shows the `vtsls` part only: `vtsls` updates imports without `fileOperations` too |
| Folding by syntax, with a fold column and all folds open | `lua/kickstart/plugins/treesitter.lua` (`foldexpr`, `foldmethod`), `lua/options.lua` (`foldcolumn`, `foldlevel`, `foldlevelstart`) | Reason not recorded ([`2302f9f`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/2302f9f086150c8b6a8478114c28fe34e432f8cc)) | `za` closes a fold |
| Two file browsers: `neo-tree` on `\`, `oil.nvim` on `-`. Every file in `lua/custom/plugins/` is loaded | `lua/plugins.lua` (`kickstart.plugins.neo-tree`, `custom.plugins`), `lua/custom/plugins/oil.lua` | Oil opens a folder as text you can edit, also over SSH ([`eeef312`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/eeef312f9ddccc961afc33b533e42cad4ae36feb)). For neo-tree: Reason not recorded ([`e82019c`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/e82019ccc6f8580c64bd960ad301d86e7918609c)) | Both keys open a browser |

## Upstream files we removed

| Files | Why |
| --- | --- |
| `lua/kickstart/plugins/telescope.lua`, `lua/kickstart/plugins/indent_line.lua` | `snacks.nvim` does both jobs ([`c08bb1d`](https://github.com/Rubio-Enterprises/kickstart-modular.nvim/commit/c08bb1d9f8b8a43c42f8d027145fb20d6d3d350d)) |

## What a merge reaches

- **Our editors, directly.** Each computer pulls `main` at most once a week. There is no release step in between, and no automatic check that starts Neovim.

## After merging upstream

- **Upstream's changes to Telescope and Mason do not apply here.** Leave them out. If one fixes something `snacks.nvim` does here too, look at `snacks.lua`.
- **Start Neovim once with the merged files,** because nothing else tests them. Do it in a container, or with a separate `NVIM_APPNAME`, so the configuration in use stays as it is. The first start installs the plug-ins; the second must show no message. Open a file in a Git repository too: some plug-ins only start then.
