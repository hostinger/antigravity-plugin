# Changelog

## [1.1.0] - 2026-12-16

### Added

- `edit-website-files` skill (13 skills, synced from `@hostinger/mcp` 11.4.1)

### Changed

- Every skill says when not to use it; skills ask before installing the CLI or creating an SSH key
- `prefer-mcp-tools` loads only for Hostinger tasks; `confirm-destructive-actions` trimmed to 1.1 KB
- LICENSE is the standard MIT text; Terms of Service link moved to README
- Logo purple brightened for dark backgrounds

## [1.0.0] - 2026-12-07

### Added

- Remote Hostinger MCP server at `https://mcp.hostinger.com` with browser (OAuth) sign-in
- 12 skills synced from `@hostinger/mcp` 7.5.0 (`hostinger-connect` and `hostinger-headless` left out)
- Rules: confirm destructive Hostinger actions, prefer Hostinger MCP tools
