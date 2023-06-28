# MacOS/Linux

```bash
git clone https://github.com/linrongbin16/lin.nvim ~/.nvim && cd ~/.nvim && ./install.sh
```

## Support Platforms

The **install.sh** installs third-party dependencies with system package manager if not exist. The supported platforms are:

- Debian/Ubuntu based Linux: use `apt` as installer. Notice Windows WSL2 will also be detected as Ubuntu.
- Fedora/Centos based Linux: use `dnf` as installer.
- ArchLinux based Linux: use `pacman` as installer.
- MacOS: use `brew` as package installer, please install [Xcode](https://developer.apple.com/xcode/) and [homebrew](https://brew.sh/) as pre-requirements.
- Other *NIX systems such as gentoo, bsd are not supported yet.

## Third-party Dependencies

- [Git](https://git-scm.com/).
- [Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim).
- Programming languages:
  - C/C++ toolchain([clang](https://clang.llvm.org/)/[gcc](https://gcc.gnu.org/), [make](https://www.gnu.org/software/make/), [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/), [autoconf](https://www.gnu.org/software/autoconf/), [automake](https://www.gnu.org/software/automake/) and [cmake](https://cmake.org/)).
  - [Rust](https://www.rust-lang.org/) and modern commands: [rg](https://github.com/BurntSushi/ripgrep), [fd](https://github.com/sharkdp/fd), [bat](https://github.com/sharkdp/bat).
  - [Python3](https://www.python.org/)(python2 is not supported) and [pynvim](https://pypi.org/project/pynvim/) package.
  - [Node.js](https://nodejs.org/) and [neovim](https://www.npmjs.com/package/neovim) package.
  - Download tools: [curl](https://curl.se/), [wget](https://www.gnu.org/software/wget/).
  - Unzip tools: [unzip](https://linux.die.net/man/1/unzip), [gzip](https://www.gnu.org/software/gzip/), [7-zip](https://www.7-zip.org/).
  - Tags: [universal-ctags](https://github.com/universal-ctags/ctags).
  - Patched-fonts: [hack nerd font](https://github.com/ryanoasis/nerd-fonts/releases/latest).

# Windows

# Upgrade & Uninstall