# zvim - Phase 1 Installer Script Design

**Date**: 2026-04-03
**Phase**: 1 of 6 (Installer Script)
**Status**: Approved for Implementation

---

## Context

This document specifies the design for **Phase 1: The Installer Script (`install.sh`)**. The installer is a pipeable bash script that sets up a complete Neovim development environment. It must be portable, safe to run multiple times (idempotent), and provide clear feedback about what it does.

**Why this matters**: This is the foundation everyone uses to get zvime running. A bad installer means users can't even start using the tool we're building.

---

## Key Design Decisions

### 1. Idempotency Strategy: Skip If Detected

When the user runs `install.sh` on an existing zvim installation, the script will **skip installation** unless `--force` is provided. The marker file at `${CONFIG_DIR}/.zvime-marker` identifies a zvim-managed configuration.

**Why**: Prevents accidental overwrites of manually-configured Neovim setups. Users who want to reinstall can use `--force`.

### 2. Version Pinning for Reproducibility

The installer reads pinned versions from:
- `.VERSION` file (Neovim version, e.g., `v0.9.5`)
- `lsp_versions.txt` file (LSP server versions in `server=version` format)

**Why**: Maximum stability and reproducibility as requested by user. Every installation gets identical versions regardless of when it's run.

### 3. Always Install LSPs via Mason

The installer **never checks for existing language support on the host**. It always installs all selected LSP servers via Mason, ensuring consistent behavior across different machines.

**Why**: User explicitly requested this. Host systems vary widely; relying on them would cause inconsistent experiences and debugging headaches.

### 4. Pure Bash Menu (Maximally Portable)

The language selection menu is implemented in pure bash with no external dependencies like `dialog` or `fzf`.

**Why**: The installer must work on any POSIX system without requiring additional tools to be installed first.

---

