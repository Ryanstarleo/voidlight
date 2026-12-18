# Contributing to VOIDLIGHT

Thanks for your interest! VOIDLIGHT is a single-file, zero-dependency browser game, and contributions that keep it that way are very welcome.

## Ground rules

- **One file, no dependencies.** All game code lives in `index.html`. No frameworks, no build step, no external assets or network calls.
- **Test both orientations.** Check portrait and landscape, desktop (WASD + mouse) and touch (virtual sticks) before submitting.
- **Keep runs fair.** Balance changes should explain the reasoning and, ideally, the wave/score where you felt the problem.

## Reporting bugs

Use the bug report template. The most helpful reports include: browser + version, device, orientation, wave number, and steps to reproduce.

## Suggesting features

Use the feature request template. Small, self-contained ideas (new enemy type, upgrade, accessibility option) land fastest.

## Pull requests

1. Fork and branch from `main`.
2. Make your change in `index.html` (docs/assets in their own folders).
3. Play at least one full run to a boss wave (wave 10) to sanity-check performance and balance.
4. Open the PR describing what changed and how you tested it.

## Feedback loop

Playtester feedback has already shaped the game: movement speed +8% and fire rate +11% shipped on 2026-12-16 after reviewers found early waves too slow. Specific, honest feedback genuinely gets merged.
