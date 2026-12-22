# Skylighter 2

A 2D pixel art platformer made in Godot. The player jumps between floating islands,
fights skeletons and collects gems on the way to the flag. It is the sequel to
[Skylighter](https://github.com/Kenobi127/HackMT_2024_Skylighter1), our HackMT 2024
game.

<img src="assets/icon/icon.png" width="200" alt="The player attacking a skeleton">

It can be played in the browser on [itch.io](https://kenobi12.itch.io/skylighter-2).

## Features

- **Combat:** up to three sword attacks in a row.
- **Movement:** double jump, crouch and slide.
- **Enemies and traps:** skeletons that attack the player, and spikes.
- **Gems:** chests and defeated skeletons drop gems. Each color has a different value.
- **Levels:** a tutorial and three levels. The time and gems are shown at the end of
  each one.
- **Arena mode:** a level to spawn skeletons and practice fighting.
- **Minimap:** shows the level and where the enemies are.

## Controls

| Action | Keyboard and mouse | Controller (Xbox) |
|--------|--------------------|-------------------|
| Move | `A` / `D` | Left stick |
| Jump / double jump | `Space` | `A` |
| Attack | Left click or `Enter` | `X` |
| Slide | `Shift` | `RB` |
| Crouch | `C` | `B` |
| Pause | `Esc` or `M` | `Start` |
| Spawn a skeleton (arena mode) | `1` | |

## How it works

- **State machine** (`scripts/player/player2_0.gd`): the player has one state for each
  action, like idle, running, jumping or attacking. Each state has its own function,
  so only the code for the current action runs.
- **Scene manager** (`scripts/menus/scene_manager.gd`): changes between the menus and
  the levels, and keeps the timer and the gem count.

## Running

1. Download [Godot 4.2](https://godotengine.org/download/archive/) and clone this
   repository.
2. In Godot, click **Import** and choose the `project.godot` file.
3. Press `F5` to play.

## Team

Mateo Lopez Moncaleano, Angel Vazquez, Brent Yelle, Jaelin Mckethan, Joseph Mego,
Kiriti Vundavilli and Natalie Mertz.
