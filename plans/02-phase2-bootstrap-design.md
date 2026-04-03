# zvim - Phase 2 Bootstrap Configuration Design

**Date**: 2026-04-03
**Phase**: 2 of 6 (Bootstrap Configuration)
**Status**: Approved for Implementation Planning

---

## Context

This document specifies the design for **Phase 2: Bootstrap Configuration**. The bootstrap (`src/init.lua`) is the entry point that discovers/installs lazy.nvim and loads all configuration modules. It must be minimal, fast, and provide clear progress feedback during first-run setup.

**Why this matters**: This is the first file Neovim reads when starting up. A well-designed bootstrap means faster startup, easier debugging, and a clean separation between "core" and "feature" code.

---

## Design Decisions

### 1. Minimalist Bootstrap Philosophy

The bootstrap stays small (~80 lines) by deferring all feature work to modular config files:
- No colorscheme setup (handled by plugins module)
- No per-language LSP configuration (handled by `lsp/` submodules)
- No interactive features (Telescope, etc. load on-demand via events)

**Why**: Clean separation of concerns makes the codebase easier to understand and maintain long-term.

### 2. Official lazy.nvim Location

lazy.nvim is installed to `~/.local/share/nvim/lazy/nvim-lazy` if missing:
- Matches official lazy.nvim documentation
- Standard XDG-style path (`XDG_DATA_HOME`)
- Easy to clean independently from config files

**Why**: Follows community conventions, reduces confusion when users reference online tutorials.

### 3. Progress Feedback on First Run

When installing lazy.nvim during first run:
```
► Detecting lazy.nvim...
  Not found - installing...
✓ lazy.nvim installed successfully
► Loading configuration modules...
✓ Core settings loaded
► Initializing plugin manager...
✓ Plugin specifications loaded from src/lua/plugins/
```

**Why**: Users know what's happening instead of staring at a blank screen during installation.

### 4. Modular LSP Configuration by Language

Each language (Python, Go, Terraform) has its own config module:
- `lsp/servers/python.lua` - pyright configuration
- `lsp/servers/go.lua` - gopls configuration
- `lsp/servers/terraform.lua` - terraform-ls configuration

**Why**: Easier to maintain and configure individual languages without navigating a monolithic file.

---

## File Structure

```
src/
├── init.lua                    # Bootstrap entry point (~80 lines)
│                               # Discovers/installs lazy.nvim, loads config modules
│
└── lua/
    ├── config/                 # Core configuration modules
    │   ├── general.lua        # Editor preferences (~100 lines)
    │   │                       # - Clipboard, indentation, search behavior
    │   │                       # - UI settings (line numbers, wrap, signcolumn)
    │   │                       # - Tab handling and whitespace rules
    │   │                       # - Performance optimizations (gcf, updatetime)
    │   │
    │   ├── keymaps.lua        # Global bindings (~150 lines)
    │   │                       # - Leader key (<Space>) definition
    │   │                       # - <leader>n: Neovim commands (quit, save, toggle UI)
    │   │                       # - <leader>s: Search improvements
    │   │                       # - <leader>w: Window navigation and splitting
    │   │                       # - <leader>b: Buffer management
    │   │                       # - <leader>f: Find files, grep, LSP actions
    │   │                       # - Mode-specific bindings (normal, insert, visual)
    │   │
    │   ├── lsp_config.lua     # LSP defaults (~80 lines)
    │   │                       # - Default capabilities for all servers
    │   │                       # - Completion and diagnostic settings
    │   │                       # - Inlay hints configuration
    │   │                       # - Diagnostic severity overrides
    │   │                       # - Common on_attach function for buffer-local keymaps
    │   │
    │   └── autocmds.lua       # Auto commands (~60 lines)
    │                           # - Filetype-specific auto commands
    │                           # - Save hooks for formatting on write
    │                           # - Terminal mode optimizations
    │                           # - Performance tweaks (VimEnter, BufReadPost)
    │
    ├── plugins/                # Plugin specifications for lazy.nvim
    │   ├── core.lua           # Essential plugins (~50 lines)
    │   │                       # - telescope.nvim: Fuzzy finder
    │   │                       # - nvim-surround: Text object manipulation
    │   │                       # - Other productivity essentials
    │   │
    │   ├── ui.lua             # UI enhancements (~80 lines)
    │   │                       # - tokyonight.nvim: Colorscheme (lazy-loaded)
    │   │                       # - lualine.nvim: Statusline
    │   │                       # - bufferline.nvim: Buffer tabs
    │   │                       # - nvim-tree.lua (optional): File explorer
    │   │
    │   └── languages/          # Language-specific plugins (~40 lines each)
    │       ├── python.lua      # Python LSP + tools config
    │       │                   # - pyright server configuration
    │       │                   # - Pylsp optional features
    │       │                   # - Python-specific keymaps on attach
    │       │
    │       ├── go.lua          # Go LSP + tools config
    │       │                   # - gopls server configuration
    │       │                   # - Inlay hints setup
    │       │                   # - Go-specific formatting rules
    │       │
    │       ├── terraform.lua   # Terraform/HCL LSP config
    │       │                   # - terraform-ls server configuration
    │       │                   # - HCL syntax highlighting enhancements
    │       │                   # - Module path resolution settings
    │       │
    │       └── kubernetes.lua  # YAML/K8s validation helpers
    │                           # - yamlls configuration for K8s manifests
    │                           # - Schema validation for common resources
    │                           # - Kubernetes-specific keymaps
    │
    └── lsp/                    # LSP-specific configuration
        ├── handlers.lua       # Custom capability handlers (~60 lines)
        │                       # - Completion item label adjustments
        │                       # - Inlay hint formatting
        │                       # - Diagnostic tooltip customization
        │                       # - Signature help enhancements
        │
        └── servers.lua        # Main server registry (imports language modules)
                               # - Central point for all LSP server definitions
                               # - Imports per-language configs from lsp/servers/
                               # - Defines which servers are always vs optional

```