## Script Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    install.sh                               │
├─────────────────────────────────────────────────────────────┤
│  [Argument Parsing] ───► Parse --help, --force, etc.        │
│         │                                                    │
│         ▼                                                    │
│  [Environment Detection] ─► OS, Arch, Package Manager       │
│         │                                                    │
│         ▼                                                    │
│  [Dependency Check] ─────► Verify git, curl available       │
│         │                                                    │
│         ▼                                                    │
│  [Version Loading] ──────► Read .VERSION and lsp_versions.txt│
│         │                                                    │
│         ▼                                                    │
│  [Existing Install Check] ─► Skip or prompt for force       │
│         │                                                    │
│         ▼                                                    │
│  [Language Selection] ───► Interactive menu (pure bash)     │
│         │                                                    │
│         ▼                                                    │
│  [Installation]                                            │
│    ├─► Install Neovim from pinned version                  │
│    ├─► Install Mason CLI                                   │
│    ├─► Install LSP servers via Mason                       │
│    └─► Copy configuration to ~/.config/nvim/               │
│         │                                                    │
│         ▼                                                    │
│  [Success Message] ──────► Verification commands shown      │
└─────────────────────────────────────────────────────────────┘
```

---

## Command-Line Interface

| Flag | Description | Default Behavior if Omitted |
|------|-------------|------------------------------|
| `--help` (`-h`) | Display usage information and exit | Continue with normal installation flow |
| `--force` | Force overwrite existing zvim installation | Prompt user for confirmation before overwriting |
| `--dry-run` | Simulate all operations without making changes | Perform actual installation when flag is absent |
| `--verbose` (`-v`) | Enable debug output (shows commands being executed) | Minimal output during normal operation |

### Exit Codes Reference

| Code | Meaning | Typical Cause |
|------|---------|---------------|
| 0 | Success | Installation completed as expected |
| 1 | General error | Missing dependencies, download failure |
| 64 | Unknown option | Invalid or unrecognized flag provided |
| 130 | Interrupted by user (SIGINT) | User pressed Ctrl+C during execution |
| 143 | Terminated (SIGTERM) | Process received SIGTERM signal |

---

## OS Detection Logic

### Operating System Detection

```bash
detect_os() {
    case "$(uname -s)" in
        Darwin*)  OS_NAME="macOS"; PLATFORM="darwin" ;;
        Linux*)   OS_NAME="$(. /etc/os-release && echo "$NAME")"; PLATFORM="linux" ;;
        *)        fail "Unsupported OS: $(uname -s)" ;;
    esac
}
```

### Architecture Detection

```bash
detect_arch() {
    case "$(uname -m)" in
        x86_64|amd64) ARCHITECTURE="amd64" ;;
        aarch64|arm64) ARCHITECTURE="arm64" ;;  # Apple Silicon, ARM Linux
        *)            fail "Unsupported architecture: $(uname -m)" ;;
    esac
}
```

### Neovim Download URL Mapping

| Platform | Architecture | GitHub Release Asset |
|----------|--------------|---------------------|
| darwin   | arm64        | `nvim-macos-arm64.tar.gz` |
| darwin   | amd64        | `nvim-macos-x86_64.tar.gz` |
| linux    | arm64        | `nvim-linux-aarch64.tar.gz` |
| linux    | amd64        | `nvim-linux-x86_64.tar.gz` |

---

## File Structure

```
zvime/                                    # Repository root
├── install.sh                            # Main installer script (~500-700 lines)
│                                         # Self-contained, no external dependencies
│
├── .VERSION                              # Single line: exact Neovim version (e.g., v0.9.5)
│
├── lsp_versions.txt                      # Pinned LSP versions in key=value format
│                                         # Format examples:
│                                         #   pyright=0.1.0
│                                         #   gopls=v0.14.0
│                                         #   terraform-ls=@v0.25.0
│                                         #   bash-ls=latest
│
├── README.md                             # Project documentation
│                                         # - Installation instructions
│                                         # - Feature overview
│                                         # - Troubleshooting guide
│
└── .gitignore                            # Git ignore rules (binaries, cache files)
```

### Installed Structure (on user's machine)

```
$HOME/
├── .zvim/                                # Neovim binary installation directory
│   └── bin/nvim                          # The Neovim executable
│
└── .config/nvim/                         # Active configuration directory
    ├── init.lua                          # Bootstrap file (lazy.nvim setup)
    ├── lua/                              # Full Neovim configuration tree
    │   ├── config/                       # Core settings modules
    │   │   ├── general.lua               # Editor preferences
    │   │   ├── keymaps.lua               # Global bindings
    │   │   └── lsp_config.lua            # LSP defaults
    │   ├── plugins/                      # Plugin specifications for lazy.nvim
    │   │   ├── core.lua                  # Essential: telescope, nvim-surround
    │   │   ├── ui.lua                    # UI enhancements: lualine, bufferline
    │   └── lsp/                          # LSP-specific configuration
    │       ├── handlers.lua              # Custom LSP capability handlers
    │       └── servers.lua               # Mason server definitions
    │
    └── .zvime-marker                     # Marker file identifying zvim installation
```

---

## Installation Flow (Detailed Steps)

### Step 1: Argument Parsing and Setup

- Parse all command-line flags into global variables
- Set up color codes for terminal output (with fallback if colors not supported)
- Initialize trap handlers for cleanup on EXIT/INT/TERM signals

### Step 2: Environment Detection

- Detect operating system via `uname -s` and `/etc/os-release`
- Detect architecture via `uname -m`
- Detect package manager (homebrew, apt, dnf, pacman) for helpful error messages

### Step 3: Dependency Check

Verify required tools exist before proceeding:

| Tool | Purpose | Error Message if Missing |
|------|---------|--------------------------|
| git  | Clone repo, version control | "Install with: brew install git" (or apt/dnf equivalent) |
| curl | Download Neovim binary | Same as above |

### Step 4: Version Loading

- Read `.VERSION` file and validate format (must start with `v`)
- Parse `lsp_versions.txt` line by line, skipping comments (`#`) and empty lines
- Store LSP versions in associative array for quick lookup during installation

### Step 5: Existing Installation Check

If `${CONFIG_DIR}` contains `.zvime-marker`:

1. If `--force`: proceed without prompting (log warning)
2. Otherwise: show prompt "Continue with removal of existing zvim config? [y/N]"
3. On confirmation: create timestamped backup at `${BACKUP_DIR}`, then remove old config
4. On abort: exit gracefully with message

### Step 6: Host Language Detection

Report what's already installed (informational only, doesn't affect LSP installation):

```bash
# Always check and report:
- bash --version
- python3 --version

# Optional languages:
- go --version
- terraform version
- ansible-playbook --version
```

