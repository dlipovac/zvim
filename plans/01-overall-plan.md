# zvim - Neovim Configuration Project Plan

## Context

**Problem**: You need a portable, reproducible Neovim configuration that can be installed on any host and immediately provides a fully-featured development environment for Python, Go, Terraform, Bash, Ansible, and Kubernetes work.

**Solution**: An installer script (`install.sh`) that can be piped to bash, which installs all dependencies (language servers, tools) and sets up `~/.config/nvim/` ready to run out of the box.

---

## Approach: Phased Exploration & Refinement

Instead of implementing everything at once, we'll explore each section in detail first, creating refined sub-plans for each component before implementation begins.

### Original High-Level Plan (Preserved)

**Project Structure**:
```
zvim/
├── install.sh           # Main installer script (pipeable via curl | bash)
├── src/                 # Neovim configuration source
│   ├── init.lua         # Minimal bootstrap that loads lazy.nvim
│   └── lua/
│       ├── config/      # Core settings (general.lua, keymaps.lua, lsp_config.lua)
│       ├── plugins/     # Plugin specs organized by category (core, ui, languages/)
│       └── lsp/         # LSP configuration (handlers.lua, servers.lua)
├── README.md            # Project documentation and usage instructions
└── .gitignore
```

**Key Design Decisions**:
- **Plugin Manager**: `lazy.nvim` by folke (fast lazy-loading, built-in updater)
- **LSP Management**: Mason + mason-lspconfig (automated LSP installation)
- **File Copy**: Files copied to ~/.config/nvim/ with automatic backup

**Language Servers via Mason**: LuaLS, pyright, gopls, terraform-ls, bash-language-server, yamlls

---

## Exploration Phases

Each phase below will be explored in detail before moving to the next. For each phase:
1. Research best practices and common patterns
2. Identify specific requirements for our use case
3. Create a detailed sub-plan with concrete implementation steps
4. Get approval before proceeding to implementation

### Phase 1: Installer Script (`install.sh`)

**Exploration Questions**:
- What's the safest pattern for pipeable installers (e.g., dotfiles bootstrap, Homebrew)?
- How do we handle OS detection (macOS vs Linux) robustly?
- What error handling patterns work best for idempotent scripts?
- Should we support flags like `--dry-run`, `--force`, `--skip-tools`?

**Sub-plan Deliverables**:
- Complete installer script structure with functions
- Environment detection logic (OS, Neovim version, required tools)
- Backup and file copy strategy
- Error handling and rollback mechanisms
- Command-line argument parsing

### Phase 2: Bootstrap Configuration (`src/init.lua`)

**Exploration Questions**:
- What's the minimal bootstrap pattern for lazy.nvim?
- How do we handle first-run vs subsequent runs cleanly?
- Should we include built-in colorscheme fallbacks?
- What performance optimizations matter (concurrency, disabled plugins)?

**Sub-plan Deliverables**:
- Bootstrap file that discovers/installs lazy.nvim if missing
- Plugin loading structure with imports
- Performance settings (concurrency, disabled plugins)

### Phase 3: Core Settings (`src/lua/config/`)

**Exploration Questions**:
- What are the essential editor preferences for a modern dev environment?
- How do we handle clipboard integration across platforms?
- What search behavior works best (smartcase, hlsearch)?
- What keybindings should be global vs buffer-local?

**Sub-plan Deliverables**:
- general.lua: Core settings (indentation, clipboard, search, UI preferences)
- keymaps.lua: Global bindings with `<Space>` as leader, hierarchical structure
- lsp_config.lua: LSP defaults and common capabilities
- autocmds.lua: Filetype-specific auto commands

### Phase 4: Plugin Specifications (`src/lua/plugins/`)

**Exploration Questions**:
- What essential plugins should be included by default?
- How do we organize plugin specs for maintainability?
- Which UI enhancements are worth the complexity (lualine, bufferline)?
- Language-specific plugins that add real value vs nice-to-have?

**Sub-plan Deliverables**:
- core.lua: Essential plugins (telescope, nvim-surround)
- ui.lua: Statusline (lualine), buffers, colorscheme (tokyonight)
- languages/python.lua: Python tools and LSP config
- languages/go.lua: Go-specific productivity features
- languages/terraform.lua: Terraform/HCL support
- languages/kubernetes.lua: YAML/K8s validation helpers

### Phase 5: LSP Configuration (`src/lua/lsp/`)

**Exploration Questions**:
- How do we structure LSP handlers for reusability?
- What Mason settings work best for our language servers?
- Which per-server customizations are essential (gopls hints, lua_ls workspace)?
- How do we handle LSP attach events and buffer-local keymaps?

**Sub-plan Deliverables**:
- handlers.lua: Custom LSP capability handlers (completion, inlay hints, diagnostics)
- servers.lua: Mason server definitions with per-server settings
- config_map.lua: Per-language configuration overrides

### Phase 6: Testing & Documentation

**Exploration Questions**:
- What tests are most valuable for an installer script?
- How do we validate Neovim config loading without full UI?
- What documentation is essential for users installing this?
- Should we include troubleshooting guide for common issues?

**Sub-plan Deliverables**:
- Unit tests for installer (bats framework)
- Integration test for config loading
- README with installation instructions, feature list, troubleshooting

---

## Recommended Exploration Order

1. **Phase 1: Installer Script** - Foundation that others depend on
2. **Phase 2: Bootstrap Configuration** - Core entry point
3. **Phase 3: Core Settings** - Essential editor behavior
4. **Phase 4: Plugin Specifications** - Feature-rich experience
5. **Phase 5: LSP Configuration** - Language support details
6. **Phase 6: Testing & Documentation** - Polish and usability

---

## Next Steps

**Phase 1**: Installer Script - Design complete (see `01-phase1-installer-subplan.md`)
**Phase 2**: Bootstrap Configuration - Design complete (see `02-phase2-bootstrap-design.md`)

Ready to begin implementation of Phase 1 or continue exploring remaining phases.
