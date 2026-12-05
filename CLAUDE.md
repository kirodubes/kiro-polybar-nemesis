# CLAUDE.md — kiro-polybar

**This is kiro-polybar-nemesis, the testing twin of `~/KIRO/kiro-polybar`** (cloned with full history from production `3b729a4`,
2026-12-05). Package `kiro-polybar-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-polybar-nemesis`, flow `flow-kiro-polybar-nemesis`,
nemesis_repo) provides/conflicts `kiro-polybar`: an opt-in swap, never on an ISO list. Made so bar changes for the X11
editions that use it (kiro-bspwm, kiro-hlwm, kiro-i3; ATT installs it with them) are tested before production
(Erik, 2026-12-05: "do create a kiro-polybar-nemesis so you can test"); the first change is the app-search icon.
**Hold:** nothing goes to production until Erik promotes, after testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/main` (remote
`production` = `~/KIRO/kiro-polybar`). **Differs from production:** `module/menu` (leftwm's app menu) first on `mainbar-i3` and `mainbar-bspwm`, with `scripts/rofi/launcher2.rasi` + `colors.rasi`.

## Project overview

See [README.md](./README.md) for the user-facing description of this repo.

## Current state

Standard EDU scaffold (`setup.sh`, `up.sh`, optional `cleanup.sh`) plus the five required markdown files. Content lives where the repo actually ships files (typically `etc/skel/` or `usr/share/`).

## Patterns & decisions

- Bash scripts follow the canonical template from Kiro-HQ — see [Kiro-HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md) and the canonical [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh) / [cleanup.sh](/home/erik/Insync/Kiro/Kiro-HQ/cleanup.sh).
- README + CHANGELOG + IDEAS + TODO are the four other required scaffold files per the ecosystem MD-scaffold rule.

## Next steps

See [TODO.md](./TODO.md) for active work.
