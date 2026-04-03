# zvim - Phases 3 & 4 Implementation Plan

**Date**: 2026-04-03
**Phases**: 3 (Core Settings) + 4 (Plugin Specifications)
**Status**: Ready for Implementation Approval

---

## Context

This plan covers **Phase 3: Core Settings** and **Phase 4: Plugin Specifications** for the zvim Neovim configuration project. These phases build on the Phase 1 installer foundation to create a complete, usable editor environment.

**Why these phases matter**: Phase 3 establishes the fundamental editor behavior (indentation, clipboard, search, keymaps), while Phase 4 adds productivity features through plugins and full language server support for Python, Go, Terraform, Ansible, and Kubernetes workflows.

---

## Implementation Strategy: Phased Approach

Following the **balanced approach** selected by the user:
- **Phase 3**: Core editor settings + essential keymaps (defer complex autocmds to later)
- **Phase 4**: All target languages with comprehensive plugin ecosystem

Both phases will be implemented sequentially, with Phase 3 completing first as it's foundational for Phase 4.

---

## Phase 3: Core Settings Design

### Goal
Create four modular configuration files that define essential editor behavior without over-complicating the initial setup.

### Files to Create (src/lua/config/)

#### 1. general.lua - Core Editor Preferences (~80 lines)

**Essential settings for modern editor experience:**

```lua
-- Core editor preferences
return {
  -- Appearance & UI
  opt.number = true,              -- Show line numbers
  opt.relativenumber = false,     -- Relative numbers disabled by default
  opt.signcolumn = "yes",         -- Always show sign column (for diagnostics)
  opt.cursorline = true,          -- Highlight current line

  -- Indentation
  opt.expandtab = true,           -- Use spaces instead of tabs
  opt.tabstop = 2,                -- Tabs count as 2 spaces
  opt.shiftwidth = 2,             -- Indent width for << >> and auto-indent
  opt.smartindent = true,         -- Smart auto-indenting

  -- Search behavior
  opt.ignorecase = true,          -- Case-insensitive search by default
  opt.smartcase = true,           -- But case-sensitive if uppercase typed
  opt.hlsearch = true,            -- Highlight search results
  opt.incsearch = true,           -- Jump to match while typing

  -- Clipboard integration (cross-platform)
  opt.clipboard = "unnamedplus",  -- Sync with system clipboard

  -- Scrolling & UX
  opt.scrolloff = 8,              -- Lines of context when cursor at edge
  opt.sidescrolloff = 8,          -- Same for horizontal scrolling
  opt.wrap = false,               -- No line wrapping (code readability)
  opt.showmode = true,            -- Show current mode (NORMAL, INSERT, etc.)

  -- Completion & typing
  opt.infercase = true,           -- Infer case completion for keywords
  opt.pumheight = 10,             -- Popup menu height
  opt.termguicolors = true,       -- True color support

  -- Performance tuning
  opt.fillchars = {               -- Custom characters for UI elements
    eob = " ",                    -- End of buffer display
    fold = " ",                   -- Fold character (use plugin instead)
    foldclose = "",               -- Closed fold character
    foldopen = "",                -- Opened fold character
    foldsep = "",                 -- Fold separator
  },

  splitbelow = true,              -- New splits open below current window
  splitright = true,              -- New vertical splits open to the right
}
```

**Why these settings**: These are battle-tested defaults from popular Neovim configs that provide a modern editor feel without overwhelming complexity. The search behavior (ignorecase + smartcase) is particularly important for efficient navigation.

#### 2. keymaps.lua - Global Keybindings (~120 lines)

**Hierarchical leader-based keymap structure:**

```lua
-- Global keybindings using <Space> as leader
local map = vim.keymap.set
local opts = { noremap = true, silent = true }

-- Leader key setup (use Space instead of escaping)
vim.g.mapleader = " "
vim.g.maplocalleader = " "

-- Core navigation (faster than hjkl for some users)
map("n", "<Space>H", "<C-u>", { desc = "Scroll half page up" })
map("n", "<Space>L", "<C-d>", { desc = "Scroll half page down" })

-- Window navigation without Alt key dependency
map("n", "<C-h>", "<C-h>", { desc = "Navigate to left split" })
map("n", "<C-j>", "<C-j>", { desc = "Navigate to bottom split" })
map("n", "<C-k>", "<C-k>", { desc = "Navigate to top split" })
map("n", "<C-l>", "<C-l>", { desc = "Navigate to right split" })

-- Easier buffer navigation
map("n", "<S-h>", "<C-W>h", { desc = "Go to left buffer/window" })
map("n", "<S-l>", "<C-W>l", { desc = "Go to right buffer/window" })

-- Save without leaving current mode
map("n", "<C-s>", ":w<CR>", { desc = "Save file" })
map("i", "<C-s>", "<ESC>:w<CR>a", { desc = "Save from insert mode" })

-- Quit with confirmation for unsaved changes
map("n", "<C-q>", ":q<CR>", { desc = "Quit Neovim" })
map("n", "Q", "<Nop>", { desc = "No-op (Q disabled)" })  -- Prevent accidental quit

-- Paste without yanking (preserves register)
map("x", "<leader>p", [["_dP], { desc = "Paste without overwriting register" }]

-- Better text object for entire line
map("n", "V", "^V$")  -- Visual selection from first non-blank to end of line

-- Delete surrounding characters (nvim-surround integration)
-- These will be overridden by the plugin's own mappings when loaded
```

