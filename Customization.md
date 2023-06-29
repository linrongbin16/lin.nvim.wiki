The structure of this config:

![image](https://github.com/linrongbin16/lin.nvim/assets/6496887/ef6ba947-1c84-4109-ab2c-c64ed4b76792)

- Config entry: [init.vim](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/init.vim#L1), it loads all components for nvim.
- Basic config: [cfg/basic.vim](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/cfg/basic.vim#L1), sensible config (even works for vim).
- Plugins list: [lua/cfg/plugins.lua](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/lua/cfg/plugins.lua#L1), used by [lazy.nvim](https://github.com/folke/lazy.nvim), it loads all plugins for nvim.
- Specific plugin configs: [repo/$org/$repo/*.vim](https://github.com/linrongbin16/lin.nvim/tree/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/repo/kkoomen/vim-doge) or [lua/repo/$org/$repo/*.lua](https://github.com/linrongbin16/lin.nvim/tree/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/lua/repo/akinsho/bufferline-nvim).
   - [config.{lua,vim}](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/lua/repo/akinsho/bufferline-nvim/config.lua), plugin's configs, while plugin been loaded.
   - [init.{lua,vim}](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/repo/kkoomen/vim-doge/init.vim#L1), plugin's global variables(g:xxx), before plugin been loaded.
   - [keys.lua](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/lua/repo/akinsho/bufferline-nvim/keys.lua), plugin's key maps, for lazy load plugins.
- Lsp config: [lua/cfg/lsp/*.lua](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/lua/cfg/lsp/basic.lua#L1), lsp configs.
- Color schemes: [cfg/color.vim](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/cfg/color.vim#L1), color schemes.
- Other settings: [cfg/other.vim](https://github.com/linrongbin16/lin.nvim/blob/d9cc82f4b17ed4b858e8181812a783d3ab8f3716/cfg/other.vim#L1), GUI font, global key maps, etc.