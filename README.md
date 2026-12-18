# VOIDLIGHT

**A neon twin-stick arena survival shooter that runs entirely in your browser — one HTML file, no build step, no dependencies.**

[![Play now](https://img.shields.io/badge/▶_Play_now-ryanstarleo.github.io%2Fvoidlight-00e5ff?style=for-the-badge)](https://ryanstarleo.github.io/voidlight)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

![VOIDLIGHT cover](assets/cover.png)

## ▶ Play

**https://ryanstarleo.github.io/voidlight** — desktop and mobile, no install.

Also live in qualification on [Playgama / YouTube Playables](https://playgama.ai/play/54d64pxpdux53f), and submitted to the Merry Shipmas hackathon (Open Build track).

## What is it?

You are a lone light in a dark arena. Waves of void creatures close in from every side; you move with one stick, aim and fire with the other, chain combos, grab upgrades between waves, and face a boss every 10 waves. Runs are short, deaths are fair, and the Daily Challenge gives everyone the same seeded waves each day so scores are directly comparable.

<img src="assets/gameplay.png" width="320" alt="VOIDLIGHT gameplay on mobile">

## Features

- **Twin-stick combat** — WASD + mouse on desktop, dual virtual sticks on touch; optional single-stick mode
- **Endless waves + bosses** — escalating enemy types and a boss fight every 10 waves
- **Daily Challenge** — UTC-date-seeded run, identical waves for every player, per-day best score saved locally
- **Upgrade draft** — choose between damage, fire rate, speed, multishot and more after each wave
- **Combo scoring** — aggressive play is rewarded with score multipliers
- **Zero-dependency single file** — the whole game is `index.html` (~86 KB): Canvas rendering, WebAudio sound, no frameworks, no build tooling, no network calls
- **Runs anywhere** — any modern browser; responsive portrait/landscape layouts

## How to run locally

```bash
git clone https://github.com/Ryanstarleo/voidlight.git
cd voidlight
# then just open index.html in a browser, or serve it:
python3 -m http.server 8000
```

## Tech

| | |
|---|---|
| Language | Vanilla JavaScript (ES2020) |
| Rendering | HTML5 Canvas 2D |
| Audio | WebAudio API (synthesized, no audio files) |
| Storage | `localStorage` for best scores / daily best |
| Build | None — single static file, deployable to GitHub Pages as-is |

## Roadmap

- [ ] Localization (Chinese / English toggle)
- [ ] More enemy types and a second boss
- [ ] Leaderboard for the Daily Challenge
- [ ] Gamepad support
- [ ] Accessibility options (reduced flashing, colorblind-safe palette)

## Contributing

Issues and pull requests are welcome — bug reports with a wave number and browser version help most. Because the game is a single file, please keep changes self-contained and dependency-free, and test in both portrait and landscape before submitting.

Feedback from playtesters already shipped: movement speed +8% and fire rate +11% after reviewers found early waves too slow (see commit history).

## License

[MIT](LICENSE) © Ryanstarleo
