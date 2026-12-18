# Changelog

## v1.1.0 — Christmas event (2026-12-18)

- 🎄 Seasonal overlay: falling snow, twinkling string lights, Santa hats on enemies and the player, multilingual Christmas banner on the start screen
- Auto-on during December (or `?xmas=1`); toggle anytime with the 🎄 button or key `C`, choice remembered in `localStorage`
- Cosmetic only — no changes to gameplay, balance, spawns or scoring
- README: multilingual introduction (English / 中文 / 日本語 / 한국어)


All notable changes to VOIDLIGHT, newest first. Dates are commit dates from this repository's history.

## 2026-12-18
- Added README with screenshots, MIT license, cover and gameplay images, repository topics and homepage.

## 2026-12-16
- **Balance fix from playtester feedback:** base movement speed +8% (300 → 324), base fire rate +11% (6.5 → 7.2). Enemy counts and the Daily Challenge seed were unchanged, so daily scores stayed comparable.

## 2026-12-13
- **Daily Challenge mode:** UTC-date-seeded run — every player gets identical waves each day, with a per-day best score saved locally. Gold "DAILY CHALLENGE" entry on the menu (key `D`, or `?daily=1`). Endless mode unchanged.

## 2026-11-24
- Initial public release: neon twin-stick arena survival shooter in a single `index.html` — endless waves, boss every 10 waves, upgrade draft between waves, combo scoring, synthesized WebAudio sound, responsive portrait/landscape, zero dependencies.
