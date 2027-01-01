# 20 Minutes Till Down ⏳🔫

A **survival action/shooter** with pixel-art graphics and 360° shooting, built with **Java** and **libGDX**.

Inspired by *20 Minutes Till Dawn* — survive endless waves of enemies for 20 minutes, level up, collect powerful abilities, and hold out until dawn.

---

## 🎮 About the Game

Throughout the game you control your character and use different weapons to fight off endless waves of enemies. Gain experience (XP) to level up and pick up random abilities to build powerful combinations and boost your survival chances. Watch out for getting surrounded by enemies, and try to survive until the timer runs out (or defeat the final boss).

## ✨ Features

- 🔫 Fast-paced, challenging gameplay with 360° shooting
- ⏱️ Selectable match duration: 2, 5, 10, or 20 minutes
- 🧙 5 playable Heroes with different stats
- 🔫 3 distinct weapons
- ⚡ 5 upgradable abilities tied to the level-up system
- 👾 Varied enemies plus a final boss (Elder)
- 💾 Full save/load system
- 🏆 Online scoreboard with multiple sorting options
- 🌐 Bilingual support (English and French)
- 🎯 Toggleable Auto-Aim system
- 🛠️ Several cheat codes for easier testing

## 🖼️ Screenshots

<p align="center">
  <img src="screenshots/mainpage.png" width="45%" alt="main page">
  <img src="screenshots/selecthero.png" width="45%" alt="Hero & Weapon Select">
</p>
<p align="center">
  <img src="screenshots/setting.png" width="45%" alt="setting">
  <img src="screenshots/scoreboard.png" width="45%" alt="Scoreboard">
</p>

## 🎬 Gameplay

<p align="center">
  <img src="screenshots/gif.gif" width="600" alt="Gameplay GIF">
</p>

## 🕹️ Controls

The controls below are the defaults and can be remapped from the **Settings** menu.

| Key / Input | Action |
|---|---|
| `W` `A` `S` `D` | Move (diagonal movement with two keys at once) |
| Left mouse click | Shoot toward the cursor |
| `Space` | Toggle Auto-Aim |
| `R` | Reload weapon |
| `Esc` | Pause menu |

## 🧙 Heroes

| Hero | Speed | HP |
|---|---|---|
| Shana | 4 | 4 |
| Diamond | 1 | 7 |
| Scarlet | 5 | 3 |
| Lilith | 3 | 5 |
| Dasher | 10 | 2 |

## 🔫 Weapons

| Weapon | Ammo Max | Reload Time | Projectiles | Damage |
|---|---|---|---|---|
| Revolver | 6 | 1s | 1 | 20 |
| Shotgun | 2 | 1s | 4 | 10 |
| SMGs Dual | 24 | 2s | 1 | 8 |

## ⚡ Abilities

Every time your character levels up, a new ability is granted (either random, or a pick-one-of-three):

| Ability | Description |
|---|---|
| Vitality | Increases max HP by 1 |
| Damager | +25% weapon damage for 10 seconds |
| Procrease | +1 projectile per shot |
| Amocrease | +5 max ammo capacity |
| Speedy | 2x movement speed for 10 seconds |

XP required to go from level `i` to `i+1`: **`20i`** new XP (each dropped pickup = 3 XP).

## 👾 Enemies

- **Tree** — a static obstacle, randomly placed on the map at the start of the game.
- **Tentacle Monster** — the simplest enemy; just walks toward the player. `HP: 25`
- **Eyebat** — fires a bullet at the player every 3 seconds. `HP: 50`
- **Elder (Boss Fight)** — spawns after half the match time has passed, dashes toward the player every 5 seconds, and is surrounded by a shrinking barrier that damages the player on contact. `HP: 400`

Enemy spawn rate increases as the match progresses.

## 🎯 Game Over

The game ends in one of three ways:
1. The player selects **Give Up** from the Pause menu.
2. The character's lives reach zero (loss).
3. The match timer runs out (win).

Final score is calculated as:

```
Score = survive_time(seconds) × kills
```

## 📋 Menus

- **Sign Up / Login** — includes a Guest option, a security question, and a random avatar
- **Main Menu** — access to Settings, Profile, Pre-game, and Scoreboard
- **Settings** — audio, music, controls, language, black & white mode
- **Profile** — change username/password, custom avatar, delete account
- **Pre-game** — choose Hero, weapon, and match duration
- **Pause** — resume, view active cheat codes and abilities, Give Up
- **Scoreboard** — top 10 players, sortable by Score / Username / Kills / survival time

## 🛠️ Cheat Codes

For easier testing:
- Reduce remaining time by 1 minute
- Add a character level
- Gain an extra life (only when at 0 lives)
- Jump straight to the Boss Fight

## 💾 Save System

The game can be saved from the Pause menu, and the player can resume from that exact point even after closing and reopening the app. User data is stored as JSON.

## 🌐 Language

The game supports two languages — **English** (default) and **French** — switchable from Settings. All menus, messages, and errors are fully bilingual.

## 🛠️ Tech Stack

- **Language:** Java
- **Framework:** [libGDX](https://libgdx.com/)
- **Architecture:** MVC
- **Build tool:** Gradle
- **Data storage:** JSON

## 📦 Installation & Running

### Requirements
- JDK 22 (the source level in `build.gradle` and `lwjgl3/build.gradle`)
- Git and a graphical desktop. The repository includes a Gradle wrapper.

### Run from source

```bash
git clone https://github.com/arshia-AB/20-Minutes-Till-Down.git
cd 20-Minutes-Till-Down
sh gradlew lwjgl3:run
```

On Windows, use `gradlew.bat lwjgl3:run` from Command Prompt. The first launch downloads the Gradle distribution and dependencies.

## 🧩 Building

```bash
sh gradlew lwjgl3:jar
```

Look for the desktop JAR in `lwjgl3/build/libs/`. See [the desktop build script](lwjgl3/build.gradle) for platform-specific tasks.

## 📄 License

This project is licensed under the MIT License.

## 📬 Contact

- GitHub: [@arshia-AB](https://github.com/arshia-AB)

---

<p align="center">Made with ❤️ and libGDX</p>
