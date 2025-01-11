# Prerequisites
Make sure you have ocaml (>= 5.0), opam already installed in your system and using an opam switch already created.

# Installing the LSP
First things first. Install the language server for ocaml (`ocamllsp`) using **Mason**. Optionally, I recommend also installing merlin via opam.

# Configuration
Add this line to the beginning of `lua/config/lspsettings.lua` file in the config (if not already present), - 
```lua
local _, lsp = pcall(require, 'lspconfig')
```

And, then paste the following code, in the end of the file, - 
```lua
lspconfig.ocamllsp.setup {
    cmd = { "ocamllsp", "--stdio" },
    filetypes = { "ocaml", "ocaml.menhir", "ocaml.interface", "ocaml.ocamllex", "reason", "dune" },
    root_dir = lsp.util.root_pattern("*.opam", "esy.json", "package.json", ".git", "dune-project", "dune-workspace"),
    capabilities = lsp_capabilities,
}
```

# Observation
If you study the code, you will understand, the ocamllsp needs a file/directory (at the project root) to be specified which it will find and detect when being attached to the buffer. It is required, without a root pattern, the `ocamllsp` won't work/start.

This is the reason when most of the people try to set up autocomplete for ocaml in neovim they don't understand why the LSP is NOT starting. They just try to use their default setup for `ocamllsp` which doesn't work because it needs to be setup separately with the root pattern being explicitly specified.

I hope this helps and now you are able to successfully setup autocomplete for ocaml in Efficienvim. Good day!