---

## `init.lua` Implementation Details

### Function Flow

```lua
-- init.lua execution order:

1. Detect terminal capability for colors
   └─► setup_colors() -> returns color codes or empty strings

2. Check for lazy.nvim installation
   └─► ensure_lazy_nvim()
       ├─► Check ~/.local/share/nvim/lazy/nvim-lazy exists
       ├─► If missing: git clone with progress feedback
       └─► Add to package.path for require() access

3. Set global configuration variables
   └-> LAZY_PATH = "~/.local/share/nvim/lazy/nvim-lazy"
   └-> OPTIMIZED_NVIM = true (for downstream scripts)

4. Load core configuration modules (in dependency order)
   └─> require("config.general")     -- Settings before bindings
   └─> require("config.keymaps")    -- Bindings after settings
   └─> require("config.autocmds")   -- Auto commands last

5. Discover plugin specifications
   └─> plugins_dir = vim.fn.stdpath("data") .. "/lazy/nvim-lazy/lua/plugins/"
   └─> plugin_files = vim.fn.glob(plugns_dir .. "*.lua", true, true)

6. Initialize lazy.nvim with specs
   └─> require("lazy").setup({ spec = plugin_files }, {
       root = LAZY_PATH,
       concurrency = 16,              -- Parallel loading for speed
       install_missing = false,       -- Don't auto-install plugins
       performance = {
         disabled_plugins = { "timemachine" }  -- Known slow plugins
       }
   })

7. Set colorscheme after plugins load (if defined)
   └─> vim.cmd("colorscheme tokyonight")
```

### Error Handling

| Scenario | Behavior |
|----------|----------|
| `git` not found during lazy.nvim install | Clear error message: "Install git first, then retry" |
| Network failure cloning lazy.nvim | Retry once with 2s delay, then fail with network troubleshooting tips |
| Plugin spec file has syntax error | lazy.nvim will report error on startup; bootstrap logs to `~/.local/share/nvim/lazy.log` |
| Module load fails (missing file) | Error message shows which module failed and suggests checking installation integrity |

### Performance Optimizations in Bootstrap

- **Concurrent loading**: `concurrency = 16` for plugin initialization
- **Deferred startup**: Heavy plugins use `event = "BufReadPost"` or `event = "VimEnter"` to delay load
- **Disabled plugins**: Explicitly disable known slow plugins (`timemachine`) in bootstrap config

---

## Configuration Module Details

### `config/general.lua` - Core Settings

