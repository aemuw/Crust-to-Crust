# Crust-to-Crust

![Godot](https://img.shields.io/badge/Godot-4.7.2-478CBF?logo=godotengine&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)

A 2D arcade runner built with **Godot 4.7.2 .NET and C#**.

Control a cube falling through an entire planet: travel across dangerous biomes, collect coins, manage light and temperature, unlock equipment, reach the core, and escape from the other side before starting another loop.

**Tech stack:** Godot 4.7.2 .NET · C# · .NET 8 · PowerShell

## Features

- Continuous fall through a planet with a core crossing, exit sequence, and repeatable loops.
- Four biomes: basalt rift, crystal belt, magma fissures, and the planetary core.
- Seed-based route generation for repeatable gameplay scenarios.
- Moving hazards, warning signals, safe passages, and different encounter types.
- Temperature, burning, water, and thermal capsules for cooling.
- Directional flashlight controlled with the mouse or right stick, with limited charge and batteries.
- Coins, score multiplier, magnet, shield, cosmetic trails, and unlockable characters.
- Shop with equipment upgrades, cosmetic skins, and persistent progression.
- Pause menu with audio, screen-shake, flash, and low-light settings.
- Ukrainian game interface.
- Automated smoke-test scenes for key gameplay systems.

## Run Locally

1. Install the **Godot 4.7.2 .NET** build and the .NET 8 SDK.
2. Open `crust-to-crust/project.godot` in Godot .NET.
3. Wait for the assets to import.
4. Build the C# project with the **Build** button.
5. Press **F5** to run the game.

The project requires the .NET edition of Godot because its gameplay code is written in C#.

## Controls

| Input | Action |
|---|---|
| A / D or Left / Right arrows | Move |
| Mouse | Aim the flashlight |
| Left mouse button / Y on gamepad | Toggle the flashlight |
| Right stick | Aim the flashlight |
| Esc / Start | Pause |
| A on gamepad | Confirm selection |
| B on gamepad | Return from the shop |

## Automated Checks

The project contains smoke-test scenes for the core loop, menus, progression, shop, lighting, hazards, biome transitions, and repeatable seeded routes.

Run the test suite with:

```powershell
.\crust-to-crust\Tools\Run-Smoke.ps1 -Godot "PATH_TO_GODOT.exe"
```

The script restores the save file after a normal test run. Some gameplay smoke scenes may create test records or add coins to the test save.

## Project Structure

```text
crust-to-crust/
├── Scenes/          # Gameplay scenes, menus, and UI
├── Scripts/         # C# gameplay code
├── Textures/        # Art and visual resources
├── Audio/           # Sound effects and music
├── Tools/           # Smoke-test scenes and test scripts
└── project.godot    # Godot project configuration
```

## Roadmap

### Completed

- [x] Core falling loop: descend through the planet, pass the core, exit on the other side, and begin a new loop.
- [x] Multiple biomes, hazards, lighting, temperature, cooling mechanics, and environmental transitions.
- [x] Shop, equipment upgrades, unlockable characters, cosmetic skins, and persistent progression.
- [x] Seed-based routes, tutorial, pause menu, accessibility settings, and Ukrainian interface localisation.
- [x] Automated smoke-test scenes for core gameplay, progression, menus, lighting, obstacles, and repeatable routes.

### Planned

- [ ] Run live playtests and adjust pacing, difficulty, economy, and reward balance.
- [ ] Test physical gamepad controls.
- [ ] Profile performance on lower-end hardware and optimise demanding scenes.
- [ ] Add more route variations between biomes.
- [ ] Add short precision challenges with rewards.
- [ ] Add gameplay screenshots, a GIF, or a short video to this README.
