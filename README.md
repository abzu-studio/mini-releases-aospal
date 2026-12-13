<div align="center">

# seek

**Apps, windows, settings, keybinds, files and ask your AI agent in one box.**<br>
The command palette of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-seek?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-seek/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/seek)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-seek/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

The Agent OS command palette: one box for apps, open windows, settings,
keybinds, files, and questions for your AI agent. **Super+K** opens it; **Super+R**
opens it on the Apps filter. Press the key again, or Esc, to close it.

![seek preview](preview.png)

- **Type** to search everything at once. Matching is fuzzy: letters in order,
  with runs, word starts (`tm` finds Task Manager) and the start of a name
  counting most; the matched letters light up. It learns: what you run often
  and lately rises, and what you picked for a query leads the next time you
  type it (or the start of it). The top right shows how many matched and how
  long finding them took.
- **The selection shows large** beside the list: a file's first lines (or a
  folder's contents, or the picture itself), a window's workspace as a map with
  the window lit, its memory and size, a theme's colours, a keybind's keys, a
  clip's text or image, a module's state, a snapshot's date.
- **Enter** runs the selected row; **Alt+Enter** its other action (close a
  window, open a file's folder, forget a clip). **Ctrl+Enter** makes the row the
  subject of a question for your agent: it sits as a chip before the cursor,
  you type the question, Enter hands both over (a file's question runs in its
  folder). Esc or Backspace drops the subject.
- **Sums and conversions** answer as you type and Enter copies the result:
  `2^10`, `15% of 80`, `sqrt(2)`, `3.5 km in mi`, `72 f to c`, `1 gib in mb`,
  `90 min in h`, `255 to hex`, `0xff + 1`; a conversion lists the same quantity
  in the other units too.
- **Up/Down** (or Ctrl+P/N, the mouse wheel) move, **Tab** switches the filter
  (All, Apps, Windows, Settings, Keys, Files, Clips). Ctrl+W deletes a word,
  Ctrl+U the whole query.
- **Apps** are the desktop entries in the XDG data directories.
- **Windows** focus the window, wherever it is.
- **Settings**: light or dark, every theme, the modules workspace, the focused
  window's fullscreen, floating and close, power, every optional module
  (ON/OFF; Enter opens Dial > Modules), and system snapshots (take one now;
  Enter on one lists what changed since).
- **Keys** lists every Hyprland bind that has a description. Running one
  presses it: after the palette closes, a short-lived virtual keyboard sends
  the combo, so it does exactly what the shortcut does.
- **Files**: recently used files (apps that keep `recently-used.xbel`, and what
  you opened from the palette), or type a path (`~/`, `/`) to browse a
  folder. Enter opens it with its default app.
- **Clips**: the clipboard history ([snip](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/snip)); Enter copies one again.
- **Ask** your agent is always the last row ("Ask Claude", "Ask Codex"...):
  Enter opens it in a terminal with your query (`roster ask`; see
  [roster](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/roster)), its scope trace running as the palette folds away.
  No agent installed, no row.
- The companion app's Seek tab lists the same items, previews the one you
  tap beside the list (tap again to run it), works out sums, and asks your
  agent about any of them (`seek --list`, `--detail ID`, `--run ID`).
- `seek --pick TITLE` is a chooser for other tools: it lists the
  `id<TAB>title<TAB>sub<TAB>hint` lines on stdin as they arrive and prints the
  picked id (AirDrop's device picker, `toss send`).

## How it works

Nothing runs until you open it. The prompt draws at once and the rest unfolds
under it while it reads the desktop entries, Hyprland's windows and binds, the
recent-files list and the clipboard history, once. Then it blocks in poll(2)
on the Wayland socket and redraws only when something changes. A preview
reads a little (a file's first 8 KB, a folder, the window's workspace over
Hyprland's socket) when the selection moves; a picture is decoded only once
the selection has come to rest on it, so holding an arrow key never stalls. A
layer surface on the overlay layer takes the keyboard while it is open;
keys go through xkbcommon, so every layout types correctly.

Drawn on the CPU into a shared-memory buffer, as the other panels are; the
selection (an accent wash with a marker), the filter marker and the unfolding
glide on the Instrument kit's MOVE spring and the preview fades in on its FADE
spring (`ink`). The agent row's trace beats only while it is selected. Everything it starts goes through Hyprland
(`exec_cmd`), so apps get the session's environment and outlive the palette.

What ran, how often, when, and from which queries is kept in
`~/.local/state/agent-os/palette`.

```sh
seek --preview out.ppm   # render with sample results, no Wayland needed
SEEK_QUERY="3.5 km in mi" seek --preview out.ppm   # another scene
```

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-seek/releases/latest/download
curl -fLO $u/seek-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf seek-x86_64.tar.gz && install -Dm755 -t ~/.local/bin seek/seek
```

## Source

This repository is a read-only mirror of
[`tools/crates/seek`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/seek), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
