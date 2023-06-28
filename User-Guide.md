# Term

In this section, vim editing modes are specified with:

- 🄽 - Normal mode.
- 🅅 - Visual/select mode.
- 🅇 - Visual mode.
- 🅂 - Select mode.
- 🄾 - Operator-pending mode.
- 🄸 - Insert mode.
- 🄻 - Command-line mode.

Meta-key (_M_), alt-key (_A_) on Windows/Linux, and command-key (_D_) on macOS are collectively represented by:

- _M_

# Global Keymaps

## Ctrl/Cmd+? Keys

Ctrl/cmd+? follows the classic editors' behavior under Windows:

- `<C-a>`/`<D-a>` 🄽 🅅 🄸 - Select all.
- `<C-c>`/`<D-c>` 🄽 🅅 🄸 - Copy to clipboard.
- `<C-x>`/`<D-x>` 🄽 🅅 🄸 - Cut to clipboard.
- `<C-v>`/`<D-v>` 🄽 🅅 🄸 - Paste from clipboard.
- `<C-s>`/`<D-s>` 🄽 🅅 🄸 - Save file.
- `<C-y>`/`<D-y>` 🄽 🅅 🄸 - Redo.
- `<C-z>`/`<D-z>` 🄽 🅅 🄸 - Undo.
- `<C-q>`(new) 🄽 - Block-wise visual select, same as vim's original ctrl+v (mapped to paste).

For macOS, ctrl+? works at the same time.

## Plugin Keys

- `<Leader>tr` 🄽 - Toggle file explorer by `:Neotree<CR>`.
- `<Leader>ud` 🄽 - Toggle undo-tree by `:UndotreeToggle<CR>`.
- `<Leader>ol` 🄽 - Toggle structure outlines(tags) by `:Vista!!<CR>`.
- `<Leader>sw` 🄽 - Switch between C/C++ header and source by `:ClangdSwitchSourceHeader<CR>` (only enabled when clangd attached).
- `<Leader>mp` 🄽 - Open markdown preview by `:MarkdownPreview<CR>`.
- `<Leader>tm` 🄽 - Toggle float terminal by `:ToggleTerm<CR>`.
- `<Leader>ms` 🄽 - Open lsp server manager by `:Mason<CR>`.
- `<Leader>lz` 🄽 - Open plugin manager by `:Lazy<CR>`.
- `<Leader>wk` 🄽 - Open key binding cheat sheet by `:WhichKey` (normal mode), `:WhichKey '' v` (visual mode), `:WhichKey '' i` (insert mode).
- `<Leader>gd` 🄽 - Generate document(annotation) by `:DogeGenerate<CR>`.

## Vim Keys

1. Save File

   - `<Leader>ww` 🄽 - Save file without formatting, e.g. `:noa w<CR>`.

2. Quit

   - `<Leader>qt` 🄽 - `:quit<CR>`.
   - `<Leader>qT` 🄽 - `:quit!<CR>`.
   - `<Leader>qa` 🄽 - `:qall<CR>`.
   - `<Leader>qA` 🄽 - `:qall!<CR>`.

3. Folding

   - `<Leader>zz` 🄽 - Toggle folding.

4. Copy/paste Across Difference Instances

   > Copy/paste across different Neovim instances through a remote ssh could be difficult, here introduce two shortcuts using local cache:

   - `<Leader>y` 🅇 - Copy selected text to `~/.nvim/.copypaste`.
   - `<Leader>p` 🄽 - Paste from `~/.nvim/.copypaste` to current cursor.

# UI

## File Explorer

Supported by [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim).
Here're some most useful keys:

1. Operation

   - `a` (default) 🄽 - Create a file/directory, add trailing slash `/` (or backslash `\\` on Windows) to create a directory. You can also use `A` (default) to create a directory without slash.
   - `d` (default) 🄽 - Delete.
   - `c` (default) 🄽 - Copy.
   - `x` (default) 🄽 - Cut.
   - `p` (default) 🄽 - Paste from previously `c`/`x`.
   - `r`/`m` (default) 🄽 - Rename/move a file/directory.
   - `R` (default) 🄽 - Refresh.
   - `P` (old) => `<C-l>` (new) 🄽 - Toggle preview.