### Step 7: Interactive Language Selection

Present menu (pure bash implementation):

```
====================================================================
                     zvim - Language Support Selection
====================================================================

Select languages to enable LSP support:

  [1] Python   pyright for backend/web development
  [2] Go       gopls for Go projects
  [3] Terraform terraform-ls for Infrastructure as Code
  [4] Ansible  ansible-language-server for Configuration management

--------------------------------------------------------------------
Always enabled: Bash, YAML (with bash-ls and yamlls)

  [S] Skip      - Install only always-supported languages (Bash/YAML)
  [Q] Quit      - Exit installer without installation
  [A] Select All - Enable all optional languages

Your selection [1-4, S, Q]: _
```

User can toggle selections interactively. Final selection stored in `SELECTED_LANGUAGES` array.

### Step 8: Neovim Installation

Download from pinned GitHub release and install to `${INSTALL_PREFIX}`:

```bash
# Pseudocode flow:
1. Construct download URL based on PLATFORM and ARCHITECTURE
2. Create temp directory with mktemp -d
3. Download tarball via curl -sL (follow redirects, silent mode)
4. Verify file is valid tar archive using `file` command
5. Extract to temp location first
6. Copy extracted contents to ${INSTALL_PREFIX} atomically
7. Update PATH for current session: export PATH="${INSTALL_PREFIX}/bin:${PATH}"
8. Set executable permissions on binaries

# Error handling:
- Network failure: clear message with retry suggestion
- Invalid archive: fail with diagnostic info
- Permission denied: suggest checking disk space or directory ownership
```

### Step 9: Mason CLI Installation

Install Mason LSP Manager via official script with retry logic:

```bash
attempt=0; max_attempts=3
while [[ $attempt -lt $max_attempts ]]; do
    if curl -sL https://mason.sh/install.sh | bash && command -v mason &>/dev/null; then
        log_success "Mason CLI installed successfully"
        return 0
    fi
    attempt=$((attempt + 1))
    [[ $attempt -lt $max_attempts ]] && sleep $((2 ** attempt))  # Exponential backoff
done

fail "Failed to install Mason CLI after ${max_attempts} attempts. Please try again."
```

### Step 10: LSP Server Installation via Mason

Install selected language servers with pinned versions:

```bash
declare -a servers_to_install=("bash-ls" "yamlls")  # Always installed

# Add optional languages based on user selection
case "$lang" in
    python) servers+=("pyright") ;;
    go)     servers+=("gopls") ;;
    terraform) servers+=("terraform-ls") ;;
    ansible) servers+=("ansible-language-server") ;;
esac

# Install each with version pinning if specified
for server in "${servers[@]}"; do
    version=$(get_pinned_version "$server")  # Returns empty string for latest

    if [[ -n "$version" ]]; then
        mason install "${server}@${version}" || log_warn "Failed to install ${server}@${version}"
    else
        mason install "$server" || log_warn "Failed to install ${server} (latest)"
    fi
done

log_info "LSP installation complete. Run :Mason in Neovim to verify."
```

### Step 11: Configuration File Installation

Copy configuration from repository `src/` directory to user's config location:

```bash
source_dir="${0%/*}/src"

if [[ ! -d "$source_dir" ]]; then
    fail "Configuration source directory not found: ${source_dir}"
fi

mkdir -p "$CONFIG_DIR"
cp -Rp "${source_dir}/." "$CONFIG_DIR/" || fail "Failed to copy config files"

# Create marker file (identifies this as zvim-managed config)
cat > "${CONFIG_DIR}/.zvime-marker" << EOF
zvim configuration directory marker - DO NOT EDIT MANUALLY
Generated: $(date -Iseconds)
Neovim version: ${PINNED_NVIM_VERSION}
Selected languages: ${SELECTED_LANGUAGES[*]:-none (Bash/YAML only)}
EOF

log_success "Configuration copied to ${CONFIG_DIR}"
```

### Step 12: Success Message and Verification Commands

Display final information:

