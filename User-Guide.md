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

- `<Leader>nt` 🄽 - Toggle file explorer by `:Neotree<CR>`.
- `<Leader>ud` 🄽 - Toggle undo-tree by `:UndotreeToggle<CR>`.
- `<Leader>ar` 🄽 - Toggle structure/symbols outlines by `:AerialToggle!<CR>`.
- `<Leader>sw` 🄽 - Switch between C/C++ header and source by `:ClangdSwitchSourceHeader<CR>` (only enabled when clangd attached).
- `<Leader>lg` 🄽 - Open lazygit by `:Lazygit<CR>`.
- `<Leader>mp` 🄽 - Open markdown preview by `:MarkdownPreview<CR>`.
- `<Leader>tt` 🄽 - Toggle float terminal by `:ToggleTerm<CR>`.
- `<Leader>ms` 🄽 - Open lsp server manager by `:Mason<CR>`.
- `<Leader>lz` 🄽 - Open plugin manager by `:Lazy<CR>`.
- `<Leader>wk` 🄽 - Open key binding cheat sheet by `:WhichKey` (normal mode), `:WhichKey '' v` (visual mode), `:WhichKey '' i` (insert mode).
- `<Leader>ng` 🄽 - Generate document/annotation by `:Neogen<CR>`.

## Vim Keys

1. Save file

   - `<Leader>ww` 🄽 - Save file without formatting, e.g. `:noa w<CR>`.

2. Quit

   - `<Leader>qt` 🄽 - `:quit<CR>`.
   - `<Leader>qT` 🄽 - `:quit!<CR>`.
   - `<Leader>qa` 🄽 - `:qall<CR>`.
   - `<Leader>qA` 🄽 - `:qall!<CR>`.

3. Folding

   - `<Leader>zz` 🄽 - Toggle folding.

4. Copy/paste across difference instances

   > Copy/paste across different Neovim instances through a remote ssh could be difficult, here introduce two shortcuts using local cache:

   - `<Leader>yy` 🅇 - Copy visual selected to `~/.nvim/.copypaste`.
   - `<Leader>pp` 🄽 - Paste from `~/.nvim/.copypaste` to current cursor.

# UI

## File Explorer

Supported by [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim).
Here're some most useful keys:

1. Operation

   - `a` (default) 🄽 - Create a file/directory, add trailing slash `/` (or backslash `\\` on Windows) to create a directory. You can also use `A` (default) to create a directory without slash.
   - `d` (default) 🄽 - Moving to trash can. You can also use `D` to delete, e.g. `rm`.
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

## Tabline/Buffers

