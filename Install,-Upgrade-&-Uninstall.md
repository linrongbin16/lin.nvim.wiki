# MacOS/Linux

```bash
git clone https://github.com/linrongbin16/lin.nvim ~/.nvim && cd ~/.nvim && ./install.sh
```

And that's all of it.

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
  - C/C++ toolchain: [clang](https://clang.llvm.org/)/[gcc](https://gcc.gnu.org/), [make](https://www.gnu.org/software/make/), [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/), [autoconf](https://www.gnu.org/software/autoconf/), [automake](https://www.gnu.org/software/automake/) and [cmake](https://cmake.org/).
  - [Rust](https://www.rust-lang.org/) and modern commands: [rg](https://github.com/BurntSushi/ripgrep), [fd](https://github.com/sharkdp/fd), [bat](https://github.com/sharkdp/bat).
  - [Python3](https://www.python.org/) (python2 is not supported) and [pynvim](https://pypi.org/project/pynvim/) package.
  - [Node.js](https://nodejs.org/) and [neovim](https://www.npmjs.com/package/neovim) package.
- Download tools: [curl](https://curl.se/), [wget](https://www.gnu.org/software/wget/).
- Unzip tools: [unzip](https://linux.die.net/man/1/unzip), [gzip](https://www.gnu.org/software/gzip/), [7-zip](https://www.7-zip.org/).
- Tags: [universal-ctags](https://github.com/universal-ctags/ctags).
- Patched-fonts: [hack nerd font](https://github.com/ryanoasis/nerd-fonts/releases/latest).

# Windows

> Please choose x86_64 for all below dependencies.

## Developer Mode

Enable [developer mode](https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development#activate-developer-mode) for Windows.

## Visual Studio

Install [Visual Studio](https://www.visualstudio.com/) with the below 2 components:

- .NET Desktop Development
- Desktop development with C++

![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/bca811b5-8b1a-42c0-9283-c38e75f2f06a)

## Git for Windows

Install [Git for Windows Setup](https://git-scm.com/downloads) with the below 3 options:

- In **Select Components**, select **Associate .sh files to be run with Bash**.
  
  ![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/aade2c99-4e84-4c5b-bfca-196ae80bd2ee)

- In **Adjusting your PATH environment**, select **Use Git and optional Unix tools from the Command Prompt**.
  
  ![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/07c21962-650a-45e9-bb31-a1bdd045e184)

- In **Configuring the terminal emulator to use with Git Bash**, select **Use Windows's default console window**.
  
  ![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/612abfc3-a3b7-40a0-8db0-7364264d7ad3)

After this step, `git.exe` and Linux built-in commands(such as `bash.exe`, `cp.exe`, `mv.exe`, `ls.exe`) will be available in `$env:PATH`.

## Third-party Dependencies

- [Neovim](https://github.com/neovim/neovim/releases/latest): add `nvim.exe` to `$env:PATH`.
- [CMake](https://github.com/Kitware/CMake/releases/latest): add `cmake.exe` to `$env:PATH`.
- [Python3](https://www.python.org/downloads/windows/): manually copy `python.exe` to `python3.exe`, then add `python3.exe` to `$env:PATH` (python3 Windows installer only provides `python.exe`).
- [Node.js](https://nodejs.org/en/download/): add `node.exe`, `npm.exe` to `$env:PATH`.
- [7-zip](https://www.7-zip.org/): add `7z.exe` to `$env:PATH`.
- [Universal-ctags](https://github.com/universal-ctags/ctags-win32/releases): add `ctags.exe`, `readtags.exe` to `$env:PATH`.
- [Rust](https://www.rust-lang.org/): add `rustc.exe`, `cargo.exe` to `$env:PATH`.

> Use a package manager([chocolatey](https://chocolatey.org/), [scoop](https://scoop.sh/)) can be a better choice, just make sure they're available in `$env:PATH`.

## Patched GUI Fonts

- [Hack Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts/releases).

## Run PowerShell Command

```powershell
git clone https://github.com/linrongbin16/lin.nvim $env:USERPROFILE\.nvim
cd $env:USERPROFILE\.nvim
.\install.ps1
```

## Notice

- If you are using WSL, `C:\Windows\System32\bash.exe` could lead you to WSL instead of the `bash.exe` from [Git for Windows](https://git-scm.com/). Make sure the git path is ahead of `C:\Windows\System32`, so git bash will be first detected (`wsl.exe` could connect to WSL as well so no need to worry about losing `C:\Windows\System32\bash.exe`).

   ![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/0b134183-93dd-4335-88e0-a8ed4e25970a)

- Disable Windows App alias `python.exe` and `python3.exe`, it could lead you to the Windows Store.

   ![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/5ee9afb4-2fdc-4d46-936c-bc347712fe63)

# Upgrade

1. Pull latest origin main and re-install.

   - For MacOS/Linux

     ```bash
     rm -rf ~/.nvim/lazy && rm -rf ~/.nvim/mason
     cd ~/.nvim && git pull origin main && ./install.sh
     ```

   - For Windows

     ```powetshell
     rm $env:USERPROFILE\.nvim\lazy
     rm $env:USERPROFILE\.nvim\mason
     cd $env:USERPROFILE\.nvim
     git pull origin main
     .\install.ps1
     ```

2. Open Neovim and upgrade plugins.
   ```vim
   :Lazy update
   ```

# Uninstall

Remove below directories:

- `~/.nvim` (`$env:USERPROFILE\.nvim` on Windows).
- `~/.config/nvim` (`$env:USERPROFILE\AppData\Local\nvim` on Windows), or check `:lua print(vim.fn.stdpath('config'))` in Neovim.
- `~/.local/share/nvim` (`$env:USERPROFILE\AppData\Local\nvim-data` on Windows), or check `:lua print(vim.fn.stdpath('data'))` in Neovim.