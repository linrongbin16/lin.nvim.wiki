# MacOS/Linux

```bash
git clone https://github.com/linrongbin16/lin.nvim ~/.nvim && cd ~/.nvim && ./install.sh
```

## Support Platforms

The **install.sh** installs third-party dependencies with system package manager if not exist. The supported platforms are:

- Debian/Ubuntu based Linux: use `apt` as installer. Notice Windows WSL2 will also be detected as Ubuntu.
- Fedora/Centos based Linux: use `dnf` as installer.
- ArchLinux based Linux: use `pacman` as installer.
- MacOS: use `brew` as package installer, please install [Xcode](https://guide.macports.org/chunked/installing.html) and [homebrew](https://brew.sh/) as pre-requirements.
- Other *NIX systems such as gentoo, bsd are not supported yet.

# Windows

# Upgrade & Uninstall