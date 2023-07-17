There are several hooks provided for user customization.

# Global Hooks

- [preinit.vim](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/preinit_sample.vim): Execute before loading Neovim entry [init.vim](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/init.vim). You can use the lua version [preinit.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/preinit_sample.lua) as well.
- [postinit.vim](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/postinit_sample.vim): Execute after loading Neovim entry [init.vim](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/init.vim). You can use the lua version [postinit.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/postinit_sample.lua) as well.
  - You can customize `guifont` here.

# Plugin Hooks

## Plugins List

- [plugins/users.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/plugins/users_sample.lua): You can add additional plugins here. It will be managed by [lazy.nvim](https://github.com/folke/lazy.nvim) along with builtin plugins [plugins/init.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/plugins/init.lua) and colorschemes [plugins/color.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/plugins/colors.lua).

In case you want to disable some of the embed plugins, please use:

- [user_plugins_blacklist.lua](https://github.com/linrongbin16/lin.nvim/blob/1471dd4882259bc3c59f11fc8aabd7d37df236a6/lua/user_plugins_blacklist_sample.lua#L1): The lazy plugin manager will disable items in this blacklist.

Or even you want to entirely replace the embed plugins with your own plugin list, please use:

- [user_plugins.lua](https://github.com/linrongbin16/lin.nvim/blob/4f387e8e1a3b12e395fd1bab2be2662afa46188f/lua/user_plugins_sample.lua): The lazy plugin manager will first detect this `user_plugins` lua module, if it's loaded successfully, it will skip the entire embed `plugins` lua module (include `plugins.color` and `plugins.users`).

## Plugin Configuration

Once you add a new plugin, you may also need to configure it:
- [init.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/airblade/vim-gitgutter/init.lua): The `init` plugin spec used by lazy (please checkout [Plugin Spec](https://github.com/folke/lazy.nvim#-plugin-spec)), load when lazy start. Usually it defines the global vim variables for a plugin. You can also use the vimscript version [init.vim](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/junegunn/fzf-vim/init.vim). To replace the existed init, you can add the [user_init.lua](https://github.com/linrongbin16/lin.nvim/blob/6537daef8722ce29aeb2cfb03fc82a3aaaf0c2af/lua/configs/SmiteshP/nvim-navic/user_init_sample.lua) or [user_init.vim](https://github.com/linrongbin16/lin.nvim/blob/6537daef8722ce29aeb2cfb03fc82a3aaaf0c2af/lua/configs/SmiteshP/nvim-navic/user_init_sample.vim), it's will replace the embed `init.lua` just like the `user_plugins.lua`.
- [config.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/DNLHC/glance-nvim/config.lua): The `config` plugin spec used by lazy, load before lazy loading the plugin. Usually it defines the `setup` for a lua plugin. You can also use the vimscript version `config.vim`. To replace the existed config, you can add the [user_config.lua](https://github.com/linrongbin16/lin.nvim/blob/6537daef8722ce29aeb2cfb03fc82a3aaaf0c2af/lua/configs/DNLHC/glance-nvim/user_config_sample.lua) or [user_config.vim](https://github.com/linrongbin16/lin.nvim/blob/6537daef8722ce29aeb2cfb03fc82a3aaaf0c2af/lua/configs/DNLHC/glance-nvim/user_config_sample.vim), it's will replace the embed `config.lua` just like the `user_plugins.lua`.
- [keys.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/airblade/vim-gitgutter/keys.lua): The `keys` plugin spec used by lazy, lazy will trigger the plugin lazy loading when you first use these keys (super helpful for lazy loading plugins and speed up the startup time). To replace the existed key mappings, you can add the [user_keys.lua](https://github.com/linrongbin16/lin.nvim/blob/6537daef8722ce29aeb2cfb03fc82a3aaaf0c2af/lua/configs/airblade/vim-gitgutter/user_keys_sample.lua), it's will replace the embed `keys.lua` just like the `user_plugins.lua`.

> Warning: plugin configurations are organized in the directory `lua/configs/{author}/{repository}`, since some plugins are named with `.nvim` suffix, and dot (`.`) are recognized as path delimiter in lua module.
> Thus you need to rename the `.` with `-` to solve this issue. For example the [DNLHC/glance.nvim config](https://github.com/linrongbin16/lin.nvim/tree/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/DNLHC/glance-nvim).

# LSP Server Management

> Before this section, please also check out [User Guide - LSP Management](https://github.com/linrongbin16/lin.nvim/wiki/User-Guide#lsp-management).

There are also several hooks for lsp server management:

For LSP servers:

- [mason-lspconfig-nvim/ensure_installed.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/williamboman/mason-lspconfig-nvim/ensure_installed_sample.lua): Used by `mason-lspconfig.nvim`, working with `mason.nvim`. It helps you auto install the LSP servers that you always need, thus you don't need to open `:Mason` window and manually install them.
- [mason-lspconfig-nvim/setup_handlers.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/williamboman/mason-lspconfig-nvim/setup_handlers_sample.lua): Used by `mason-lspconfig.nvim`, working with `mason.nvim`. It helps you auto configure the setup handlers for the LSP servers, thus you don't need to manually write all the `setup` methods for each LSP server.

For null-ls sources:

- [mason-null-ls-nvim/ensure_installed.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/jay-babu/mason-null-ls-nvim/ensure_installed_sample.lua): Used by `mason-null-ls.nvim`, working with `mason.nvim` and `null-ls.nvim`. It helps you auto install null-ls sources via mason, thus you don't need to open `:Mason` window and manually install them.
- [mason-null-ls-nvim/setup_handlers.lua](https://github.com/linrongbin16/lin.nvim/blob/f95777f26de2c27c6568862a14599bedc93a9cee/lua/configs/jay-babu/mason-null-ls-nvim/setup_handlers_sample.lua): Used by `mason-null-ls.nvim`, working with `mason.nvim` and `null-ls.nvim`. It helps you auto configure the setup handlers for the null-ls sources, thus you don't need to manually write all the `setup` methods for each null-ls source.