| Setting | Default Value | Purpose |
|---------|--------------|---------|
| `vim.opt.clipboard` | `"unnamedplus"` | System clipboard integration |
| `vim.opt.expandtab` | `true` | Use spaces instead of tabs |
| `vim.opt.shiftwidth` | `2` | Indent width for auto-indent |
| `vim.opt.tabstop` | `2` | Display tab as 2 spaces |
| `vim.opt.softtabstop` | `2` | Backspace deletes 2 spaces at a time |
| `vim.opt.smartindent` | `true` | Smart auto-indenting |
| `vim.opt.number` | `true` | Show line numbers |
| `vim.opt.relativenumber` | `true` | Show relative line numbers |
| `vim.opt.signcolumn` | `"yes:3"` | Always show 3-char sign column |
| `vim.opt.wrap` | `false` | No text wrapping (cleaner code view) |
| `vim.opt.scrolloff` | `8` | Keep cursor 8 lines from edge |
| `vim.opt.sidescrolloff` | `8` | Keep cursor 8 chars from side edge |
| `vim.opt.hlsearch` | `false` | No highlight search by default |
| `vim.opt.incsearch` | `true` | Incremental search |
| `vim.opt.ignorecase` | `true` | Case-insensitive search |
| `vim.opt.smartcase` | `true` | Override with uppercase in pattern |
| `vim.opt.termguicolors` | `true` | Enable true color support |
| `vim.opt.guicursor` | `"a:blinkon0"` | Cursor style (no blinking) |
| `vim.opt.updatetime` | `250` | Faster popup menu delay |
| `vim.opt.timeoutlen` | `300` | Shorter timeout for mapped keys |

### `config/keymaps.lua` - Global Bindings

**Leader key**: `<Space>` (user-friendly, always available)

| Keybinding | Mode | Action | Description |
|------------|------|--------|-------------|
| `<leader>nq` | normal | `:quit<CR>` | Quit Neovim |
| `<leader>ns` | normal | `:w<CR>` | Save file |
| `<leader>nd` | normal | `:qa<CR>` | Quit all windows |
| `<leader>nt` | normal | `:set nu!<CR>` | Toggle line numbers |
| `<leader>nr` | normal | `:set rnu!<CR>` | Toggle relative numbers |
| `<leader>nw` | normal | `:wq<CR>` | Save and quit |
| `<leader>s/` | normal | `/\\v\\C<space>` | Case-sensitive search |
| `<leader>ss` | normal | `/<C-r>=expand("<cword>")<CR>` | Search current word |
| `<leader>sb` | normal | `:%s/\\v<C-r><C-w>/gCX<left><left>` | Replace word in file |
| `<leader>w` | normal | `<C-w>v` | Split window vertically |
| `<leader>s` | normal | `<C-w>s` | Split window horizontally |
| `<leader>e` | normal | `<C-w>` | Close window |
| `<leader>h` | normal | `<C-w>h` | Move cursor left |
| `<leader>j` | normal | `<C-w>j` | Move cursor down |
| `<leader>k` | normal | `<C-w>k` | Move cursor up |
| `<leader>l` | normal | `<C-w>l` | Move cursor right |
| `<leader>b<cr>` | normal | `:e <C-r>=expand("%:p:h")<CR>/<C-r>=expand("%:t")<CR><CR>` | Open file in buffer |
| `<leader>bn` | normal | `:bnext<CR>` | Next buffer |
| `<leader>bp` | normal | `:bprevious<CR>` | Previous buffer |
| `<leader>bd` | normal | `:bdel<CR>` | Delete buffer |
| `<leader>fF` | normal | `:Telescope find_files<CR>` | Find files (telescope) |
| `<leader>ff` | normal | `:<C-u>grep -rnw <C-r>=expand("<cword>")<CR><CR>` | Grep current word |
| `<leader>fb` | normal | `:Telescope buffers<CR>` | Find buffers (telescope) |
| `<leader>fh` | normal | `:Telescope help_tags<CR>` | Help tags search |
| `<leader>fh` | normal | `:Telescope grep_string<CR>` | Grep string under cursor |

### `config/lsp_config.lua` - LSP Defaults

