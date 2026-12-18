# VOIDLIGHT

**A neon twin-stick arena survival shooter that runs entirely in your browser — one HTML file, no build step, no dependencies.**

[![Play now](https://img.shields.io/badge/▶_Play_now-ryanstarleo.github.io%2Fvoidlight-00e5ff?style=for-the-badge)](https://ryanstarleo.github.io/voidlight)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Last commit](https://img.shields.io/github/last-commit/Ryanstarleo/voidlight)
![Repo size](https://img.shields.io/github/repo-size/Ryanstarleo/voidlight)
![Issues](https://img.shields.io/github/issues/Ryanstarleo/voidlight)

![VOIDLIGHT cover](assets/cover.png)

![VOIDLIGHT Christmas event](assets/christmas.png)


## 🌍 Introduction · 介绍 · 紹介 · 소개

**English** — VOIDLIGHT is a neon twin-stick arena survival shooter in a single HTML file: no install, no dependencies, plays in any modern browser on desktop or mobile. Move with WASD, aim with the mouse (or dual virtual sticks on touch), chain combos, draft an upgrade after every wave, and face a boss every 10 waves. The Daily Challenge seeds identical waves for every player each UTC day, so scores are directly comparable. **🎄 v1.1.0 Christmas event:** falling snow, string lights, Santa hats on every enemy — auto-on in December, toggle anytime with the 🎄 button or key `C` (or `?xmas=1` / `?xmas=0`). Purely cosmetic; gameplay is untouched.

**中文** — VOIDLIGHT 是一款霓虹双摇杆竞技场生存射击游戏，全部装在一个 HTML 文件里：免安装、零依赖，桌面和手机浏览器打开就能玩。WASD 移动、鼠标瞄准射击（触屏是双虚拟摇杆），连击攒倍率，每波结束三选一升级，每 10 波打一次 Boss。每日挑战按 UTC 日期生成种子，同一天所有人面对完全相同的波次，分数可以直接比。**🎄 v1.1.0 圣诞活动：** 下雪、彩灯串、每个敌人戴圣诞帽——12 月自动开启，也可随时点 🎄 按钮或按 `C` 键开关（或用 `?xmas=1` / `?xmas=0`）。纯装饰，不影响玩法。

**日本語** — VOIDLIGHT は、単一の HTML ファイルで動くネオン・ツインスティック式アリーナ・サバイバル・シューターです。インストール不要・依存関係なしで、PC でもスマホでもブラウザですぐ遊べます。WASD で移動、マウスで照準・射撃（タッチではデュアル仮想スティック）、コンボをつなぎ、ウェーブごとにアップグレードを選び、10 ウェーブごとにボスと戦います。デイリーチャレンジは UTC 日付シードで全プレイヤー共通のウェーブになるため、スコアを直接比較できます。**🎄 v1.1.0 クリスマスイベント：** 雪、イルミネーション、全ての敵にサンタ帽——12 月は自動で有効、🎄 ボタンか `C` キーでいつでも切替可能（`?xmas=1` / `?xmas=0` も可）。見た目だけの演出で、ゲームプレイには影響しません。

**한국어** — VOIDLIGHT는 단일 HTML 파일로 실행되는 네온 트윈스틱 아레나 서바이벌 슈터입니다. 설치도 의존성도 없이 데스크톱과 모바일 브라우저에서 바로 플레이할 수 있습니다. WASD로 이동하고 마우스로 조준·사격하며(터치에서는 듀얼 가상 스틱), 콤보를 이어가고, 웨이브마다 업그레이드를 고르고, 10웨이브마다 보스와 맞붙습니다. 데일리 챌린지는 UTC 날짜 시드로 모든 플레이어에게 동일한 웨이브를 제공해 점수를 직접 비교할 수 있습니다. **🎄 v1.1.0 크리스마스 이벤트:** 눈, 전구 장식, 모든 적에게 산타 모자 — 12월에는 자동 활성화되며 🎄 버튼이나 `C` 키로 언제든 켜고 끌 수 있습니다(`?xmas=1` / `?xmas=0` 가능). 순수 연출이며 게임플레이에는 영향을 주지 않습니다.

## ▶ Play

**https://ryanstarleo.github.io/voidlight** — desktop and mobile, no install.

Also live in qualification on [Playgama / YouTube Playables](https://playgama.ai/play/54d64pxpdux53f), and submitted to the Merry Shipmas hackathon (Open Build track).

## What is it?

You are a lone light in a dark arena. Waves of void creatures close in from every side; you move with one stick, aim and fire with the other, chain combos, grab upgrades between waves, and face a boss every 10 waves. Runs are short, deaths are fair, and the Daily Challenge gives everyone the same seeded waves each day so scores are directly comparable.

<img src="assets/gameplay.png" width="320" alt="VOIDLIGHT gameplay on mobile">


## Screenshots

<p align="center"><img src="assets/preview.gif" width="360" alt="VOIDLIGHT preview: menu, gameplay, cover"></p>

| Menu | Portrait gameplay | Landscape gameplay |
|---|---|---|
| <img src="assets/screenshot-menu.png" width="240" alt="Menu"> | <img src="assets/screenshot-portrait.png" width="240" alt="Portrait gameplay"> | <img src="assets/screenshot-landscape.png" width="320" alt="Landscape gameplay"> |

## Features

- **Twin-stick combat** — WASD + mouse on desktop, dual virtual sticks on touch; optional single-stick mode
- **Endless waves + bosses** — escalating enemy types and a boss fight every 10 waves
- **Daily Challenge** — UTC-date-seeded run, identical waves for every player, per-day best score saved locally
- **Upgrade draft** — choose between damage, fire rate, speed, multishot and more after each wave
- **Combo scoring** — aggressive play is rewarded with score multipliers
- **Zero-dependency single file** — the whole game is `index.html` (~86 KB): Canvas rendering, WebAudio sound, no frameworks, no build tooling, no network calls
- **🎄 Christmas event (v1.1.0)** — snow, string lights and Santa hats; auto-on in December, toggle with 🎄 / `C`, cosmetic only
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


## Architecture

Everything ships in one self-contained `index.html` (~86 KB) so the game can be hosted anywhere static files work, audited in one sitting, and played offline after first load.

- **Game loop** — `requestAnimationFrame` with delta-time updates; entity pools for enemies, bullets and particles keep allocations flat during dense waves.
- **Rendering** — Canvas 2D with additive glow effects; responsive scaling for portrait, landscape and square viewports.
- **Input** — unified pointer handling: WASD + mouse on desktop, dual virtual sticks on touch, optional single-stick mode.
- **Waves & bosses** — data-driven wave composition with escalating enemy types and a boss every 10 waves; the Daily Challenge seeds the same generator from the UTC date so all players face identical waves.
- **Audio** — fully synthesized WebAudio effects, no audio files to load.
- **Persistence** — best scores and daily best in `localStorage`; no accounts, no tracking, no network calls.

## Project status

- First public release 2026-11-24; actively maintained (Daily Challenge 2026-12-13, feedback-driven balance fix 2026-12-16 — see [CHANGELOG.md](CHANGELOG.md)).
- Live on GitHub Pages, in qualification on Playgama / YouTube Playables, and submitted to the Merry Shipmas hackathon (Open Build).
- Solo-maintained; issues and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

- [ ] Localization (Chinese / English toggle)
- [ ] More enemy types and a second boss
- [ ] Leaderboard for the Daily Challenge
- [ ] Gamepad support
- [ ] Accessibility options (reduced flashing, colorblind-safe palette)

## Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). — bug reports with a wave number and browser version help most. Because the game is a single file, please keep changes self-contained and dependency-free, and test in both portrait and landscape before submitting.

Feedback from playtesters already shipped: movement speed +8% and fire rate +11% after reviewers found early waves too slow (see commit history).

## License

[MIT](LICENSE) © Ryanstarleo