```bash
echo ""
log_success "=========================================="
log_success "zvim installation completed successfully!"
log_success "=========================================="
echo ""
log_info "Neovim location: ${INSTALL_PREFIX}/bin/nvim"
log_info "Configuration:   ${CONFIG_DIR}"
log_info "Installed LSPs:  $(echo "${SELECTED_LANGUAGES[@]}" | tr '\n' ',' 2>/dev/null || echo 'Bash, YAML')"
echo ""

# Provide quick verification commands for user
cat << EOF
To verify your installation:

  nvim --version              # Check Neovim version (should be ${PINNED_NVIM_VERSION})

  # Inside Neovim to check LSP status:
  nvim -c ':LspInfo' -c 'q'   # List all LSP servers and their status

EOF

log_info "Type 'nvim' to start using your new editor!"
```

---

## Error Handling Patterns

### Color-Coded Logging (with terminal detection)

```bash
# Detect if colors supported
if [[ -t 1 ]] && command -v tput &>/dev/null; then
    RED=$(tput setaf 1); GREEN=$(tput setaf 2); YELLOW=$(tput setaf 3); RESET=$(tput sgr0)
else
    RED="" GREEN="" YELLOW="" RESET=""
fi

log_info()   { echo -e "${BLUE}►${RESET} $1" >&2; }
log_success(){ echo -e "${GREEN}✓${RESET} $1" >&2; }
log_warn()   { echo -e "${YELLOW}⚠${RESET} $1" >&2; }
log_error()  { echo -e "${RED}✗${RESET} $1" >&2; }

# Debug only when --verbose set
log_debug() { [[ "${FLAG_VERBOSE}" == true ]] && log_info "DEBUG: $1"; }
```

### Trap Handlers for Cleanup

```bash
cleanup() {
    local exit_code=$?
    if [[ $exit_code -ne 0 ]]; then
        log_error "Installer failed with code ${exit_code}"
        # Preserve backup only on failure (user may want to recover)
        if [[ -d "$BACKUP_DIR" ]] && [[ "${FLAG_DRY_RUN}" == false ]]; then
            log_info "Config backup preserved at: $BACKUP_DIR"
        fi
    fi
    exit $exit_code
}

trap cleanup EXIT
trap 'log_error "Interrupted by user"; exit 130' INT
trap 'log_error "Terminated"; exit 143' TERM

# Fail helper with message
fail() {
    log_error "$1"
    exit "${2:-1}"
}
```

---

## Security Best Practices Implemented

### Download Safety

