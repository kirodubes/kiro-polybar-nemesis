# Changelog

## 2026.12.05

### What Changed
- **Testing twin `kiro-polybar-nemesis` created** from production `3b729a4` (Erik). Bar changes for the X11
  editions that use kiro-polybar (bspwm, hlwm, i3) are tested here first.
- **App menu icon on the i3 and bspwm bars** (Erik): a grid icon at the left opens leftwm's app menu (rofi with leftwm's `launcher2.rasi`, shipped in `scripts/rofi/`). i3 itself keeps i3bar; the icon is there for whoever switches i3 to polybar (ATT).
- The menu icon sits on the bar's own background (it showed on a bright green square: the config's fallback `format-background = #00FF00` for modules that set none; found on picard).
- The menu icon has room on the left and sits in the middle of the bar (Erik: it was pressed into the top-left corner, 3 px from the edge and 4 px from the top of a 30 px bar).
- The menu icon is leftwm's grid (U+F00A), and bspwm's tiled-layout icon at the end of the workspaces is now the 4-square grid (U+F009), so the two no longer look the same (Erik).
- **The app menu highlights the selected entry** (Erik: amber). leftwm's launcher2 theme colours it with `@sa`,
  which colors.rasi did not define: rofi warned on every start and drew no highlight.

### Technical Details
- Remote `production` = `~/KIRO/kiro-polybar`, `origin` = `kirodubes/kiro-polybar-nemesis`. The package
  `provides`/`conflicts` `kiro-polybar`.
- Menu icon: its own `font-5` (Font Awesome 7 Solid with a `;3` offset on bspwm, `;2` on i3) via `%{T6}`, and `format-padding = 2`. On picard: 6 px from the left, 7 px from the top, the 15 px icon centred in 30 px.
- colors.rasi: `sa: #ffb30033` (the existing `bga` amber). Checked on picard (labwc): amber block on the selected entry.

### Files Modified
- `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `etc/skel/.config/polybar/config.ini`, `etc/skel/.config/polybar/scripts/rofi/` (new: `launcher2.rasi`, `colors.rasi` from kiro-leftwm)
- `etc/skel/.config/polybar/scripts/rofi/colors.rasi`

## 2026.12.04

### What Changed
- All bars: icons show again. Arch replaced `ttf-font-awesome` with `woff2-font-awesome` (Font Awesome 7), whose
  fonts are named `Font Awesome 7 Free` / `Font Awesome 7 Brands`. The config asked for `FontAwesome` and
  `FontAwesome5Brands`, which no longer exist, so fontconfig fell back to Noto Sans: workspace icons, the
  volume/memory/CPU/date icons and the title icon were blank (bspwm showed an empty left side).
- Volume module shows the number again on PipeWire. `pavolume.sh` read the volume with `pacmd`, which only exists
  under PulseAudio, so the bar showed a bare `%`.

### Technical Details
- `font-1` in all 23 bars is now `"Font Awesome 7 Free:style=Solid:size=N;0"` (same size as before);
  `FontAwesome5Brands` became `Font Awesome 7 Brands`, and every bar without a `font-4` got
  `font-4 = "Font Awesome 7 Brands:size=N;0"`. The brand glyphs (Firefox and others) are used as workspace icons,
  so every bar needs it. Slots were renamed or appended, never inserted, so `%{Tn}` indices don't shift.
- Coverage checked with `fc-list ":charset=<cp>"` for all 68 private-use codepoints in the config: 60 in FA7 Solid,
  7 in FA7 Brands, 1 (U+F300) in neither. That one sits only in the unused `[module/sep]` alternative separator.
- `pavolume.sh`: `pactl get-default-sink`, `pactl get-sink-volume`, `LC_ALL=C pactl get-sink-mute` (keeps
  yes/no untranslated) and `pactl list short sinks/sink-inputs` replace the four `pacmd` calls. Works on PulseAudio
  and PipeWire. The rest of the script is unchanged (no `set -euo pipefail`: it's a long-running listener where
  an empty grep is normal).
- Tested live on picard (bspwm, kiro-bspwm-nemesis 26.12-02, PipeWire): all icons render, volume shows 40%.

### Files Modified
- `etc/skel/.config/polybar/config.ini`
- `etc/skel/.config/polybar/scripts/pavolume.sh`
- `CHANGELOG.md`

## 2026.10.25

### What Changed
- bspwm bar: the layout icon after the desktop icons (a 9-square grid in tiled layout, an eye in monocle) now
  does something when clicked: it switches the focused desktop between tiled and monocle. Before, it only showed
  the layout, so clicking it did nothing.

### Technical Details
- `[module/bspwm]` `format` wraps `<label-mode>` in a polybar action tag:
  `%{A1:bspc desktop -l next:}<label-mode>%{A}`. `-l next` toggles tiled ↔ monocle. Tested on a dual-monitor
  test box: the first click gives monocle and the eye icon, the second gives tiled and the grid again.
- Edited with a script, not an editor tool, so the Nerd Font glyphs in the file stay intact (the diff is 2 lines).

### Files Modified
- `etc/skel/.config/polybar/config.ini`

## 2026.09.28

### What Changed
- Added `ruff.toml` pinning ruff to the classic rule set. ruff 0.16 widened its implicit rules, so the
  global pre-commit hook started rejecting commits over untouched code (BLE001, PLW1510, I001, ...).

### Technical Details
- Same file as archlinux-tweak-tool: `line-length = 120`, `select = ["E4", "E7", "E9", "F"]`, `E402`
  ignored for `gi.require_version()`. `ruff check .` passes with no code changes.

### Files Modified
- `ruff.toml` (new)

## 2026.05.25

### What Changed
- De-brand (user-visible): the `[module/jgmenu]` polybar module ran
  `echo "ArcoLinux"`, displaying that text in the bar. Changed to `echo "Kiro"`.
  Part of the ecosystem-wide arcolinux de-brand sweep.

### Files Modified
- `etc/skel/.config/polybar/config.ini`

## 2026.05.21

### What Changed
- Initial markdown scaffold added per the ecosystem MD-scaffold rule ([HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md#required-markdown-scaffold-every-repo)).
- Stubs created for `CHANGELOG.md`, `CLAUDE.md`, `IDEAS.md`, `TODO.md` (whichever were missing).
- README rewritten with real install/usage content (replaced earlier one-line stub) where applicable.

### Files Modified
- CHANGELOG.md (created)
- CLAUDE.md (created where missing)
- IDEAS.md (created where missing)
- TODO.md (created where missing)
- README.md (rewritten where it was a stub)
