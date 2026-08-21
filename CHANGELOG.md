# Change Log

## [0.1.0] - 2026-08-21

Initial release.

### Added

- Raise the Claude Code prompt box's height cap from `200px` to a configurable
  `max-height` (default `60vh`) and its width cap from `680px` to
  `max-width: none`, so the input fills the panel
- Drag handle on the **top edge** of the prompt box: drag up to grow, double-click
  or Esc to reset, arrow keys to step. The height is remembered per window via
  `localStorage`
- Re-applies automatically when a Claude Code update replaces the patched files
- `Prompt Box Size Up: Apply prompt box resize patch`, `Restore original files`, and
  `Show patch status` commands
- Best-effort cleanup on uninstall: on shutdown the extension checks whether its
  own folder has been removed or marked for deletion and, if so, restores Claude
  Code. VS Code has no uninstall hook, so this is not guaranteed — run **Restore
  original files** before uninstalling. The `.orig` backups always remain, so a
  manual restore is possible either way
