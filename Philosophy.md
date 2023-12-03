# No Manual Installation

All done by one-line command (not for Windows now), and work out of the box.

# IDE Features

- Modern UI: file explorer, opened buffers, icons, etc.
- Colors and highlightings.
- Auto-complete.
- Global Search.
- Format on save.
- Diagnostics & lint.
- ...

> Most popurlar color schemes are picked (via [scripts](https://github.com/linrongbin16/lin.nvim.dev/tree/e58c6a848efa58de645376b986e6f914e60a88a2/colors)) from [vimcolorschemes.com/top](https://vimcolorschemes.com/top) and [awesome-neovim#colorscheme](https://www.trackawesomelist.com/rockerBOO/awesome-neovim/readme/#colorscheme), following below rules:
>
> - &ge; 500 stars.
> - Last commit in 3 year.
> - For multiple ports/variants, keep the one with more plugin supports, stars or updates.

# Focus

- Focus on and only on editing.
- Performant, even with tons of things.
- Neat and clean looks.

# Compatibility

No effort is spent on maintaining Neovim's backward compatibility, assume this config always running on the [latest stable neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim).

Try to support the most popular OS in the last 2 years (e.g. latest ubuntu-lts).

# Keymap

- Initial letter of each word as key mapping sequence.
- Same prefix for the same group of functionality.
- Fewer keys for higher frequency.
- Follow classic, popular behavior, or plugin author's recommendation.

Specifically, we have the below rules:

- `<Leader>` as a prefix for commands.
- Especially `<Space>` as a prefix for telescope/fzf commands.
- `g` as a prefix for LSP symbol navigations.
- `]`/`[` as prefix for next/previous navigations.
- `,`/`.`(or `<`/`>`) for right👉/left👈(or down👇/up👆) directions.
- Capitalized last letter as vim command bang, or lower frequency variant.