**Keymap organization principles:**
- Use `<Space>` as leader key for discoverability
- Group related keys logically (navigation, file operations, etc.)
- Provide clear descriptions via `desc` field
- Disable dangerous defaults (Q) with explicit mapping to Nop
- `<C-s>`, `<C-q>` are muscle-memory friendly for save/quit

#### 3. lsp_config.lua - LSP Defaults (~60 lines)

**Reusable LSP configuration foundation:**

```lua
-- LSP default configuration and capabilities
local M = {}

-- Default on_attach function called when LSP attaches to buffer
function M.default_on_attach(client, bufnr)
  local opts = { buffer = bufnr, silent = true }

  -- Navigation keymaps (buffer-local)
  vim.keymap.set("n", "gd", vim.lsp.buf.definition, opts)   -- Go to definition
  vim.keymap.set("n", "gD", vim.lsp.buf.declaration, opts)  -- Go to declaration
  vim.keymap.set("n", "K", vim.lsp.buf.hover, opts)        -- Hover documentation
  vim.keymap.set("n", "gr", vim.lsp.buf.references, opts)  -- Show references

  -- Rename and code actions
  vim.keymap.set("n", "<leader>rn", vim.lsp.buf.rename, opts)     -- Rename symbol
  vim.keymap.set("n", "<leader>ca", vim.lsp.buf.code_action, opts) -- Code actions

  -- Diagnostics navigation
  vim.keymap.set("n", "[d", vim.diagnostic.goto_prev, opts)
  vim.keymap.set("n", "]d", vim.diagnostic.goto_next, opts)

  -- Formatting on save (if server supports it)
  if client.server_capabilities.documentFormattingProvider then
    vim.api.nvim_create_autocmd("BufWritePre", {
      buffer = bufnr,
      callback = function()
        vim.lsp.buf.format({ async = true })
      end
    })
  end

  -- Signature help while typing
  vim.keymap.set("i", "<C-k>", vim.lsp.buf.signature_help, opts)
end

-- Default capabilities (extend with nvim-lspconfig's defaults)
M.default_capabilities = vim.tbl_deep_extend(
  "force",
  {},
  vim.lsp.protocol.make_client_capabilities(),
  {
    textDocument = {
      completion = {
        completionItem = {
          documentationFormat = { "markdown", "plaintext" },
          snippetSupport = true,
          commitCharactersSupport = true,
        },
      },
    },
    window = {
      signatureHelp = {
        signatureInformation = {
          documentationFormat = { "markdown", "plaintext" },
        },
      },
    },
  }
)

-- Custom diagnostic signs (nicer icons)
local signs = { Error = "󰅚 ", Warn = " ", Hint = "󰌵 ", Info = " " }
for type, icon in pairs(signs) do
  local hl = "DiagnosticSign" .. (type == "Error" and "Error" or type:lower())
  vim.fn.sign_define(hl, { text = icon, texthl = hl, numhl = "" })
end

return M
```

**Why this structure**: The `default_on_attach` pattern provides consistent keymaps across all LSP servers while allowing per-server overrides. Diagnostic signs use Unicode characters for better visual feedback.

#### 4. autocmds.lua - Auto-Commands (~50 lines)

**Filetype-specific behavior:**

```lua
-- Auto-commands for enhanced UX (non-critical, can be expanded later)
local augroup = vim.api.nvim_create_augroup("zvime_core", { clear = true })

-- Highlight yanked text briefly after copy/yank
vim.api.nvim_create_autocmd("TextYankPost", {
  group = augroup,
  callback = function()
    vim.highlight.on_yank({ higroup = "Search", timeout = 200 })
  end,
})

-- Auto-save backup before operations that might crash (optional)
vim.api.nvim_create_autocmd("BufWritePre", {
  group = augroup,
  pattern = "*",
  callback = function()
    -- Could add auto-save logic here if needed
  end,
})

-- Close quickfix and loclist with q key
vim.api.nvim_create_autocmd("FileType", {
  group = augroup,
  pattern = "qf",
  callback = function()
    vim.keymap.set("n", "q", "<C-c>", { buffer = true, desc = "Close quickfix" })
  end,
})

-- Better behavior for temporary files and backups
vim.api.nvim_create_autocmd({ "BufRead", "BufNewFile" }, {
  group = augroup,
  pattern = "*",
  callback = function()
    local file = vim.fn.expand("<afile>:t")
    local path = vim.fn.expand("<afile>:p")

    -- No swap files for README and configuration files
    if string.match(file, "^README%.") or string.match(path, "%.config") then
      vim.opt_local.swapfile = false
    end
  end,
})

return {}
```

