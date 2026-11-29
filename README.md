# Maze Generator

A Unity game that combines first-person exploration of a procedurally generated maze with an enemy chase and a Pong minigame. Find your way from the starting corner to the finish, throw balls to score hits against the enemy, and discover a door that takes you to Pong.

## Gameplay and features

- **Procedural mazes:** A randomized depth-first search with backtracking carves connected passages. 
- **First-person exploration:** Move through the maze with keyboard and mouse or a gamepad. Reaching the finish displays a win message.
- **Enemy pursuit:** An enemy follows the shortest route through the maze using breadth-first search. Being caught reloads the maze scene and generates a new layout.
- **Throwable balls and scoring:** Each successful enemy hit adds one point. Three hits defeat the enemy, which respawns after five seconds in another cell.
- **Lighting and atmosphere:** Toggle day/night lighting, fog, and a flashlight. Footsteps, wall bumps, and projectile impacts provide audio feedback.
- **Save and load:** Save the maze seed, player position and view direction, score, and enemy state through the pause menu.
- **Pong minigame:** A randomly placed interior door saves your maze progress and opens the Pong menu. Choose local two-player play or a computer opponent; the first player to five points wins. Return to the maze through the Pong menu.
- **Exploration controls:** Reset to the starting point or toggle walking through walls.

## Run the project

1. Install **Unity Editor 6000.3.23f1** through Unity Hub, matching `ProjectSettings/ProjectVersion.txt`.
2. Clone or download this repository.
3. Add the repository root to Unity Hub as an existing project and open it with the matching editor.
4. Allow Unity to import assets and resolve the packages in `Packages/manifest.json`.
5. Open `Assets/Scenes/MazeGen.unity` and press **Play**.
6. Click the Game view to focus gameplay input. Press **Esc** to access the pause menu, including **Save**, **Load**, and **Resume**.

The project uses C#, the Universal Render Pipeline (URP 17.3.0), Unity Input System (1.20.0), and TextMesh Pro UI.

## Controls

### Maze

| Action | Keyboard / mouse | Gamepad |
| --- | --- | --- |
| Move | W / A / S / D | Left stick |
| Look | Mouse | Right stick |
| Throw a ball | Left mouse button | Right shoulder button |
| Toggle flashlight | L | South face button (A / Cross) |
| Toggle fog | F | Left trigger |
| Toggle day/night | N | Right trigger |
| Toggle walking through walls | C | North face button (Y / Triangle) |
| Return to the starting point | Home | West face button (X / Square) |
| Pause / resume | Esc | No binding configured |

Space is bound to a jump action, but the current handler only logs a message; it does not move the player.

### Pong

| Action | Controls |
| --- | --- |
| Move player 1 paddle | W / S or D / A; gamepad left stick up / down |
| Move player 2 paddle in local two-player mode | Up / Down or Right / Left arrow keys |
| Open the command console | C |
| Close the command console | Esc |

The Pong console supports `bg` to toggle the background color, `restart` to restart the match, and `clear` to clear console output.

## Scenes and builds

The project includes these enabled scenes in build order:

| Build index | Scene | Purpose |
| --- | --- | --- |
| 0 | `Assets/Scenes/MazeGen.unity` | Main maze game and application entry point |
| 1 | `Assets/Scenes/MainMenu.unity` | Pong mode selection and return to the maze |
| 2 | `Assets/Scenes/Game.unity` | Pong match |

To create a standalone build, open Unity's **Build Profiles**, select the target platform, confirm these scenes are included in this order, and build. Install the corresponding platform build support through Unity Hub if needed. Keep the maze at index 0 because the return-from-Pong flow uses that index by default.

## How maze generation works

`MazeGenerator` starts at the first cell and repeatedly picks an unvisited neighboring cell. It opens a passage between the two cells and uses a stack to backtrack when it reaches a dead end. Once every cell has been visited, it creates the walls, sizes the floor, places start and finish markers in opposite corners, and spawns the player.

One interior wall is replaced with the Pong door when a door prefab is assigned. Generation uses a random seed, allowing a saved game to reconstruct its maze layout.

To change the maze dimensions, select the object with the `MazeGenerator` component in the maze scene and adjust **Size X** and **Size Z** in the Inspector.

## Saving progress

The game uses one JSON save file, `maze-save.json`, stored under Unity's `Application.persistentDataPath`. A successful save logs the full path in the Unity Console. Saving again, including entering the Pong door, replaces the previous save.

Loading regenerates the maze from its saved seed and restores player position, camera yaw and pitch, score, and enemy position, rotation, health, spawn position, and remaining respawn delay. Maze dimensions, thrown balls, and lighting/fog/flashlight toggles are not stored, so keep the scene's maze dimensions unchanged when loading an existing save.

## Project structure

```text
Assets/
  Scenes/                  Maze, Pong menu, and Pong game scenes
  Scripts/
    MazeGame/              Player, enemy, projectiles, pause, and save/load
      Data/                Serializable save data
      MazeStuff/           Maze generation, score, Pong door, fog, and flashlight
    Pong/                  Ball, goals, and menu behavior
      Controls/            Human paddle controls and computer opponent
      Managers/            Match state, mode selection, and command console
    MazeMusic.cs           Maze music behavior
  Prefabs/                 Reusable game objects
  Models/                  3D assets
  Audio/                   Music and sound effects
  Materials/ and Mats/     Materials and custom shaders
  Settings/                Rendering settings
Packages/                  Unity package manifest and lock file
ProjectSettings/           Editor version, build scenes, and project configuration
```

Maze input is defined in `Assets/InputActions.inputactions` and consumed through `InputActions.cs`. Pong uses the embedded bindings in `Assets/InputSystem_Actions.cs`. Its accompanying `.inputactions` asset currently contains different action maps, so reconcile those maps before regenerating the Pong wrapper.
