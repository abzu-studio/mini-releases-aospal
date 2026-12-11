<div align="center">

# aospal

**Apps, windows, settings, keybinds, files and ask your AI agent in one box.**<br>
The command palette of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-aospal?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-aospal/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aospal)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-aospal/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

The Agent OS command palette: one box for apps, open windows, settings,
keybinds, files, and questions for your AI agent. **Super+K** opens it; **Super+R**
opens it on the Apps filter. Press the key again, or Esc, to close it.

![aospal preview](preview.png)

- **Type** to search everything at once. Matches rank by prefix, then word
  start, then anywhere, then letters in order; what you run often rises.
- **Enter** runs the selected row, **Up/Down** (or Ctrl+P/N, the mouse wheel)
  move, **Tab** switches the filter (All, Apps, Windows, Settings, Keys, Files).
  Ctrl+W deletes a word, Ctrl+U the whole query.
- **Apps** are the desktop entries in the XDG data directories.
- **Windows** focus the window, wherever it is.
- **Settings**: light or dark, every theme, the modules workspace, the focused
  window's fullscreen, floating and close, and power (suspend, restart, shut
  down, log out).
- **Keys** lists every Hyprland bind that has a description. Running one
  presses it: after the palette closes, a short-lived virtual keyboard sends
  the combo, so it does exactly what the shortcut does.
- **Files**: recently used files, or type a path (`~/`, `/`) to browse a
  folder. Enter opens it with its default app.
- **Ask** your agent is always the last row ("Ask Claude", "Ask Codex"...):
  Enter opens it in a terminal with your query (`aosagent ask`; see
  [aosagent](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aosagent)). No agent installed, no row.
- The companion app's Palette tab lists the same items and runs them on the
  desktop (`aospal --list`, `aospal --run ID`).
- `aospal --pick TITLE` is a chooser for other tools: it lists the
  `id<TAB>title<TAB>sub<TAB>hint` lines on stdin as they arrive and prints the
  picked id (AirDrop's device picker, `aosdrop send`).

## How it works

Nothing runs until you open it. It reads the desktop entries, Hyprland's
windows and binds, and the recent-files list once when it opens, then blocks
in poll(2) on the Wayland socket and redraws only when something changes. A
layer surface on the overlay layer takes the keyboard while it is open;
keys go through xkbcommon, so every layout types correctly.

Drawn on the CPU into a shared-memory buffer, as the other panels are; the
selection (an accent wash with a marker) and the filter marker glide on the
Instrument kit's MOVE spring (`aoskit`). Everything it starts goes through Hyprland
(`exec_cmd`), so apps get the session's environment and outlive the palette.

How often each item runs is kept in `~/.local/state/agent-os/palette`.

```sh
aospal --preview out.ppm   # render with sample results, no Wayland needed
```

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-aospal/releases/latest/download
curl -fLO $u/aospal-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c SHA256SUMS
tar xf aospal-x86_64.tar.gz && install -Dm755 -t ~/.local/bin aospal/aospal
```

## Source

This repository is a read-only mirror of
[`tools/crates/aospal`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/aospal), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