**Minimal but useful**: These autocmds improve UX without adding complexity. Can be expanded in future phases with more filetype-specific behavior.

---

## Phase 4: Plugin Specifications Design

### Goal
Install and configure a comprehensive plugin ecosystem covering core productivity tools and all target languages (Python, Go, Terraform, Ansible, Kubernetes).

### Directory Structure

```
src/lua/plugins/
├── core.lua          # Essential plugins (telescope, surround)
├── editor.lua        # Editor enhancements (fzf-lua, neo-tree)
├── ui.lua            # UI improvements (lualine, bufferline, colorscheme)
├── languages/
│   ├── python.lua    # Python-specific tools and LSP config
│   ├── go.lua        # Go productivity features
│   ├── terraform.lua # Terraform/HCL support
│   └── kubernetes.lua# YAML/K8s validation helpers
└── ansible.lua       # Ansible configuration management
```

### Plugin Details (lazy.nvim format)

#### 1. core.lua - Essential Plugins (~60 lines)

**Plugins that every user needs:**

| Plugin | Purpose | Lazy-load trigger | Keybindings |
|--------|---------|-------------------|-------------|
| `nvim-telescope/telescope.nvim` | Fuzzy finder for files, buffers, grep | `<Space>ff`, `<Space>fg`, etc. | See below |
| `nvim-telescope/telescope-fzf-native` | Faster fuzzy matching via fzf binary | Same as telescope | N/A (backend) |
| `nvim-survival/nvim-surround` | Edit surrounding pairs (quotes, brackets) | Auto-load on text objects | `cs"`, `ds(`, etc. |

```lua
return {
  -- Fuzzy finder with beautiful UI
  {
    "nvim-telescope/telescope.nvim",
    dependencies = {
      "nvim-lua/plenary.nvim",           -- Required dependencies
      { "nvim-telescope/telescope-fzf-native", build = "make" },  -- fzf backend
    },
    config = function()
      local telescope = require("telescope")
      local actions = require("telescope.actions")

      telescope.setup({
        defaults = {
          vimgrep_arguments = {
            "rg", "--color=never", "--no-heading", "--lines-without-match", "--trim", "--smart-case"
          },  -- Use ripgrep for faster searches
          mappings = {
            i = {
              ["<C-j>"] = actions.move_selection_next,
              ["<C-k>"] = actions.move_selection_previous,
              ["<Esc>"] = actions.close,
            },
            n = {
              ["q"] = actions.close,
              ["<Enter>"] = actions.select_default,
            },
          },
          sorting_select_prompt_order = { "file", "live_grep", "grep_string" },
        },
      })

      telescope.load_extension("fzf")
    end,
  },

  -- Surround plugin for editing pairs
  {
    "kylechui/nvim-surround",
    version = "*",                     -- Use latest stable version
    event = "VeryLazy",                -- Load early but lazy
    config = function()
      require("nvim-surround").setup({})
    end,
  },

  -- Keybindings for telescope (lazy-loaded when plugin is available)
  {
    "folke/neoconf.nvim",              -- Optional: project configuration
    cmd = "Neoconf",
  },
}
```

#### 2. editor.lua - Editor Enhancements (~50 lines)

**Tools that improve daily editing:**

| Plugin | Purpose | Keybindings |
|--------|---------|-------------|
| `ibhagwan/fzf-lua` | Alternative fuzzy finder (no fzf binary needed) | `<Space>ff`, etc. |
| `nvim-neo-tree/neo-tree.nvim` | File explorer sidebar | `<Leader>e` |

```lua
return {
  -- Fast, pure Lua fuzzy finder (alternative to telescope)
  {
    "ibhagwan/fzf-lua",
    opts = {},                         -- Use defaults or customize
    keys = {
      { "<leader>ff", function() require("fzf-lua").files() end, desc = "Find files" },
      { "<leader>fg", function() require("fzf-lua").live_grep() end, desc = "Live grep" },
      { "<leader>fb", function() require("fzf-lua").buffers() end, desc = "Switch buffers" },
    },
  },

  -- Neo-tree file explorer (modern alternative to netrw)
  {
    "nvim-neo-tree/neo-tree.nvim",
    dependencies = {
      "nvim-lua/plenary.nvim",
      "nvim-tree/nvim-web-devicons",   -- File icons
    },
    cmd = "Neotree",
    keys = {
      { "<leader>e", function() require("neo-tree.command").toggle() end, desc = "File explorer" },
    },
    init_opts = {
      auto_clear_list = true,            -- Clear list when closing
    }
  },
}
```

#### 3. ui.lua - UI Improvements (~100 lines)

**Visual polish that makes Neovim feel modern:**

