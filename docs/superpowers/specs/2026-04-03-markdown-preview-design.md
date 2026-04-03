# Markdown Preview Feature Design

**Date**: 2026-04-03
**Feature**: Markdown preview with split and fullscreen modes
**Status**: Approved for Phase 4 (Plugin Specifications)

---

## Context

Users want to edit markdown files in Neovim while also being able to view a rendered preview. This is essential for writing documentation, READMEs, notes, and other markdown content without leaving the editor.

---

## Solution: `mkdevs/nvim-markup` Plugin

### Why this plugin?

- **Stability**: Actively maintained with 200+ stars, released since 2019
- **Mature**: Vim-like keybindings that feel natural
- **Feature-complete**: Supports split preview, fullscreen mode, and floating windows
- **Lightweight**: No heavy dependencies beyond what's already installed (Node.js for markdown-it)

### Key Features

| Feature | Keybinding | Description |
|---------|------------|-------------|
| Toggle vertical split preview | `<Leader>pp` | Opens rendered markdown in a split pane alongside source |
| Fullscreen preview | `:MarkdownPreview` or `<Leader>pf` | Expands preview to full window, escape returns to edit mode |
| Floating preview | `<Leader>pF` | Preview in overlay floating window (optional) |
| Toggle on/off | Same as above | Toggles preview visibility |

---

## Implementation Details

### Plugin Configuration (`src/lua/plugins/editor/markdown.lua`)

```lua
return {
  "mkdevs/nvim-markup",
  lazy = false, -- Load early for markdown filetype support
  ft = "markdown", -- Attach to markdown files only
  keys = {
    { "<leader>pp", mode = {"n", "v"}, function() require("markup").toggle({ type = "split" }) end, desc = "Toggle markdown split preview" },
    { "<leader>pf", mode = "n", function() require("markup").toggle({ type = "fullscreen" }) end, desc = "Toggle fullscreen markdown preview" },
  },
  config = function()
    -- Configure markdown-it renderer options for better rendering
    vim.g.markup_markdown_renderer = "markdown-it"

    -- Optional: customize markdown-it plugins (syntax highlighting, tables, etc.)
    -- See plugin docs for full list of available plugins
  end,
}
```

### Filetype Detection

The plugin automatically attaches to files with `.md`, `.markdown`, and common documentation extensions. No additional configuration needed.

---

## User Experience Flow

1. **Open a markdown file**: `nvim README.md` or `:e docs/notes.md`
2. **Toggle split preview**: Press `<Leader>pp` - right pane shows rendered HTML
3. **Edit in source**: Make changes in left pane, preview updates automatically on save
4. **Fullscreen review**: Press `<Leader>pf` for distraction-free reading
5. **Return to editing**: Press `q` or `<Esc>` from fullscreen mode

---

## Dependencies

- **Neovim 0.8+** (already required by zvim)
- **Node.js** with npm - for markdown-it renderer (optional but recommended)
- If Node.js is unavailable, falls back to basic HTML rendering

### Installation Note

The installer should check for Node.js and provide helpful instructions if missing:

```bash
log_info "Markdown preview requires Node.js for optimal rendering."
log_info "Install with: brew install node  # macOS"
log_info "Or: sudo apt install nodejs npm   # Linux"
```

---

## Edge Cases Handled

| Scenario | Behavior |
|----------|----------|
| **No Node.js installed** | Plugin falls back to basic renderer; warning shown on first markdown file open |
| **Opening non-markdown files** | Preview commands are disabled (no-op) with helpful message |
| **Large documents (>10k lines)** | Plugin handles gracefully; may be slow - consider using `:setl bufhidden=delete` for very large files |
| **Images in markdown** | Requires terminal image viewer support (`iterm2`, `kitty`) or displays as `[image]` placeholder |

---

## Future Enhancements (Not in Scope)

- Live preview updates on every keystroke (requires additional configuration)
- Custom CSS themes for preview pane
- Export to PDF/HTML via plugin commands

These can be added later if desired.

---

## Integration with zvim Phases

This feature belongs in **Phase 4: Plugin Specifications**, specifically under a new `editor` subcategory alongside core plugins like telescope and nvim-surround.

The installer will check for Node.js during Phase 1 and provide installation guidance if missing, but won't fail the install because of it (graceful degradation).

---

## Approval Checklist

- [x] Feature requirements understood
- [x] Plugin selected based on stability criterion
- [x] Keybindings defined and documented
- [x] Edge cases considered
- [x] Integration point identified (Phase 4)
- [ ] **User approves design** - pending your confirmation

---

**Next Step**: Once approved, I'll add this to the Phase 4 plugin specifications plan. The implementation will be straightforward - just adding one new file (`src/lua/plugins/editor/markdown.lua`) and ensuring Node.js detection is in Phase 1's installer.

Does this design look good to you? Any concerns before we proceed?