Supported by [bufferline.nvim](https://github.com/akinsho/bufferline.nvim) and [vim-bbye](https://github.com/moll/vim-bbye).
Here're some most useful keys:

1. Navigation

   - `<Leader>1` ~ `<Leader>9`, `<Leader>0` 🄽 - Go to buffer-1 ~ buffer-9, and the last buffer.
   - `]b`/`[b` 🄽 - Go to next(👉)/previous(👈) buffer.
   - `<Leader>bd`/`<Leader>bD` 🄽 - Close current buffer by `:Bdelete`, or forcibly by `:Bdelete!`.

2. Move/re-order

   - `<Leader>.`/`<Leader>,` 🄽 - Move/re-order current buffer to next(👉)/previous(👈) position.

3. Mouse

   - `<LeftMouse>` 🄽 - Go to target buffer.
   - `<RightMouse>` 🄽 - Close target buffer.

## Highlight Words

Supported by [vim-mark](https://github.com/inkarkat/vim-mark) (please check out [Features - Highlight words](https://github.com/linrongbin16/lin.nvim/wiki/Features#highlight-words)).

- `<Leader>mk` 🄽 🅅 - Toggle highlight mark on cursor word.
- `<Leader>mK` 🄽 - Clear all highlight marks.
- `<Leader>mn` 🄽 - Navigate to next(👇) highlight mark.
- `<Leader>mN` 🄽 - Navigate to previous(👆) highlight mark.

## GUI Font

Patched-font [Hack Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts/releases) is used by default. Please configure GUI font in [cfg/other.vim](https://github.com/linrongbin16/lin.nvim/blob/42b4c5ca0726608e77ea01303b15b6d75f679921/cfg/other.vim#L2).

# IDE Features

> Note: please checkout [LSP Management](https://github.com/linrongbin16/lin.nvim/wiki/LSP-Management) for detailed lsp servers configuration.

## Auto-Complete

Supported by [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) and its sources.

- `<C-n>`/`<Down>` 🄸 - Navigate to next(👇) suggestion.
- `<C-p>`/`<Up>` 🄸 - Navigate to previous(👆) suggestion.
- `<C-u>`/`<C-d>` 🄸 - Scroll up(👆)/down(👇) the suggestion docs.
- `<TAB>`/`<CR>` 🄸 - Confirm current suggestion.
- `<ESC>`/`<C-[>` 🄸 - Close suggestion.
- `<C-f>`/`<C-b>` 🄸 - Navigate to next(👉)/previous(👈) snippet placeholder.

## Symbol Navigation

- `gd` 🄽 - Go to definitions. You can also use `gD` to go to declarations.
- `gr` 🄽 - Go to references.
- `gi` 🄽 - Go to implementations.
- `gt` 🄽 - Go to type definitions.

And there will popup a preview window, supported by [glance.nvim](https://github.com/DNLHC/glance.nvim) (please check out [Features - Symbol navigation](https://github.com/linrongbin16/lin.nvim/wiki/Features#symbol-navigation)).

While in the preview window, here're some most useful keys:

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

# Search

Supported by [fzf.vim](https://github.com/junegunn/fzf.vim) and [fzfx.vim](https://github.com/linrongbin16/fzfx.vim) (please check out [Features - Global search (on both files and text)](https://github.com/linrongbin16/lin.nvim/wiki/Features#global-search-on-both-files-and-text)).

Here're some most useful keys:

- `<C-l>` 🄽 - Toggle preview.
- `<C-t>` 🄽 - Open in new tab.
- `<C-s>` 🄽 - Open in split.
- `<C-v>` 🄽 - Open in vsplit.

## Live Grep

- `<Space>l` 🄽 🅇 - Live grep, respect ignored and hidden files. You can also search visual selected.

   > Add `--` flag to append additional options to `rg`, for example: `lin -- --iglob *.lua` to search on only lua files.

- `<Space>ul` 🄽 🅇 - Unrestricted (`--no-ignore --hidden`) live grep. You can also search visual selected.
- `<Space>wl` 🄽 - Live grep by cursor word, respect ignored and hidden files.
- `<Space>uwl` 🄽 - Unrestricted (`--no-ignore --hidden`) live grep by cursor word.
- `<Space>rl` 🄽 - Resume last live grep, include all above variants.

## Find Files

- `<Space>f` 🄽 - Search files, respect ignored and hidden files. You can also search visual selected.
- `<Space>uf` 🄽 - Unrestricted (`--no-ignore --hidden`) search files. You can also search visual selected.
- `<Space>wf` 🄽 - Search files by cursor word, respect ignored and hidden files.
- `<Space>uwf` 🄽 - Unrestricted (`--no-ignore --hidden`) search files by cursor word.
- `<Space>rf` 🄽 - Resume last file searching, include all above variants.

## Buffers

- `<Space>b` 🄽 - Search buffers.

## Git

- `<Space>gf` 🄽 - Search git files.
- `<Space>gc` 🄽 - Search git commits.
- `<Space>gbc` 🄽 - Search git commits on current buffer.
- `<Space>gbr` 🄽 - Search git branches.
- `<Space>gs` 🄽 - Search git status.

## Vim

- `<Space>yh` 🄽 - Search yank ring history.
- `<Space>cm` 🄽 - Search vim commands.
- `<Space>tg` 🄽 - Search vim tags.
- `<Space>ch` 🄽 - Search vim commnd history.
- `<Space>sh` 🄽 - Search vim search history.
- `<Space>mk` 🄽 - Search vim marks.
- `<Space>km` 🄽 - Search vim key mappings.

# Editing Improvements

## Key Bindings

Supported by [which-key.nvim](https://github.com/folke/which-key.nvim).

Here're some most useful keys:

- `<Leader>wk` 🄽 - Open which-key by `:WhichKey `.

## Git Integration

- `]c`/`[c` 🄽 - Go to next(👇)/previous(👆) git hunk in current buffer.
- `<Leader>lg` 🄽 - Open lazygit in terminal.
- `<Leader>gb` 🄽 - Toggle git blame info on current line.
- `<Leader>gl`/`<Leader>gL` 🄽 🅇 - Copy git link to clipboard, or open in default browser.

## Cursor Motion

There're two cursor motion modes supported by [leap.nvim](https://github.com/ggandor/leap.nvim) and [hop.nvim](https://github.com/phaazon/hop.nvim).

For leap, key mappings are defined via the default configs, here're some most useful keys:

- `s`/`S` 🄽 - Jump forward(👇)/backward(👆).
- `x`/`X` 🅇 - Jump forward(👇)/backward(👆).

For hop, key mappings are defined according to its predecessor [vim-easymotion](https://github.com/easymotion/vim-easymotion):

- `<Leader>f{char}` 🄽 🅇 - Move forward(👇) by a single `{char}`.
- `<Leader>F{char}` 🄽 🅇 - Move backward(👆) by a single `{char}`.
- `<Leader>s{char}{char}` 🄽 🅇 - Move forward(👇) by two consequent `{char}{char}`.
- `<Leader>S{char}{char}` 🄽 🅇 - Move backward(👆) by two consequent `{char}{char}`.

And improved `jk` like line-wise movements:

- `<Leader>j` 🄽 🅇 - Move down(👇) by lines.
- `<Leader>k` 🄽 🅇 - Move up(👆) by lines.

## Easier Comment

Supported by [Comment.nvim](https://github.com/numToStr/Comment.nvim).

## Easier Repeat

Better repeat(.) operation, supported by [vim-repeat](https://github.com/tpope/vim-repeat).

## Easier Surroundings (on quotes/brackets)

Supported by [nvim-surround](https://github.com/kylechui/nvim-surround).

## Easier Matching (by brackets/parentheses/HTML tags)

Supported by [vim-matchup](https://github.com/andymass/vim-matchup).

## Auto-pair & Close-tag

Supported by [nvim-autopairs](https://github.com/windwp/nvim-autopairs) and [vim-closetag](https://github.com/alvan/vim-closetag).