| Plugin | Purpose | Keybindings/Usage |
|--------|---------|-------------------|
| `folke/tokyonight.nvim` | Beautiful dark colorscheme | `:colorscheme tokyonight` |
| `nvim-lualine/lualine.nvim` | Statusline with git, filetype, etc. | Always visible (bottom) |
| `akinsho/bufferline.nvim` | Tab-like buffer display | Always visible (top) |

```lua
return {
  -- TokyoNight colorscheme (dark, modern, eye-friendly)
  {
    "folke/tokyonight.nvim",
    priority = 1000,                   -- Load early
    config = function()
      vim.cmd.colorscheme("tokyonight")

      -- Custom highlight overrides for better readability
      vim.api.nvim_set_hl(0, "NormalFloat", { bg = "#1a1b26" })
      vim.api.nvim_set_hl(0, "StatusLine", { bg = "#414863", fg = "#c0caf5" })
    end,
  },

  -- Lualine statusline (shows git branch, filetype, cursor position)
  {
    "nvim-lualine/lualine.nvim",
    dependencies = { "nvim-tree/nvim-web-devicons" },
    config = function()
      local lualine = require("lualine")

      lualine.setup({
        options = {
          theme = "tokyonight",             -- Match colorscheme
          component_separators = { left = "", right = "" },
          section_separators = { left = "", right = "" },
          disabled_filetypes = { statusline = { "dashboard" } },
        },
        sections = {
          lualine_a = { "mode" },             -- Current mode (NORMAL, INSERT)
          lualine_b = { "branch", "diff" },   -- Git branch and changes
          lualine_c = { "filename" },         -- Current file
          lualine_x = { "encoding", "fileformat", "filetype" },  -- Meta info
          lualine_y = { "progress" },         -- Line/column position
          lualine_z = { "location" },         -- Diagnostics count
        },
      })
    end,
  },

  -- Bufferline (tab-like interface for buffers)
  {
    "akinsho/bufferline.nvim",
    dependencies = { "nvim-tree/nvim-web-devicons" },
    config = function()
      require("bufferline").setup({
        options = {
          mode = "buffers",                  -- Show only buffers (no tabs)
          close_command = function(bufnr)     -- Close buffer command
            vim.cmd.bdelete(tostring(bufnr))
          end,
          right_mouse_command = function()    -- Right-click opens menu
            return false                      -- Disable default behavior
          end,
          diagnostics = "nvim_lsp",           -- Show LSP diagnostics icon
          diagnostics_update_in_insert = true,
        },
      })
    end,
  },

  -- Telescope file icons support
  {
    "nvim-tree/nvim-web-devicons",
    config = function()
      -- Devicons loaded automatically by other plugins that depend on it
    end,
  },
}
```

#### 4. languages/python.lua - Python Support (~50 lines)

**Python-specific tools:**

| Plugin | Purpose | Keybindings/Usage |
|--------|---------|-------------------|
| `neovim/nvim-lspconfig` | LSP server (pyright) via Mason | Automatic on `.py` files |
| `nvim-python/pyright` | Python language server | Configured in Phase 5 |

```lua
return {
  -- Python filetype detection and basic settings
  {
    "python/python.lua",              -- Official Python plugin for Neovim
    ft = "python",                    -- Attach to Python files only
    config = function()
      local opts = { buffer = true }

      -- Run current file with F5
      vim.keymap.set("n", "<F5>", ":!python3 %<CR>", opts)

      -- Run selected code block in REPL (visual mode)
      vim.keymap.set("v", "<F5>", ":'<,'>!python3 -<CR>", opts)

      -- Debug with pdb
      vim.keymap.set("n", "<leader>d", ":!pdb3 %<CR>", opts)
    end,
  },

  -- Python-specific LSP configuration (overrides in Phase 5)
  {
    "folke/lazy.nvim",                 -- Used by main config for lazy loading
    ft = "python",
    dependencies = {
      { "williamboman/mason.nvim" },   -- Mason LSP installer
      { "williamboman/mason-lspconfig.nvim" },
    },
  },

  -- Optional: Python indent improvement (if needed)
  {
    "windwp/nvim-autopairs",           -- Auto-pairing for quotes, brackets
    ft = "python",
    config = function()
      require("nvim-autopairs").setup({
        fast_wrap = {},                 -- Define characters to wrap around
      })

      local npairs = require("nvim-autopairs")
      local Rule = require("nvim-autopairs.rule")

      -- Add rule for triple quotes (docstrings)
      npairs.add_rules({
        Rule('"""', '"""', "python")
          :with_pair(function(opts)
            local line = opts.line:sub(1, opts.pos - 1)
            return not (string.match(line, "%w$"))
          end),
      })
    end,
  },

  -- Keymaps for Python-specific LSP actions
  {
    "neovim/nvim-lspconfig",
    ft = "python",
    config = function()
      local opts = { buffer = true }

      -- Run Pytest on current file with F8
      vim.keymap.set("n", "<F8>", ":!pytest %<CR>", opts)
      vim.keymap.set("n", "<leader>tr", ":!pytest -v %:p<CR>", opts)  -- Test file
    end,
  },
}
```

