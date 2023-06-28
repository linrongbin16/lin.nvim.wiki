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

### Save File

- `<Leader>ww` 🄽 - Save file without formatting, e.g. `:noa w<CR>`.

### Quit

- `<Leader>qt` 🄽 - `:quit<CR>`.
- `<Leader>qT` 🄽 - `:quit!<CR>`.
- `<Leader>qa` 🄽 - `:qall<CR>`.
- `<Leader>qA` 🄽 - `:qall!<CR>`.

### Folding

- `<Leader>zz` 🄽 - Toggle folding.

### Copy/paste Across Difference Instances

> Copy/paste across different Neovim instances through a remote ssh could be difficult, here introduce two shortcuts using local cache:

- `<Leader>y` 🅇 - Copy selected text to `~/.nvim/.copypaste`.
- `<Leader>p` 🄽 - Paste from `~/.nvim/.copypaste` to current cursor.

# UI

## File Explorer

Supported by [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim).
Here're some most useful keys:

### Operation

- `a` (default) 🄽 - Create a file/directory, add trailing slash `/` (or backslash `\\` on Windows) to create a directory. You can also use `A` (default) to create a directory without slash.
- `d` (default) 🄽 - Delete.
- `c` (default) 🄽 - Copy.
- `x` (default) 🄽 - Cut.
- `p` (default) 🄽 - Paste from previously `c`/`x`.
- `r`/`m` (default) 🄽 - Rename/move a file/directory.
- `R` (default) 🄽 - Refresh.
- `P` (old) => `<C-l>` (new) 🄽 - Toggle preview.

### Edit

- `C`/`<space>` (old) => `h` (new) 🄽 - Collapse current directory.
- `w` (old) => `l` (new) 🄽 - Expand directory or open file. You can also use `o`/`Enter` (default) to open file.
- `z` (old) => `E`/`W` (new) 🄽 - Expand/Close all directories.
- `S` (old) => `<C-w>s` (new) 🄽 - Open file in split.
- `s` (old) => `<C-w>v` (new) 🄽 - Open file in vsplit.
- `t` (old) => `<C-w>t` (new) 🄽 - Open file in new tab.

### Other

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

### Navigation

- `<Leader>1` ~ `<Leader>9`, `<Leader>0` 🄽 - Go to buffer-1 ~ buffer-9, and the last buffer.
- `]b`/`[b` 🄽 - Go to next(👉)/previous(👈) buffer.
- `<Leader>bd`/`<Leader>bD` 🄽 - Close current buffer by `:Bdelete`, or forcibly by `:Bdelete!`.

### Move/Re-order

- `<Leader>.`/`<Leader>,` 🄽 - Move/re-order current buffer to next(👉)/previous(👈) position.

### Mouse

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