```lua
-- Default capabilities for all LSP servers
local defaults = {
    -- Enhanced completion item handling
    completion = {
        completeopt = "menuone,noselect",
        menu = {
            preview = true,
            scrollbar = false,
        },
        documentation = {
            border = "rounded",
            max_width = 80,
            wrap = true,
        },
    },

    -- Diagnostic settings (errors, warnings, hints)
    diagnostic = {
        virtual_text = true,     -- Show diagnostics inline
        signs = true,            -- Show gutter icons
        underline = true,        -- Underline problematic code
        update_in_insert = false,-- Don't update diagnostics in insert mode
        severity_sort = true,    -- Sort by severity (error > warning > hint)
    },

    -- Inlay hints for type information
    inlay_hints = {
        enabled = true,          -- Enable inlay hints by default
        show_type = true,        -- Show variable types
        show_param_type = true,  -- Show parameter types
    },

    -- Signature help for function parameters
    signature_help = {
        documentation = {
            border = "rounded",
        },
    },
}

-- Common on_attach function (called when LSP attaches to buffer)
local on_attach = function(client, bufnr)
    -- Buffer-local keymaps for LSP actions
    vim.keymap.set("n", "gD", vim.lsp.buf.declaration, {buffer=bufnr})
    vim.keymap.set("n", "gd", vim.lsp.buf.definition, {buffer=bufnr})
    vim.keymap.set("n", "K", vim.lsp.buf.hover, {buffer=bufnr})
    vim.keymap.set("n", "gi", vim.lsp.buf.implementation, {buffer=bufnr})
    vim.keymap.set("n", "<leader>ca", vim.lsp.buf.code_action, {buffer=bufnr})
    vim.keymap.set("n", "<leader>r", vim.lsp.buf.rename, {buffer=bufnr})
    vim.keymap.set("i", "<C-Space>", vim.lsp.buf.complete, {buffer=bufnr})
end

return { defaults = defaults, on_attach = on_attach }
```

### `config/autocmds.lua` - Auto Commands

```lua
-- Auto commands executed automatically by Neovim

-- Format files on save for supported languages
vim.api.nvim_create_autocmd("BufWritePre", {
    pattern = "*",
    callback = function(args)
        local lang = vim.filetype.match({ buf = args.buf })
        if lang and vim.lsp.buf.is_attached(args.buf) then
            vim.lsp.buf.format({ async = true, timeout_ms = 2000 })
        end
    end,
})

-- Optimize terminal mode performance
vim.api.nvim_create_autocmd("TermOpen", {
    pattern = "*",
    callback = function()
        vim.opt_local.number = false
        vim.opt_local.relativenumber = false
        vim.opt_local.signcolumn = "no"
    end,
})

-- Performance: delay loading heavy plugins after startup
vim.api.nvim_create_autocmd("VimEnter", {
    callback = function()
        -- Clear highlight after first search to reduce flicker
        vim.schedule(function()
            vim.cmd([[silent! nohlsearch]])
        end)
    end,
})

-- Performance: load plugins only when filetype matches
vim.api.nvim_create_autocmd("BufReadPost", {
    pattern = "*",
    callback = function(args)
        local lang = vim.filetype.match({ buf = args.buf })
        if lang then
            -- Trigger plugin loading based on detected language
            -- (handled by lazy.nvim event system)
        end
    end,
})

-- Auto-create save directory for new files
vim.api.nvim_create_autocmd("BufWritePre", {
    pattern = "*",
    callback = function(args)
        local path = vim.fn.fnamemodify(vim.api.nvim_buf_get_name(args.buf), ":p")
        local dir = vim.fn.fnamemodify(path, ":h")
        if not vim.loop.fs_stat(dir) then
            vim.fn.mkdir(dir, "p")
        end
    end,
})

return {}  -- Explicit return for module pattern
```

---

## Plugin Specification Structure

### `plugins/core.lua` - Essential Plugins

| Plugin | Repository | Lazy Load Event | Purpose |
|--------|------------|-----------------|---------|
| telescope.nvim | `nvim-telescope/telescope.nvim` | `VimEnter` | Fuzzy finder for files, buffers, grep |
| nvim-surround | `tpope/vim-surround` | `BufReadPost` | Delete/change/add surrounding pairs |
| plenary.nvim | `nvim-lua/plenary.nvim` | `VimEnter` | Utility functions for telescope |

### `plugins/ui.lua` - UI Enhancements

| Plugin | Repository | Lazy Load Event | Purpose |
|--------|------------|-----------------|---------|
| tokyonight.nvim | `folke/tokyonight.nvim` | `VimEnter` | Beautiful dark colorscheme |
| lualine.nvim | `hoob3rt/lualine.nvim` | `BufReadPost` | Fast, customizable statusline |
| bufferline.nvim | "akinsho/bufferline.nvim" | `BufReadPost` | Tab-like buffer display |
| nvim-tree.lua | `nlspoon/nvim-tree.lua` | `VimEnter` (optional) | File explorer sidebar |

### `plugins/languages/python.lua` - Python Support