#### 5. languages/go.lua - Go Support (~40 lines)

**Go productivity features:**

| Plugin | Purpose | Keybindings/Usage |
|--------|---------|-------------------|
| `neovim/nvim-lspconfig` | LSP server (gopls) via Mason | Automatic on `.go` files |
| `ckaznocha/neogit` | Git integration (optional) | `:Neogit` |

```lua
return {
  -- Go-specific keymaps and utilities
  {
    "neovim/nvim-lspconfig",
    ft = { "go", "gomod", "gowork" },
    config = function()
      local opts = { buffer = true }

      -- Run current Go file with F5
      vim.keymap.set("n", "<F5>", ":!go run %<CR>", opts)

      -- Test current package with F6
      vim.keymap.set("n", "<F6>", ":!go test -v ./...<CR>", opts)

      -- Format with goimports (includes imports cleanup)
      vim.keymap.set("n", "<leader>gfmt", ":!goimports -w %<CR>", opts)
    end,
  },

  -- Go-specific LSP configuration (overrides in Phase 5)
  {
    "folke/lazy.nvim",
    ft = { "go", "gomod" },
    dependencies = {
      { "williamboman/mason.nvim" },
      { "williamboman/mason-lspconfig.nvim" },
    },
  },

  -- Optional: Go playground integration
  {
    "chrisgrieser/nvim-gopher",        -- Interactive Go playground
    ft = "go",
    dependencies = { "nvim-telescope/telescope.nvim" },
    config = function()
      require("gopher").setup({})
    end,
  },

  -- Optional: Go doc preview on hover (enhanced)
  {
    "neovim/nvim-lspconfig",
    ft = "go",
    config = function()
      local opts = { buffer = true }

      vim.keymap.set("n", "<C-g>", ":!go doc %<CR>", opts)
    end,
  },
}
```

#### 6. languages/terraform.lua - Terraform/HCL Support (~40 lines)

**Infrastructure as Code tools:**

| Plugin | Purpose | Keybindings/Usage |
|--------|---------|-------------------|
| `neovim/nvim-lspconfig` | LSP server (terraform-ls) via Mason | Automatic on `.tf` files |
| `hashicorp/hcl-vim` | HCL syntax highlighting | Auto-detected by filetype |

```lua
return {
  -- Terraform/HCL-specific keymaps
  {
    "neovim/nvim-lspconfig",
    ft = { "terraform", "hcl" },
    config = function()
      local opts = { buffer = true }

      -- Validate current file with terraform validate
      vim.keymap.set("n", "<F5>", ":!terraform validate<CR>", opts)

      -- Format with terraform fmt
      vim.keymap.set("n", "<leader>tfmt", ":!terraform fmt -recursive .<CR>", opts)

      -- Init current directory
      vim.keymap.set("n", "<leader>ti", ":!terraform init<CR>", opts)
    end,
  },

  -- HCL syntax improvements (if needed beyond default)
  {
    "vim-hcl/hcl.vim",                -- Enhanced HCL syntax highlighting
    ft = "hcl",                       -- Attach to .tf files
  },

  -- Optional: Terraform completion improvements
  {
    "hashicorp/terraform-ls",         -- LSP server installed via Mason
    ft = "terraform",
    dependencies = {
      { "williamboman/mason.nvim" },
      { "williamboman/mason-lspconfig.nvim" },
    },
  },

  -- Module dependency visualization (optional)
  {
    "ckaznocha/neogit",                -- Git integration for Terraform repos
    ft = "terraform",
    keys = { "<leader>g", desc = "Git operations" }
  },
}
```

#### 7. languages/kubernetes.lua - Kubernetes/YAML Support (~30 lines)

**YAML validation and K8s tooling:**

| Plugin | Purpose | Keybindings/Usage |
|--------|---------|-------------------|
| `neovim/nvim-lspconfig` | LSP server (yamlls) via Mason | Automatic on `.yaml`, `.yml` files |
| `redhat/yaml-language-server` | YAML validation via Mason | Configured in Phase 5 |

```lua
return {
  -- Kubernetes-specific keymaps and utilities
  {
    "neovim/nvim-lspconfig",
    ft = { "yaml", "yml" },
    config = function()
      local opts = { buffer = true }

      -- Validate with kubeconftest (if installed)
      vim.keymap.set("n", "<F5>", ":!kubeconftest lint %<CR>", opts)

      -- Preview rendered YAML with yq (if installed)
      vim.keymap.set("n", "<leader>yp", ":!yq . %<CR>", opts)
    end,
  },

  -- Optional: K8s manifest validation plugin
  {
    "kubernetes/vim-kubernetes",       -- K8s syntax highlighting and snippets
    ft = { "yaml" },                   -- Attach to YAML files
    dependencies = {
      { "neovim/nvim-lspconfig" },
      { "williamboman/mason.nvim" },
      { "williamboman/mason-lspconfig.nvim" },
    },
  },

  -- Optional: Kubernetes context switching (kubectl integration)
  {
    "kubeshop/kubectl.vim",            -- kubectl command snippets
    ft = { "yaml" },
    keys = { "<leader>k", desc = "Kubernetes commands" }
  },

  -- YAML indentation improvements (optional)
  {
    "mzlogin/vim-yaml",                -- Better YAML handling
    ft = "yaml",
  },
}
```

