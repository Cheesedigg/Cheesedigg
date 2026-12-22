<p align="center">
  <img src="profile-banner.png" alt="CheeseDigg: tricks and tools for your single-player PC games" width="100%">
</p>

<h3 align="center">Hi, we're CheeseDigg 🧀</h3>

<p align="center">
  CheeseDigg is a Windows app with tricks for single-player PC games: one Library for all your stores,<br>
  an in-game panel, hotkeys and a phone remote. Offline and single-player only, never online games.
</p>

<p align="center">
  <a href="https://github.com/Cheesedigg/cheesedigg-engine"><b>cheesedigg-engine on GitHub</b></a>
</p>

---

### 📦 Open source

We share the parts of CheeseDigg that are useful to everyone as small, MIT-licensed libraries.

#### 🔎 [game-library-finder](https://github.com/Cheesedigg/game-library-finder)

[![npm](https://img.shields.io/npm/v/game-library-finder.svg?color=orange)](https://www.npmjs.com/package/game-library-finder) [![License: MIT](https://img.shields.io/badge/license-MIT-orange.svg)](https://github.com/Cheesedigg/game-library-finder/blob/main/LICENSE)

Finds the PC games installed on a Windows computer, from Steam, Epic, GOG, Xbox / Game Pass, EA, Ubisoft, Battle.net, Rockstar, Amazon and itch.io. Plain JavaScript, zero dependencies, read-only.

**Install** (Node.js 18 or newer):

```sh
npm install game-library-finder
```

**Use it:**

```js
const { findInstalledGames } = require('game-library-finder');

const { games } = await findInstalledGames();
for (const game of games) console.log(game.storeName, game.name, game.installPath);
```

📖 [Full guide and examples](https://github.com/Cheesedigg/game-library-finder#readme) · 📦 [npm package](https://www.npmjs.com/package/game-library-finder) · ⬇️ [Download the code (zip)](https://github.com/Cheesedigg/game-library-finder/archive/refs/heads/main.zip)

More libraries will follow.

### 🧀 What we care about

- **Single-player only.** Tricks are for your own offline games, never for online or competitive play.
- **Small and readable.** Each library does one job, has tests and no surprise dependencies.
- **Your data stays yours.** Our libraries read files on your own PC and send nothing anywhere.

<p align="center"><sub>Made with cheese by the CheeseDigg team</sub></p>
