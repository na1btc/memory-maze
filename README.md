<p align="center">
  <img src="assets/thumb.png" alt="Memory Maze — a gothic porcelain-doll roguelike lit by candlelight" width="100%">
</p>

<h1 align="center">Memory Maze · 记忆迷宫</h1>

<p align="center"><em>A gothic porcelain-doll roguelike: spend 100 energy to outmaneuver a shifting maze, pick 1 of 3 upgrades on every descent, and slay the Bounty Daemon that stalks you from floor 7.</em></p>

<p align="center">
  <a href="https://nabtc.itch.io/memory-maze"><b>▶ Play on itch.io</b></a>
  &nbsp;·&nbsp;
  <a href="https://na1btc.github.io/memory-maze/">Play on GitHub Pages</a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/6pRtDaTn4gU">Watch the 30s trailer</a>
  &nbsp;·&nbsp;
  <a href="https://submit.chromaawards.com/watch/f28cdbb1-5864-4990-a94b-ef00efdf7c77">Chroma Awards S2 entry</a>
</p>

<p align="center">
  <a href="https://nabtc.itch.io/memory-maze"><img alt="Play on itch.io" src="https://img.shields.io/badge/play-itch.io-fa5c5c?logo=itch.io&logoColor=white"></a>
  <img alt="Made for browser" src="https://img.shields.io/badge/HTML5-single file-1f6feb">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-2ea44f">
  <img alt="AI assisted" src="https://img.shields.io/badge/AI-assisted-8b5cf6">
</p>

---

## About

You are a lantern-bearing porcelain doll descending a labyrinth that forgets you every time you go down. Every run is a fresh, procedurally generated maze with **100 energy**, one step at a time, and a choice that matters.

*Memory Maze* is a complete browser roguelike in **one self-contained `index.html`** — no build step, no external assets, no install. It was built for the **Chroma Awards Season 2** (Game · Puzzle & Strategy) and **AI Browser Game Jam 6**.

## Highlights

- **100-energy tactical exploration** — every step costs 1 energy, and your sight radius shrinks from 7 tiles down to 2 as energy drains. At 0 energy the run ends.
- **1-of-3 skill builds** — stepping onto the uplink descends to the next floor (+35 energy, +25 score) and lets you pick one of three protocols. Stack them into a build that breaks the maze.
- **A maze that never repeats** — 3 to 5 great rooms carved with loops and shortcuts, random spawn and stairs, gold coins, emerald flasks, crown coins, half-open jewel chests… and the occasional mimic.
- **7-floor+ Bounty hunt** — from floor 7 a Bounty Daemon may breach. It never retreats, hits hard up close, and slaying it refills your energy to full for +500 score and the *Bounty Hunter* seal.
- **7 unlockable gothic skins & weapons** — earn high scores to unlock darker porcelain dolls, each with its own weapon.
- **Floors 8+** — Wisp Lanterns and Clockwork Jesters join the hunt; hostiles deepen and scale floor by floor.
- **Made for touch and desktop** — play in portrait on your phone (8×8 follow camera, swipe and D-pad controls) or fullscreen on desktop.

## How to play

| Input | Action |
| --- | --- |
| Tap / swipe the board, D-pad, arrow keys or `WASD` | Move (1 step = −1 energy) |
| Bump into an enemy | Attack (costs 0 energy, always one turn) |
| Bump into a chest | Open it — 80% supply box, 20% mimic |
| Step on the uplink | Descend: +35 energy, +25 score, pick 1 of 3 protocols |
| `Space` · `M` · `H` | Wait · Mute · Field manual |

- **Energy = vision.** Sight radius scales from 2 to 7 with energy; *Night Vision* adds more.
- **Ground loot never expires.** Collect gold coins, small emerald flasks, and rare crown coins.
- **Hostiles:** Crawlers chase you, Firewall Sentinels telegraph a red laser line, Regex Guards are slow heavy tanks. Striking an unaware enemy is an **AMBUSH** critical.
- **Bounty Daemon (floor 7+):** a high-HP bruiser that chases you and hits back. Kite it, stack protocols, or grab an emerald flask before committing.

### Unlockable skins

| Skin | Unlock (single-run score) | Weapon |
| --- | ---: | --- |
| Lantern Doll 提灯瓷偶 | — (default) | Lantern |
| Plague Assassin 鸦喙刺客 | 800 | Twin curved blades |
| Soul Reaper 幽冥小死神 | 3,000 | Bone scythe |
| Kitsune Flame 赤焰狐面 | 4,500 | Twin iron fans |
| Frost Cat 霜蓝猫武士 | 6,500 | Katana |
| Fallen Seraph 堕天骑士 | 9,000 | Halberd |
| Void Dragonkin 虚空龙裔 | 12,000 | Void greatsword |

## Play it

- **itch.io (recommended):** <https://nabtc.itch.io/memory-maze> — also entered in [AI Browser Game Jam 6](https://itch.io/jam/ai-jam-6).
- **GitHub Pages mirror:** <https://na1btc.github.io/memory-maze/>
- **Trailer (30s):** <https://youtu.be/6pRtDaTn4gU>
- **Chroma Awards Season 2 entry:** <https://submit.chromaawards.com/watch/f28cdbb1-5864-4990-a94b-ef00efdf7c77>

### Run locally

Download or clone the repo and open `index.html` in any modern browser — that is the whole game. A tiny local server also works:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Tech

- Plain HTML5 + Canvas 2D + JavaScript, all in a single file (`index.html`, ~550 KB).
- No frameworks, no build step, no network requests: font, art, music and sound effects (synthesized synthwave BGM + SFX) are embedded.
- Procedural runs seeded with `crypto.getRandomValues`; best score and unlocked skins are stored in `localStorage`.
- English / 简体中文 UI.

## AI assistance disclosure

*Memory Maze* was made by a human designer together with an AI assistant. Generative AI assisted with the HTML5/Canvas game code, the gothic porcelain art concepts and in-game illustrations, the synthwave music and sound effects, and the English/Chinese UI text. Every output was reviewed, hand-tuned and iterated by the developer. No third-party game assets are used.

## License

[MIT](LICENSE) © 2026 na1btc