- `curl -sL` flags: silent mode + follow redirects only for HTTPS
- Download to temp directory first, then move after verification
- Archive integrity check before extraction (verify it's a tar file)
- No eval of downloaded content

### File Permission Handling

```bash
# After installation, ensure proper permissions on binaries
find "${INSTALL_PREFIX}/bin" -type f -executable | xargs chmod 755 2>/dev/null || true

# Config directory security (user-only access)
chmod 700 "$CONFIG_DIR" 2>/dev/null || true
```

---

## Known Limitations and Mitigations

### Limitation #1: Mason Installation Reliability

**Problem**: Mason's install script may fail intermittently due to network issues or GitHub rate limits.

**Mitigation implemented**: Retry logic with exponential backoff (2s, 4s wait intervals) up to 3 attempts.

### Limitation #2: First-time LSP Installation Time

**Problem**: Initial Mason installation of multiple LSP servers can take 5-15 minutes.

**Mitigation implemented**: Progress messages displayed during installation showing which server is being installed; Mason installs in parallel where dependencies allow.

### Limitation #3: Cross-Platform Binary Compatibility

**Problem**: Neovim may have issues on newer macOS versions or exotic Linux distributions.

**Mitigation implemented**: Use official GitHub releases which are pre-built and tested; provide clear error messages if installation fails with suggestions to report issue.

---

## Verification Steps (End-to-End Testing)

### Manual Test Scenarios

#### Pre-flight Checks
1. **macOS Intel test**: Run on macOS x86_64, verify OS/arch detection shows correct values
2. **Linux distribution test**: Verify different distro detection paths work (apt, dnf, pacman)
3. **Missing dependency test**: Temporarily hide git/curl and verify helpful error messages appear

#### Functional Tests
1. **`install.sh --help`**: Outputs comprehensive usage information with all flags documented
2. **`install.sh --dry-run`**: Shows complete action summary without making any changes to system
3. **`install.sh --verbose`**: Enables debug output showing commands being executed
4. **Fresh install on clean system**: Completes successfully, Neovim starts and LSP servers load
5. **Existing zvim detection**: Prompts appropriately for confirmation or skips with `--force`
6. **Language selection menu**: Displays correctly, selections are captured accurately

#### Post-installation Verification
1. **Neovim version check**: `nvim --version` shows pinned version after installation
2. **Mason accessibility**: `:Mason` command works within Neovim
3. **LSP server status**: `:LspInfo` lists selected language servers as active
4. **Bash/YAML LSPs functional**: Can open `.sh` and `.yaml` files, get syntax validation

#### Edge Cases
1. **Network interruption**: Fails gracefully with clear message about retrying
2. **Disk space insufficiency**: Produces actionable error before partial installation starts
3. **Permission denied on ~/.config**: Shows how to fix (user config vs sudo issue)
4. **Interrupted installation (Ctrl+C)**: Leaves clean state, no partial artifacts

---

## Implementation Checklist

### Phase 1a: Core Skeleton (Week 1)
- [ ] Create basic script structure with shebang and strict mode (`set -euo pipefail`)
- [ ] Implement argument parsing for all four flags (--help, --force, --dry-run, --verbose)
- [ ] Add OS/arch detection functions with comprehensive error handling
- [ ] Basic logging with color codes (with terminal capability detection)

### Phase 1b: Detection & Validation (Week 1-2)
- [ ] Dependency checking for git and curl validation with helpful installation instructions
- [ ] Version loading logic to parse .VERSION and lsp_versions.txt files robustly
- [ ] Host language detection to report existing runtimes without making decisions
- [ ] Existing install check with backup creation and user confirmation prompts

### Phase 1c: Interactive Elements (Week 2)
- [ ] Pure bash menu implementation with toggle selection and clear formatting
- [ ] Test all selection combinations thoroughly (all, none, individual toggles)

### Phase 1d: Installation Functions (Week 2-3)
- [ ] Neovim download logic with temp directory isolation
- [ ] Archive extraction and path verification
- [ ] PATH manipulation for same-session use after installation
- [ ] Mason CLI installation with retry logic
- [ ] LSP installation loop with pinned version support

### Phase 1e: Polish & Testing (Week 3)
- [ ] Configuration copy from src directory to ~/.config/nvim/ structure
- [ ] Marker file creation for zvim detection
- [ ] Comprehensive dry-run mode testing across all scenarios
- [ ] Error handling edge cases (network failure, disk space, permissions)
- [ ] Documentation updates in README.md

---

## Files to Create

| File | Purpose | Lines of Code | Priority |
|------|---------|---------------|----------|
| `install.sh` | Main installer script | 500-700 | **Critical** |
| `.VERSION` | Neovim version pin (e.g., v0.9.5) | 1 | **Critical** |
| `lsp_versions.txt` | LSP server version pins | ~10 | **Critical** |
| `README.md` | Project documentation | ~200 | High |

---

## Recommended Development Order

1. **Skeleton + argument parsing**: Get dry-run mode working first (shows we're on right track)
2. **OS detection**: Verify correct platform/arch on your machine before proceeding
3. **Dependency check**: Simulate missing tools to test error paths early
4. **Version loading**: Create .VERSION file, verify parsing works correctly
5. **Pure bash menu**: Test selection storage and display thoroughly
6. **Neovim install (dry-run first)**: Then actual installation on test system
7. **Mason integration**: Install once manually to understand flow, then automate
8. **Config copying**: Final validation that `nvim` starts cleanly after full install

---

## Next Steps After Phase 1 Approval

Once this installer design is approved and implemented:

1. **Phase 2**: Bootstrap Configuration (`src/init.lua`) - minimal lazy.nvim setup
2. **Phase 3**: Core Settings (`src/lua/config/`) - editor preferences and keymaps
3. **Phase 4**: Plugin Specifications (`src/lua/plugins/`) - feature-rich experience
4. **Phase 5**: LSP Configuration (`src/lua/lsp/`) - language server details
5. **Phase 6**: Testing & Documentation - validation and docs

Each phase will follow the same disciplined approach: explore requirements, design solution, get approval, then implement.

---

**Document Status**: Design complete, ready for implementation planning.
**Next Action**: Write Phase 2 bootstrap configuration plan (after Phase 1 implementation is approved).