2. Edit

   - `C`/`<space>` (old) => `h` (new) 🄽 - Collapse current directory.
   - `w` (old) => `l` (new) 🄽 - Expand directory or open file. You can also use `o`/`Enter` (default) to open file.
   - `z` (old) => `E`/`W` (new) 🄽 - Expand/Close all directories.
   - `S` (old) => `<C-w>s` (new) 🄽 - Open file in split.
   - `s` (old) => `<C-w>v` (new) 🄽 - Open file in vsplit.
   - `t` (old) => `<C-w>t` (new) 🄽 - Open file in new tab.

3. Other

   - `/` (old) => `f` (changed) 🄽 - Filter files.
   - `<C-x>` (old) => `<C-f>` (new) 🄽 - Clear files filter. `#` (default) is removed.
   - `e` (old) => `<Leader>.`/`<Leader>,` (new) 🄽 - Resize explorer width bigger/smaller.
   - `]c`/`[c` (new) 🄽 - Go to next(👇)/previous(👆) git item.
   - `q` (default) 🄽 - Quit.
   - `?` (default) 🄽 - Toggle help.

For full key mappings, please refer to neo-tree's [default-mappings](https://github.com/nvim-neo-tree/neo-tree.nvim/blob/v2.x/lua/neo-tree/defaults.lua).

## Tabline/Bufferline