#### 8. ansible.lua - Ansible Support (~30 lines)

**Configuration management tools:**

| Plugin | Purpose | Keybindings/Usage |
|--------|---------|-------------------|
| `neovim/nvim-lspconfig` | LSP server (ansible-language-server) via Mason | Automatic on `.yml`, `.yaml` Ansible files |
| `redhat/ansible-language-server` | Ansible-specific validation | Configured in Phase 5 |

```lua
return {
  -- Ansible-specific keymaps and utilities
  {
    "neovim/nvim-lspconfig",
    ft = { "yaml" },                   -- Ansible uses YAML playbooks
    config = function()
      local opts = { buffer = true }

      -- Validate playbook with ansible-playbook --syntax-check
      vim.keymap.set("n", "<F5>", ":!ansible-playbook --syntax-check %<CR>", opts)

      -- Dry-run execution (if inventory configured)
      vim.keymap.set("n", "<leader>td", ":!ansible-playbook -i inventory.ini % --check<CR>", opts)
    end,
  },

  -- Ansible syntax and snippets
  {
    "linuxniklas/ansible-vim",         -- Ansible syntax highlighting and snippets
    ft = "yaml",
    dependencies = {
      { "neovim/nvim-lspconfig" },
      { "williamboman/mason.nvim" },
      { "williamboman/mason-lspconfig.nvim" },
    },
  },

  -- Optional: Ansible inventory management helper
  {
    "ansible/ansible-vim",             -- Official Vim plugin for Ansible
    ft = "yaml",
    keys = { "<leader>a", desc = "Ansible commands" }
  },

  -- LSP configuration (overrides in Phase 5)
  {
    "neovim/nvim-lspconfig",
    ft = "yaml",
    config = function()
      local opts = { buffer = true }

      vim.keymap.set("n", "<leader>ar", ":!ansible-playbook -i inventory.ini %<CR>", opts)
    end,
  },
}
```

---

## LSP Integration (Phase 5 Preview)

The following LSP servers will be configured in Phase 5 with pinned versions via Mason:

| Language | Server | Version Pinning Strategy | Custom Settings |
|----------|--------|-------------------------|-----------------|
| Python | `pyright` | `lsp_versions.txt: pyright=1.1.379` | Enable strict type checking |
| Go | `gopls` | `lsp_versions.txt: gopls=v0.24.0` | Enable inlay hints, usePlaceholders |
| Terraform | `terraform-ls` | `lsp_versions.txt: terraform-ls=@v0.27.0` | Validate HCL syntax |
| Ansible | `ansible-language-server` | `lsp_versions.txt: ansible-language-server=1.3.0` | Playbook validation |
| Bash | `bash-language-server` | Always installed (no version pin) | Basic shell linting |
| YAML | `yamlls` | Always installed (no version pin) | Schema-based validation |

**Note**: Phase 5 will provide detailed LSP configuration with per-server customizations, error handling, and health checks.

---

## Implementation Checklist

### Phase 3: Core Settings

#### general.lua (~80 lines)
- [ ] Define `opt = vim.opt` for clean setting access
- [ ] Add appearance/UI settings (number, cursorline, signcolumn)
- [ ] Configure indentation behavior (expandtab, tabstop, smartindent)
- [ ] Set search behavior (ignorecase, smartcase, hlsearch)
- [ ] Enable clipboard integration (`unnamedplus`)
- [ ] Tune scrolling and UX parameters (scrolloff, wrap, termguicolors)
- [ ] Configure split behavior (splitbelow, splitright)

#### keymaps.lua (~120 lines)
- [ ] Set `vim.g.mapleader = " "` for Space as leader
- [ ] Create global navigation keymaps with clear descriptions
- [ ] Add file operation shortcuts (`<C-s>` save, `<C-q>` quit)
- [ ] Configure paste behavior to preserve register
- [ ] Map Q to Nop (prevent accidental quit)
- [ ] Document all mappings via `desc` field

#### lsp_config.lua (~60 lines)
- [ ] Define `default_on_attach` function with buffer-local keymaps
- [ ] Implement navigation, rename, code actions in on_attach
- [ ] Add formatting-on-save for servers that support it
- [ ] Create custom diagnostic signs with Unicode icons
- [ ] Set up default capabilities for completion and hover

