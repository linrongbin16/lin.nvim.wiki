Unlike [coc.nvim](https://github.com/neoclide/coc.nvim), there's no such all-in-one framework in Neovim's world.

But with the help of [nvim-cmp](https://github.com/hrsh7th/nvim-cmp), [mason.nvim](https://github.com/williamboman/mason.nvim), [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim), [neoconf.nvim](https://github.com/folke/neoconf.nvim) and several other plugins, managing lsp servers is just a piece of cake now.

## Plugins List

To bring lsp based auto-complete to user, quite a few plugins are assembled:


### [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)

Infrastructure for neovim lsp configurations, pre-requirement for all other lsp plugins.

### [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)

Auto-complete engine, it collects complete sources from other extensions, then provides suggestions when user typing:

- [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp): collect from lsp servers.
- [cmp-buffer](https://github.com/hrsh7th/cmp-buffer): collect from vim buffers.
- [cmp-async-path](https://github.com/FelipeLema/cmp-async-path): collect from filesystem path.
- [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline): collect from vim command-line.
- [LuaSnip](https://github.com/L3MON4D3/LuaSnip) and [cmp_luasnip](https://github.com/saadparwaiz1/cmp_luasnip): collect from snippet.

### [mason.nvim](https://github.com/williamboman/mason.nvim)

Lsp server management: install, remove and update. Usually you need to manually maintain lsp servers for programming language (`clangd`, `pyright`, `jsonls`, etc).

But with this plugin, now you can just type `:Mason` to finish all these things.

### [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim)

Fill the gap between `mason.nvim` and `nvim-lspconfig.nvim`. With this plugin, now you can:

1. Ensure some lsp servers installed (please checkout [williamboman/mason-lspconfig-nvim/ensure_installed_sample.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/williamboman/mason-lspconfig-nvim/ensure_installed_sample.lua)).
2. Avoid duplicated default setup handlers, e.g. `require('lspconfig')[server_name].setup()` (please checkout [williamboman/mason-lspconfig-nvim/setup_handlers_sample.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/williamboman/mason-lspconfig-nvim/setup_handlers_sample.lua)).

### [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim)

Provide extra formatter/linter/code actions/diagnostics by injecting lsp server, with its sources.

Sometimes just a lsp server is not enough, for example `pyright` doesn't provide formatters, while `black` and `isort` cannot be registered as a lsp server. In this case, we can register them as null-ls sources, thus format code through language protocols. Others such as `pylint`, `eslint`, `prettier`, `grammarly` are the same.

### [mason-null-ls.nvim](https://github.com/jay-babu/mason-null-ls.nvim)

Let `null-ls.nvim` use packages from `mason.nvim`, With this plugin, now you can:

1. Ensure `null-ls.nvim` sources installed via `mason.nvim` (please checkout [jay-babu/mason-null-ls-nvim/ensure_installed_sample.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/jay-babu/mason-null-ls-nvim/ensure_installed_sample.lua)).
2. Automatically register them as `null-ls.nvim` sources (please checkout [jay-babu/mason-null-ls-nvim/setup_handlers_sample.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/jay-babu/mason-null-ls-nvim/setup_handlers_sample.lua)).

### [Neoconf.nvim](https://github.com/folke/neoconf.nvim)

Configure lsp servers like [coc.nvim](https://github.com/neoclide/coc.nvim), also provide project-wise lsp configurations.

The global configuration is [neoconf.json](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/neoconf_sample.json).

> There're more UI improvement plugins leave to you to find out.

## Configuration

Usually all you need to install a lsp server is simply by one-line command `:Mason` (or `:LspInstall`/`:NullLsInstall`), and that's all!

But in case you want more control on lsp server, please check out the following sections.

### LSP Server

1. Ensure installed
   
   To ensure a lsp server installed, configure the file [williamboman/mason-lspconfig-nvim/ensure_installed.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/williamboman/mason-lspconfig-nvim/ensure_installed_sample.lua). Here's an example:
   ```lua
   local ensure_installed = {
     "lua_ls", -- lua
     "vimls", -- vim
     "jsonls", -- json
   }
   return ensure_installed
   ```

2. Customize LSP server
   
   To customize a LSP server, configure the file [williamboman/mason-lspconfig-nvim/setup_handlers.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/williamboman/mason-lspconfig-nvim/setup_handlers_sample.lua). Here's an example:

   ```lua
   local lspconfig = require("lspconfig")
   local lsp_setup_helper = require("builtin.utils.lsp_setup_helper")
   local setup_handlers = {
     -- Default setup.
     function(server)
       lspconfig[server].setup({
         on_attach = lsp_setup_helper.on_attach,
       })
     end,
     -- Custom setup.
     jsonls = function()
       lspconfig["jsonls"].setup({
         settings = {
           json = {
             schemas = require("schemastore").json.schemas(),
             validate = { enable = true },
           },
         },
         on_attach = lsp_setup_helper.on_attach,
     })
     end,
   }
   return setup_handlers
   ```

   > Warning: remember to add `require("builtin.utils.lsp_setup_helper").on_attach` to each setup `on_attach` option, to make sure the [barbecue winbar](https://github.com/utilyre/barbecue.nvim) and [lsp formatter](https://github.com/linrongbin16/lspformatter.nvim) working correctly.

### Null-ls Source

1. Ensure installed
   
   To ensure a null-ls source installed, configure the file [jay-babu/mason-null-ls-nvim/ensure_installed.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/jay-babu/mason-null-ls-nvim/ensure_installed_sample.lua). Here's an example:

   ```lua
   local ensure_installed = {
     "black", -- python formatter
     "isort",
     "markdownlint", -- markdown lint
     "stylua", -- lua formatter
     "prettier", -- js/ts formatter
     "eslint", -- js/ts lint
   }
   return ensure_installed
   ```

2. Customize null-ls source setup

   To customize a null-ls source setup, configure the file [jay-babu/mason-null-ls-nvim/setup_handlers.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/jay-babu/mason-null-ls-nvim/setup_handlers_sample.lua). Here's an example:

   ```lua
   local null_ls = require("null-ls")
   local setup_handlers = {
     -- Custom setup.
     stylua = function(source, methods)
       null_ls.register(null_ls.builtins.formatting.stylua)
     end,
   }
   return setup_handlers
   ```

### Nvim-lspconfig

For those lsp servers cannot be installed via `mason.nvim`, we have to manually install and setup them in the file [neovim/nvim-lspconfig/setup_handlers.lua](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/lua/configs/neovim/nvim-lspconfig/setup_handlers_sample.lua). Here's an example:

```lua
local lsp_setup_helper = require("builtin.utils.lsp_setup_helper")
local setup_handlers = {
    ["flow"] = { on_attach = lsp_setup_helper.on_attach },
}
return setup_handlers
```

> The LSP server `flow` is shipped with the `flow` cli, it doesn't exist in mason.

### Format on Save

There's a conflict issue when multiple lsp servers trying to format code on save, which can damage the text content.

For example:

1. When writing lua, use `lua_ls` as language server, `stylua` as code formatter. Both of them support the `textDocument/formatting` protocol, and the format on save is always running asynchronous, thus there's no guarantee which format result is coming first. 
2. This is the same for `jsonls` (as language server) and `prettier` (as code formatter).

In this case, you can use [neoconf.json](https://github.com/linrongbin16/lin.nvim/blob/744e4c7fd9e0c55630a4881279eefe671bfcee43/neoconf_sample.json#L21) to disable some lsp server formatters:

```jsonc
{
    "lspconfig": {
        "lua_ls.Lua.format.enable": false, // use stylua formatter
        "jsonls.json.format.enable": false // use prettier formatter
    }
}
```

## Reference

- [nvim-lspconfig - LSP configurations](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md) for all LSP configurations.
- [nvim-lspconfig - recommended specific language plugins](https://github.com/neovim/nvim-lspconfig/wiki/Language-specific-plugins) for enhancements for specific languages.
- [mason.nvim - Mason Package Index](https://github.com/williamboman/mason.nvim/blob/main/PACKAGES.md) for full LSP servers list.
- [mason-lspconfig.nvim - Available LSP servers](https://github.com/williamboman/mason-lspconfig.nvim#available-lsp-servers) for available mason LSP servers list.
- [null-ls - BUILTINS](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) for all null-ls builtin configs.
