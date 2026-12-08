# DECODIFY — Echoes of the Lost Kingdom

A 2D side-scrolling fantasy platformer built with **Phaser 3**, **TypeScript**, and **Vite**.

## How to Run the Game
1. Open a terminal (PowerShell or Command Prompt) in the project folder:
   ```powershell
   cd C:\Users\HP\.gemini\antigravity\scratch\decodify
   ```
2. Install dependencies (only needed once):
   ```powershell
   npm install
   ```
3. Start the game server:
   ```powershell
   npm run dev
   ```
4. Open **http://localhost:5173** in your browser (Chrome, Edge, or Brave).
   - The **intro video** (`public/intro.mp4`) plays automatically at the start. Press `Space`, `Enter`, or `Esc` (or click **Skip Intro**) to jump straight to the Title Screen.

To run validation and build for production:
```powershell
npm run check
```

## Controls
| Key | Action |
| :--- | :--- |
| `A` / `D` or `ArrowLeft` / `ArrowRight` | Move Left / Right |
| `Space`, `W`, or `ArrowUp` | Jump |
| `S` or `ArrowDown` | Drop through one-way platforms |
| `J` or `X` | Sword Attack |
| `Q` | **Shadow Echo** (unlocked in Level 2; leaves a spectral duplicate for 3.5s) |
| `E` or `Enter` | Interact with Lore Tablets / Advance Dialogue |
| `R` | Restart current level |
| `Esc` or `P` | Pause / Resume |
| `U` (on Level Select screen) | Unlock all 6 levels for judging |

## Campaign Levels (All 6 Playable)
1. **Level 01 — The Last Escape** (*Burning Village / Palace*): Tutorial stage with Orin's dialogue, fire hazards, Shadow Soldiers, sword combat, and checkpoints.
2. **Level 02 — The Whispering Forest** (*Enchanted Forest*): Meet **Lumi**, unlock **Shadow Echo** (`Q`), traverse moving log platforms, and solve Echo Switch gate puzzles.
3. **Level 03 — The Forgotten Ruins** (*Ancient Temple*): Face Stone Sentries, spike traps, multi-switch Echo puzzles, and Memory Tablets revealing Malakar's past.
4. **Level 04 — The Frozen Mountains** (*Snow Cliffs / Ice Caves*): Cross icy platforms, avoid spikes, defeat Snow Creatures, and use Shadow Echo to open the Ice Gate.
5. **Level 05 — The Shadow Fortress** (*Fortress Exterior / Prison Wing*): Battle Shadow Knights, lower the Dark Barrier with Shadow Echo, collect **3 Prison Keys**, and rescue **Queen Elara**.
6. **Level 06 — The Final Awakening** (*Throne Hall / Crystal Chamber*): Defeat **Malakar** across 3 telegraphed boss phases to restore the Crystal of Light.

## Assets & Offline Behavior
All character sprites, biome backgrounds, and Web Audio API sound effects are procedurally generated at runtime (`src/systems/TextureGenerator.ts`, `src/systems/AudioSystem.ts`)—no external API keys or internet connection required.
