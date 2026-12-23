<p align="center">
  <img src="profile-banner.png" alt="CheeseDigg: tricks and tools for your single-player PC games" width="100%">
</p>

<h3 align="center">Hi, we're CheeseDigg 🧀</h3>

<p align="center">
  CheeseDigg was a Windows app with tricks for single-player PC games. The app is discontinued,<br>
  and the technology behind it is now open source, free to use and change.
</p>

<p align="center">
  <a href="https://github.com/Cheesedigg/one-click-trainer"><b>one-click-trainer on GitHub</b></a>
</p>

---

### 📦 Open source

The parts of CheeseDigg that are useful to everyone, all MIT-licensed.

#### 🔧 [one-click-trainer](https://github.com/Cheesedigg/one-click-trainer)

[![License: MIT](https://img.shields.io/badge/license-MIT-orange.svg)](https://github.com/Cheesedigg/one-click-trainer/blob/main/LICENSE)

Point it at a single-player PC game: it works out the game engine, finds values like health, money and speed, and turns them into cheats you can switch on and off. Works with Unity, Unreal, Godot, GameMaker, Lua, .NET, Java, RPG Maker, Ren'Py and more. Windows only, and you build it from the source.

📖 [Full guide and setup](https://github.com/Cheesedigg/one-click-trainer#readme)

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

### 🧀 What we care about

- **Single-player only.** Tricks are for your own offline games, never for online or competitive play.
- **Open.** Everything here is source code with tests, and you can change it as you like.
- **Your data stays yours.** Everything runs on your own PC. No account, no tracking.

<p align="center"><sub>Made with cheese by the CheeseDigg team</sub></p>