Supported by [bufferline.nvim](https://github.com/akinsho/bufferline.nvim) and [vim-bbye](https://github.com/moll/vim-bbye).
Here're some most useful keys:

1. Navigation

   - `<Leader>1` ~ `<Leader>9`, `<Leader>0` 🄽 - Go to buffer-1 ~ buffer-9, and the last buffer.
   - `]b`/`[b` 🄽 - Go to next(👉)/previous(👈) buffer.
   - `<Leader>bd`/`<Leader>bD` 🄽 - Close current buffer by `:Bdelete`, or forcibly by `:Bdelete!`.

2. Move/Re-order

   - `<Leader>.`/`<Leader>,` 🄽 - Move/re-order current buffer to next(👉)/previous(👈) position.

3. Mouse

   - `<LeftMouse>` 🄽 - Go to target buffer.
   - `<RightMouse>` 🄽 - Close target buffer.

## Highlight Words

Supported by [vim-mark](https://github.com/inkarkat/vim-mark) (please check out [Features - Highlight words](https://github.com/linrongbin16/lin.nvim#highlight-words)).

- `<Leader>hw` 🄽 🅅 - Toggle highlight on cursor word.
- `<Leader>hW` 🄽 - Clear all highlight words.
- `<Leader>hn` 🄽 - Navigate to next(👇) highlight word.
- `<Leader>hN` 🄽 - Navigate to previous(👆) highlight word.

## GUI Font

Patched-font [Hack Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts/releases) is used by default. Please configure GUI font in [cfg/other.vim](https://github.com/linrongbin16/lin.nvim/blob/42b4c5ca0726608e77ea01303b15b6d75f679921/cfg/other.vim#L2).

# IDE Features

## Auto-Complete

Supported by [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) and its sources.

- `<C-n>`/`<Down>` 🄸 - Navigate to next(👇) suggestion.
- `<C-p>`/`<Up>` 🄸 - Navigate to previous(👆) suggestion.
- `<C-u>`/`<C-d>` 🄸 - Scroll up(👆)/down(👇) the suggestion docs.
- `<TAB>`/`<CR>` 🄸 - Confirm current suggestion.
- `<ESC>`/`<C-[>` 🄸 - Close suggestion.
- `<C-f>`/`<C-b>` 🄸 - Navigate to next(👉)/previous(👈) snippet placeholder.

## Symbol Navigation

Supported by [glance.nvim](https://github.com/DNLHC/glance.nvim) (please check out [Features - Symbol navigation](https://github.com/linrongbin16/lin.nvim#symbol-navigation)).

1. For list window (on the right)

   - `j`/`k` (default) and `<Down>`/`<Up>` (default) 🄽 - Navigate to next(👇)/previous(👆) item.
   - `<Tab>`/`<S-Tab>` (default) 🄽 - Navigate to next(👇)/previous(👆) group(by file).
   - `o`/`<Enter>` (default) 🄽 - Open item.
   - `s` (old) => `<C-w>s` (new) 🄽 - Open item in split.
   - `v` (old) => `<C-w>v` (new) 🄽 - Open item in vsplit.
   - `t` (old) => `<C-w>t` (new) 🄽 - Open item in new tab.
   - `<Leader>l` (old) => `<C-l>` (new) 🄽 - Go to preview window.
   - `q`/`Q`/`<Esc>` (default) 🄽 - Quit.

2. For preview window (on the left)

   - `<Tab>`/`<S-Tab>` (old) are removed. You need to go back to list window before jump to next/previous group.
   - `<Leader>l` (old) => `<C-l>` (new) 🄽 - Go back to list window.
   - `Q` (default) 🄽 - Quit.

For full key mappings list, please refer to glance's [default-mappings](https://github.com/DNLHC/glance.nvim).

## Symbol Helpers

- `K` 🄽 - Show hover information.
- `<C-k>` 🄽 - Show signature help.
- `<Leader>rn` 🄽 - Rename symbol.

## Code Format

Code format runs on file save asynchronous by default. To forcibly trigger code format:

- `<Leader>cf` 🄽 🅇 - Synchronously format code in current buffer (normal mode) or on visual selections (visual mode).

## Code Action

- `<Leader>ca` 🄽 🅇 - Run code actions under cursor (normal mode) or on visual selections (visual mode).

## Diagnostics

- `[d`/`]d` 🄽 - Go to previous(👆)/next(👇) diagnostic location.
- `[e`/`]e` 🄽 - Go to previous(👆)/next(👇) error location.
- `[w`/`]w` 🄽 - Go to previous(👆)/next(👇) warning location.
- `<Leader>ds` 🄽 - Show diagnostic under cursor.

> Configure these key mappings in [lua/cfg/lsp/basic.lua](https://github.com/linrongbin16/lin.nvim/blob/42b4c5ca0726608e77ea01303b15b6d75f679921/lua/cfg/lsp/basic.lua#L1).

# LSP Management

Unlike [coc.nvim](https://github.com/neoclide/coc.nvim), there's no such all-in-one framework in Neovim's world.

But with the help of [mason.nvim](https://github.com/williamboman/mason.nvim), [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim) and several other plugins, managing lsp servers is just a piece of cake now.

## Lsp Plugins Introduction

To bring lsp based auto-complete to user, quite a few plugins are assembled:

- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig): Lsp servers configurations. Neovim's builtin lsp still needs lots of configurations to be out-of-box, this is a pre-requirement for all other lsp plugins.
- [nvim-cmp](https://github.com/hrsh7th/nvim-cmp): Auto-complete engine. It collects completion sources from other extensions, and provides suggestions when user typing: [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp), [cmp-buffer](https://github.com/hrsh7th/cmp-buffer), [cmp-async-path](https://github.com/FelipeLema/cmp-async-path). [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline), [LuaSnip](https://github.com/L3MON4D3/LuaSnip) and [cmp_luasnip](https://github.com/saadparwaiz1/cmp_luasnip).
- [mason.nvim](https://github.com/williamboman/mason.nvim): Lsp server management(add/remove/update). Usually you need to manually maintain compiler/interpreter for a specific language, and setup them via nvim-lspconfig. With this plugin, you can use `:Mason` to do all these things.
- [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim): Working with mason, to ensure specific lsp servers installed and automatically setup them, to avoid duplicated `lspconfig[server].setup({...})`.
- [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim): Provide extra formatter/linter/codeActions/diagnostics by injecting lsp server, with its sources.

  > Sometimes a lsp server is not enough, for example `pyright` doesn't provide formatters, while `black` and `isort` cannot be registered as a lsp server. In this case, we need to register them as null-ls sources, thus format code through language protocols. So does `pylint`, `eslint`, `prettier`, `grammarly`, etc.

- [mason-null-ls.nvim](https://github.com/jay-babu/mason-null-ls.nvim): Working with null-ls and mason, to ensure null-ls sources installed via mason, and automatically setup null-ls sources.

There're more UI improvement plugins leave to you to find out.