# Pirates vs Crabs

A **Plants vs. Zombies**-inspired lane-defense strategy game built with **Phaser 3** and **Vite**. Command a crew of pirates on the ship's deck and fend off waves of invading crabs before they breach your defenses!

**Play Online:** https://meerazmaanali.github.io/pirates-vs-crabs/

## Gameplay

- **Lane Defense**: Select pirates from your crew bar and place them on the deck grid to block and defeat approaching crabs.
- **Gold Economy**: Earn **5 Gold per second** automatically to recruit and deploy new defenders.
- **Wave Progression**: Survive all enemy waves (`easy`, `medium`, `hard`) in each stage to unlock the next level (progress is saved in `localStorage`).
- **4 Levels**: Progress through 4 stages that gradually introduce tougher crabs, longer waves, and additional pirate units.

## Units

### Pirates (Defenders)

| Unit | Cost | Health | Damage | Role |
| :--- | :---: | :---: | :---: | :--- |
| **Harpoon Pirate** | 50 Gold | 200 | 50 | Close-range melee defender |
| **Hiding Pirate** | 75 Gold | 275 | 35 | Sturdy close-range defender |
| **Cannon Pirate** | 100 Gold | 300 | 70 | Ranged defender firing cannonballs down the lane |
| **Barrel** | 20 Gold | 400 | 0 | Defensive barricade to stall advancing crabs |

### Crabs (Enemies)

| Enemy | Health | Damage | Speed | Behavior |
| :--- | :---: | :---: | :---: | :--- |
| **Normal Crab** | 100 | 25 | 50 | Standard advancing crab |
| **Armoured Crab** | 200 | 35 | 30 | Slower, heavily armoured crab |
| **Octo Crab** | 150 | 50 | 30 | Ranged crab that fires ink projectiles |

## Tech Stack

- [Phaser 3](https://phaser.io/) (Arcade Physics, Scenes, Audio)
- [Vite](https://vitejs.dev/)
- Vanilla JavaScript (ES Modules), HTML5 & CSS3

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)

### Installation & Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open the local URL shown in your terminal (typically `http://localhost:5173`) in your browser.

### Other Scripts

- `npm run build` — Build the project for production.
- `npm run preview` — Preview the production build locally.

## Project Structure

```text
pirates-vs-crabs/
├── index.html
├── main.js                  # Phaser game configuration & entry point
├── package.json
├── style.css
├── vite.config.js
└── src/
    ├── assets/
    │   ├── images/          # Sprites, backgrounds, UI graphics
    │   └── sounds/          # Background music and sound effects
    ├── gameobjects/
    │   ├── bullet.js        # Cannonball & octo-bullet projectiles
    │   ├── crab.js          # Crab enemy logic & stats
    │   └── pirate.js        # Pirate defender logic & stats
    ├── scenes/
    │   ├── BootScene.js
    │   ├── MainMenuScene.js
    │   ├── LevelSelectScene.js
    │   ├── GameScene.js
    │   ├── LevelCompleteScene.js
    │   └── GameOverScene.js
    └── utils/
        └── ui.js            # Shared UI helpers
```