```lua
-- Python language-specific configuration
return {
    -- LSP Server: pyright
    {
        "neovim/nvim-lspconfig",
        config = function()
            require("lsp.servers.python").setup()  -- Custom setup from lsp/servers/python.lua
        end,
        event = "BufReadPost",  -- Load when Python file is opened
    },

    -- Optional: Python-specific plugins
    {
        "dense-analysis/ale",  -- Async linting engine (optional)
        ft = "python",
        enabled = false,       -- Default disabled, can enable via config
    },

    -- Buffer-local keymaps on LSP attach
    {
        "folke/neodev.nvim",   -- LuaLS workspace setup for Python projects
        ft = "python",
        config = function()
            require("neodev").setup({ library = { plugins = { "pytest" } } })
        end,
    },
}
```

---

## `lsp/handlers.lua` - Custom Capability Handlers

### Completion Item Handler

Adjusts completion item labels for better readability:
- Removes redundant type annotations from suggestions
- Groups related completions together
- Adds icons based on completion type (variable, function, class)

```lua
local on_completion_item = function(item, ctx)
    -- Clean up label details to avoid cluttered suggestions
    if item.detail and item.detail:match("^%w+:%s*") then
        item.detail = nil  -- Remove redundant type from detail field
    end

    -- Add icon prefix based on kind
    local icons = {
        Text = "󰉿",
        Function = "",
        Method = "method",
        Class = "󰌗",
        Module = "",
    }

    if item.kind and icons[item.kind] then
        item.label = icons[item.kind] .. " " .. item.label
    end

    return item
end

return { on_completion_item = on_completion_item }
```

### Inlay Hint Handler

Formats inlay hints for better readability:
- Custom font styling with fallback to default font
- Color coding based on hint type (variable, parameter, return)
- Position adjustment to avoid overlapping code

```lua
local on_inlay_hint = function(hint, ctx)
    -- Style for different hint types
    local highlight_groups = {
        Variable = "LspInlayHintVariable",
        Parameter = "LspInlayHintParameter",
        Type = "LspInlayHintType",
        Return = "LspInlayHintReturn",
    }

    -- Apply appropriate highlight group
    local hg = highlight_groups[ctx.type] or "LspInlayHint"
    vim.api.nvim_set_hl(0, hg, { fg = "#6a7849", italic = true })

    return hint
end

return { on_inlay_hint = on_inlay_hint }
```

---

## `lsp/servers.lua` - Server Registry Structure

### Import Pattern

Each language module exports its configuration:

```lua
-- lsp/servers/python.lua
local M = {}

M.config = {
    settings = {
        python = {
            analysis = {
                autoSearchPaths = true,
                useLanguageServer = true,
                extraPaths = { "$PYTHONPATH" },
            },
        },
    },
    on_attach = function(client, bufnr)
        -- Python-specific buffer keymaps
        vim.keymap.set("n", "<leader>pd", vim.lsp.buf.definition, {buffer=bufnr})
        vim.keymap.set("n", "<leader>pr", vim.lsp.buf.references, {buffer=bufnr})
    end,
}

return M
```

### Main Registry File

Central point for all server definitions:

```lua
-- lsp/servers.lua

local python = require("lsp.servers.python")
local go = require("lsp.servers.go")
local terraform = require("lsp.servers.terraform")
local kubernetes = require("lsp.servers.kubernetes")

return {
    -- Always installed servers (Bash, YAML)
    enabled_servers = { "bash-ls", "yamlls" },

    -- Optional servers (installed based on user selection)
    optional_servers = {
        python = { name = "pyright", config = python.config },
        go = { name = "gopls", config = go.config },
        terraform = { name = "terraform-ls", config = terraform.config },
        kubernetes = { name = "yamlls", config = kubernetes.config },
    },

    -- Per-server customizations
    server_settings = {
        lua_ls = {
            Lua = {
                runtime = { version = "LuaJIT" },
                workspace = { library = vim.fn.stdpath("config") .. "/lua" },
            },
        },
    },

    -- Attach functions for buffer-local behavior
    on_attach = require("config.lsp_config").on_attach,
}
```

---

## Implementation Checklist

### Phase 2a: Bootstrap Core (~30 minutes)
- [ ] Create `src/init.lua` with shebang and strict mode
- [ ] Implement terminal color detection function
- [ ] Add `ensure_lazy_nvim()` function with progress feedback
- [ ] Set global configuration variables (`LAZY_PATH`, `OPTIMIZED_NVIM`)