#### autocmds.lua (~50 lines)
- [ ] Configure yank highlight feedback
- [ ] Add quickfix buffer `q` keymap
- [ ] Disable swapfiles for README and config files
- [ ] Wrap in clearable augroup for modularity

### Phase 4: Plugin Specifications

#### core.lua - Essential Plugins
- [ ] Install telescope.nvim with plenary dependency
- [ ] Configure fzf-native as backend (with build step)
- [ ] Set up telescope defaults (ripgrep usage, keybindings)
- [ ] Add nvim-surround plugin for pair editing
- [ ] Ensure lazy-loading triggers are defined

#### editor.lua - Editor Enhancements
- [ ] Install fzf-lua as alternative fuzzy finder
- [ ] Configure Neo-tree file explorer with dependencies
- [ ] Set up keymaps for file/buffer operations
- [ ] Add devicons dependency for file icons

#### ui.lua - Visual Polish
- [ ] Install TokyoNight colorscheme (priority 1000)
- [ ] Configure custom highlight overrides for readability
- [ ] Set up lualine statusline with git branch, progress
- [ ] Install bufferline for tab-like interface
- [ ] Add devicons dependency

#### languages/python.lua - Python Support
- [ ] Define filetype-specific keymaps (F5 run, F8 test)
- [ ] Configure nvim-autopairs for triple-quote docstrings
- [ ] Set up LSP attachment with Python-specific customizations

#### languages/go.lua - Go Support
- [ ] Add Go file type detection (`go`, `gomod`, `gowork`)
- [ ] Create F5/F6 keymaps for run/test operations
- [ ] Configure goimports formatting shortcut
- [ ] Set up LSP attachment with gopls customizations

#### languages/terraform.lua - Terraform Support
- [ ] Define `.tf` and `.hcl` filetype handlers
- [ ] Add validate/fmt/init shortcuts (F5, `<leader>tfmt`, etc.)
- [ ] Include HCL syntax plugin dependency
- [ ] Configure LSP attachment with terraform-ls settings

#### languages/kubernetes.lua - K8s Support
- [ ] Set up YAML filetype handlers
- [ ] Add kubeconftest/yq integration keymaps (if available)
- [ ] Install vim-kubernetes for enhanced syntax
- [ ] Configure yamlls LSP attachment

#### ansible.lua - Ansible Support
- [ ] Define Ansible playbook validation shortcuts
- [ ] Add ansible-vim plugin dependency
- [ ] Create dry-run execution keymap with inventory reference
- [ ] Configure LSP attachment with ansible-language-server settings

---

## File Creation Summary

| File | Lines | Priority | Dependencies |
|------|-------|----------|--------------|
| `src/lua/config/general.lua` | ~80 | **Critical** | None |
| `src/lua/config/keymaps.lua` | ~120 | **Critical** | general.lua (via order) |
| `src/lua/config/lsp_config.lua` | ~60 | High | None |
| `src/lua/config/autocmds.lua` | ~50 | Medium | None |
| `src/lua/plugins/core.lua` | ~60 | **Critical** | lazy.nvim (main) |
| `src/lua/plugins/editor.lua` | ~50 | High | core.lua |
| `src/lua/plugins/ui.lua` | ~100 | High | core.lua |
| `src/lua/plugins/python.lua` | ~50 | Medium | lsp_config |
| `src/lua/plugins/go.lua` | ~40 | Medium | lsp_config |
| `src/lua/plugins/terraform.lua` | ~40 | Medium | lsp_config |
| `src/lua/plugins/kubernetes.lua` | ~30 | Low-Medium | lsp_config |
| `src/lua/plugins/ansible.lua` | ~30 | Low-Medium | lsp_config |

**Total**: ~760 lines of configuration code across 12 files.

---

## Testing & Verification Plan

### Phase 3 (Core Settings) Manual Tests

#### general.lua verification
- [ ] `nvim --version` shows Neovim with LuaJIT
- [ ] Line numbers display correctly (`set number`)
- [ ] Search ignores case by default, but respects uppercase (`/Test`, `/test`)
- [ ] Yanked text highlights briefly before returning to normal background
- [ ] Terminal supports true color (run `:terminal` and observe colors)

#### keymaps.lua verification
- [ ] `<Space>` functions as leader key for all custom mappings
- [ ] `<C-s>` saves file without leaving current mode
- [ ] `<C-q>` quits Neovim (with unsaved changes prompt)
- [ ] `Q` does nothing (mapped to Nop, prevents accidental quit)
- [ ] Visual selection with `V` selects from first non-blank to end of line

#### lsp_config.lua verification
- [ ] Open a Python file and trigger LSP attach (`:LspInfo`)
- [ ] `gd` jumps to definition in supported files
- [ ] `[d`/`]d` navigate between diagnostics
- [ ] Formatting on save works for servers that support it

#### autocmds.lua verification
- [ ] Yank text and see brief highlight feedback
- [ ] Open quickfix buffer (`:copen`) and press `q` to close
- [ ] README files do not create swapfiles (check `.swp` presence)

