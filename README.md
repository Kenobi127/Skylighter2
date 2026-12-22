# ⚔️ Skylighter 2

A 2D pixel art platformer made in Godot. Jump between floating islands, fight skeletons and collect gems on your way to the flag. It is the sequel to [Skylighter](https://github.com/Kenobi127/HackMT_2024_Skylighter1), our HackMT 2024 game.

<img src="assets/icon/icon.png" width="200" alt="The player attacking a skeleton">

**[▶ Play it in the browser on itch.io](https://kenobi12.itch.io/skylighter-2)**

---

## ✨ Features

* **Combat:** Chain up to three sword attacks in a row.
* **Movement:** Double jump, crouch and slide.
* **Enemies and Traps:** Skeletons that attack you, and spikes.
* **Chests and Gems:** Chests and defeated skeletons drop gems of different colors, and each color has a different value.
* **Levels:** A tutorial and three levels. Your time and gems are shown at the end of each one.
* **Arena Mode:** Spawn as many skeletons as you want and practice fighting.
* **Minimap:** Shows the level and where the enemies are.

---

## ⌨️ Controls

| Action | Keyboard / Mouse | Controller (Xbox) |
|---|---|---|
| Move | `A` / `D` | Left stick |
| Jump / double jump | `Space` | `A` |
| Attack | Left click or `Enter` | `X` |
| Slide | `Shift` | `RB` |
| Crouch | `C` | `B` |
| Pause | `Esc` or `M` | `Start` |
| Spawn a skeleton (Arena Mode) | `1` | |

---

## 🚀 Running the Project

1. Download [Godot 4.2](https://godotengine.org/download/archive/) and clone this repository.
2. In Godot, click **Import** and choose the `project.godot` file.
3. Press `F5` to play.

---

## 🧠 How It Works

* **State machine:** The player has one state for each action (idle, running, jumping, attacking...). Each state has its own function, so only the code for the current action runs. It is in `scripts/player/player2_0.gd`.
* **Scene manager:** `scripts/menus/scene_manager.gd` changes between the menus and levels, and keeps the timer and the gem count.

---

## 👥 Team

Mateo Lopez Moncaleano, Angel Vazquez, Brent Yelle, Jaelin Mckethan, Joseph Mego, Kiriti Vundavilli and Natalie Mertz
