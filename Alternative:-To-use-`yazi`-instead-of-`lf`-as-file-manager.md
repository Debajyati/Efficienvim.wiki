```lua
    -- call yazi within Neovim
    {
      "mikavilpas/yazi.nvim",
      event = "VeryLazy",
      keys = {
        -- 👇 in this section, choose your own keymappings!
        {
          "<leader>fe",
          "<cmd>Yazi<cr>",
          desc = "Open yazi at the current file",
        },
        {
          -- Open in the current working directory
          "<leader>cw",
          "<cmd>Yazi cwd<cr>",
          desc = "Open the file manager in nvim's working directory" ,
        },
      },
    },
```
Use This snippet(Or go through the docs of [yazi.nvim](https://github.com/mikavilpas/yazi.nvim) plugin) to be able to use yazi seamlessly within neovim.
If want to use this plugin I would recommend to replace the `lf.vim` plugin with this one in your config.