### Phase 4 (Plugin Specifications) Manual Tests

#### core.lua verification
- [ ] `<Space>ff` opens telescope file finder with ripgrep backend
- [ ] `<Space>fg` performs live grep across project
- [ ] `cs"` changes surrounding quotes; `ds(` deletes parentheses
- [ ] Plugin loads lazily (check startup time with `:profile start profile.log`)

#### editor.lua verification
- [ ] `<leader>e` opens Neo-tree file explorer sidebar
- [ ] fzf-lua fuzzy finder works without external fzf binary
- [ ] File icons display correctly in both tools

#### ui.lua verification
- [ ] TokyoNight colorscheme applied (`:colorscheme tokyonight`)
- [ ] lualine shows git branch, filename, cursor position
- [ ] bufferline displays open buffers with LSP diagnostic icons
- [ ] Right mouse button disabled (no default context menu)

#### languages/ verification
- [ ] `.py` file opens and Python LSP attaches automatically
- [ ] `<F5>` runs current Python file in terminal
- [ ] Go files trigger gopls on open (`:LspInfo`)
- [ ] Terraform files validate with terraform-ls on save
- [ ] YAML files show yamlls diagnostics for syntax errors

---

## Dependencies & Installation Order

### External Tool Requirements

| Tool | Purpose | Install Command (macOS) | Install Command (Linux) |
|------|---------|------------------------|-------------------------|
| `git` | Version control, plugin installation | `brew install git` | `sudo apt install git` |
| `curl` | Download installer and binaries | Already installed | `sudo apt install curl` |
| `ripgrep` | Faster file search (telescope) | `brew install rg` | `sudo apt install ripgrep` |
| `fzf` | Fuzzy finder backend (optional) | `brew install fzf` | `sudo apt install fzf` |

### Plugin Dependencies (installed via lazy.nvim)

1. **Core**: plenary.nvim, telescope-fzf-native, nvim-surround
2. **Editor**: fzf-lua, neo-tree, devicons
3. **UI**: tokyonight.nvim, lualine, bufferline
4. **Language-specific**: Python, Go, Terraform, K8s, Ansible plugins

### Mason LSP Servers (installed via install.sh)

- `pyright` - Python language server
- `gopls` - Go language server
- `terraform-ls` - Terraform/HCL language server
- `ansible-language-server` - Ansible YAML validation
- `bash-language-server` - Bash scripting support
- `yamlls` - YAML schema-based validation

---

## Risk Assessment & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Telescope fails to load ripgrep | Medium | Low | Include fallback to vim-grep in telescope config |
| fzf-native compilation fails on some systems | Medium | Low | Use fzf-lua as alternative (no native binary needed) |
| Mason LSP installation times out | Low | High | Implement retry logic with exponential backoff in installer |
| Colorscheme conflicts with terminal theme | Low | Low | Provide fallback colorscheme option in config |
| Git integration fails on non-Git repositories | Medium | Low | lualine gracefully shows "no repo" status |

---

## Next Steps After Approval

1. **Create Phase 2 Bootstrap Design** (if not already complete) - minimal init.lua entry point
2. **Implement Phase 3 Core Settings** - write all four config files in `src/lua/config/`
3. **Implement Phase 4 Plugin Specifications** - create plugin directories and spec files
4. **Update Installer Script** - add Node.js check for markdown preview, verify LSP installation commands
5. **Phase 5 LSP Configuration** - detailed server-specific settings with error handling
6. **Testing & Documentation** - run full installation on clean system, write README

---

## Recommended Implementation Order

```
Day 1: Phase 3 Core Settings
├── general.lua (30 min)
├── keymaps.lua (45 min)
├── lsp_config.lua (30 min)
└── autocmds.lua (20 min)

Day 2: Phase 4 Plugin Specifications - Core & UI
├── core.lua (telescope, surround) - 45 min
├── editor.lua (fzf-lua, neo-tree) - 30 min
└── ui.lua (tokyonight, lualine, bufferline) - 60 min

Day 3: Phase 4 Plugin Specifications - Languages
├── python.lua - 45 min
├── go.lua - 30 min
├── terraform.lua - 30 min
├── kubernetes.lua - 20 min
└── ansible.lua - 20 min

Day 4: Integration & Testing
├── Verify all plugins load correctly
├── Test LSP attachment on sample files
├── Run installer on clean system
└── Document any issues and fixes
```

**Total estimated implementation time**: ~15-20 hours of focused work.

---

## Approval Required Before Implementation

Please review this plan and confirm:
1. **Phase 3 scope is acceptable** - core settings with essential keymaps only
2. **Plugin selections are appropriate** - all target languages covered
3. **Implementation order makes sense** - Phase 3 before Phase 4
4. **Testing approach is thorough enough** - manual tests listed above

Once approved, I will proceed to write the implementation plan using the `writing-plans` skill.
