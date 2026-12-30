<div align="center">

<img src="docs/banner.svg" alt="corpuscle — A tiny cell of a TUI." width="100%">

[![version](https://img.shields.io/badge/version-0.2.0-e11d48?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e11d48?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e11d48?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-e11d48?style=flat-square)](https://novaterraventures.digital/corpuscle/)

**A tiny cell of a TUI.**


Site: https://novaterraventures.digital/corpuscle/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

The smallest terminal app in [Blood](https://github.com/anomalyco/blood): a counter with one button, keyboard handling, and a headless test. `corpuscle` is the `pkg/tui` README counter rebuilt as a standalone, testable package.

![corpuscle rendered in a terminal](docs/screenshot.png)

## What it does

- Draws `Count: N`, an **Add one** button, and a hint line using `tui.View<Msg>`.
- `update` handles the `.Add` message and returns `.Redraw`.
- Enter adds one; `Name:` accepts typed input; Ctrl+Q quits.
- `tui.TestApp` drives the same `draw` and `update` functions in a test with no terminal attached.

## Build and run

Requires Blood 0.0.26 or newer. `tui`, `terminal` and `ui.tokens` come from the Blood package catalog.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_tui
./blood_tui
```

Keys: Enter adds one. Ctrl+Q quits.

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0

$ blood build
ok: built blood_tui.main -> blood_tui
```

## Screenshot note

The screenshot was captured through a pty on Mr.32: `blood_tui` was started, Enter was pressed once (the frame then reads `Count: 1`), then `q` was sent. The raw terminal bytes from that session are the source of the image.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | State, draw, update, key handling and one test |
| `package.blood`, `package.lock` | Manifest and locked `tui`/`terminal` dependencies |
| `docs/screenshot.png` | Captured pty frame |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/corpuscle/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.2.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

