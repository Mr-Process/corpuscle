# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-29

### Added

- `Name:` text input (`tui.TextInputState.single_line()`) inside the counter.
- `on_event` handles typing and quits on Ctrl+Q.
- A headless typing test (two tests total).
## [0.1.0] - 2026-12-29

### Added

- Counter TUI with an **Add one** button, Enter handling and `q` to quit.
- Headless `tui.TestApp` test that presses Enter and asserts `Count: 1`.
- Captured pty screenshot, banner and mark.
- MIT license (NovaTerra Ventures LLC) and version metadata.

## 0.3.0 — 2026-12-30

- Library split: `package.blood` at the repo root is the library (no `main`), so it can be fetched as a dependency by package name.
- The CLI moved to `cli/`; `workspace.blood` members `[".", "cli"]`.
- Tests stay with the library.