### Phase 2b: Configuration Modules (~60 minutes)
- [ ] Create `src/lua/config/general.lua` with all editor settings
- [ ] Create `src/lua/config/keymaps.lua` with leader key and bindings
- [ ] Create `src/lua/config/lsp_config.lua` with defaults and on_attach
- [ ] Create `src/lua/config/autocmds.lua` with auto commands

### Phase 2c: Plugin Specifications (~90 minutes)
- [ ] Create `src/lua/plugins/core.lua` with essential plugins
- [ ] Create `src/lua/plugins/ui.lua` with UI enhancements
- [ ] Create `src/lua/plugins/languages/python.lua`
- [ ] Create `src/lua/plugins/languages/go.lua`
- [ ] Create `src/lua/plugins/languages/terraform.lua`
- [ ] Create `src/lua/plugins/languages/kubernetes.lua`

### Phase 2d: LSP Configuration (~60 minutes)
- [ ] Create `src/lua/lsp/handlers.lua` with custom capability handlers
- [ ] Create `src/lua/lsp/servers.lua` as main registry
- [ ] Create language-specific server config modules in `lsp/servers/`

### Phase 2e: Integration & Testing (~30 minutes)
- [ ] Verify lazy.nvim installation detection works correctly
- [ ] Test first-run install with progress feedback
- [ ] Validate all configuration modules load without errors
- [ ] Check plugin specifications are discovered and loaded correctly
- [ ] Ensure colorscheme applies after plugins initialize

---

## Testing Strategy

### Unit Tests (Manual Verification)

| Test | Command | Expected Result |
|------|---------|-----------------|
| **First-run detection** | Run `nvim` on fresh install | Shows "Installing lazy.nvim..." then loads normally |
| **Module load order** | Add debug prints to each module | general → keymaps → lsp_config → autocmds (in that order) |
| **Plugin discovery** | Check `:Lazy` after startup | All plugins from core, ui, and languages listed correctly |
| **Keymap conflicts** | Try all `<leader>` bindings | No errors or unexpected behavior |
| **LSP attach** | Open Python/Go/Terraform file | LSP server attaches, buffer keymaps work |

### Integration Tests (End-to-End)

| Scenario | Steps | Expected Result |
|----------|-------|-----------------|
| **Clean install** | Fresh `~/.config/nvim` + run installer | All modules load, plugins available, LSPs functional |
| **Existing config** | Run installer on system with zvim already installed | Skips installation (unless `--force`) |
| **Missing git** | Temporarily hide git binary | Clear error message suggesting to install git first |
| **Network failure** | Simulate network issue during lazy.nvim clone | Retry once, then fail with helpful troubleshooting tips |

---

## Known Limitations and Future Improvements

### Current Limitations

1. **No colorscheme fallback**: If colorscheme fails to load, Neovim uses default (may look dated)
   - *Mitigation*: Error messages logged to `~/.local/share/nvim/lazy.log` for debugging

2. **Single-threaded module loading**: Config modules load sequentially in init.lua
   - *Future improvement*: Parallel loading using Lua coroutines or async patterns

3. **No version pinning for plugins**: Plugin versions defined inline, not centrally managed
   - *Future improvement*: Add `.PLUGIN_VERSIONS` file like `.VERSION` for Neovim

### Future Improvements (Post-Phase 2)

1. **Plugin dependency resolution**: Automatically install required dependencies before loading plugins
2. **Configuration hot-reload**: Allow users to modify config and apply changes without restarting Neovim
3. **User override system**: Support `~/.config/nvim/user/` directory for user-specific customizations that don't get overwritten on update

---

## Next Steps After Phase 2 Approval

Once this bootstrap design is approved:

1. **Phase 3**: Core Settings (`src/lua/config/`) - expand functionality to match batteries-included approach
2. **Phase 4**: Plugin Specifications (`src/lua/plugins/`) - feature-rich experience with all language support
3. **Phase 5**: LSP Configuration (`src/lua/lsp/`) - per-language server configuration and handlers
4. **Phase 6**: Testing & Documentation - validation, unit tests, comprehensive README

Each phase follows the same disciplined approach: explore requirements, design solution, get approval, then implement.

---

**Document Status**: Design finalized, ready for implementation planning.
**Next Action**: Invoke writing-plans skill to create detailed implementation plan for Phase 2.
