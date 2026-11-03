# Getting Started

These instructions describe WandererZ **v2.7.0 for Minecraft 1.20.1**.

## Requirements

| Dependency | Requirement |
|---|---|
| Minecraft | 1.20.1 |
| [Fabric Loader](https://fabricmc.net/) | 0.15.11 or newer |
| [Fabric API](https://modrinth.com/mod/fabric-api) | 0.92.2+1.20.1 or a compatible newer 1.20.1 build |
| [Cloth Config](https://modrinth.com/mod/cloth-config) | 11.1.118 or compatible newer 1.20.1 build |
| [LibZ](https://modrinth.com/mod/libz) | Install separately; inventory-tab library |
| [AutoTag](https://www.curseforge.com/minecraft/mc-mods/autotag) | 2.0.2+1.20 or compatible newer build; supplies Tiered's item tags |

Food Spoilage's clock additionally needs either [Fabric Seasons](https://modrinth.com/mod/fabric-seasons)
or [Serene Seasons](https://modrinth.com/mod/serene-seasons) with
[GlitchCore](https://modrinth.com/mod/glitchcore). Neither is required to launch WandererZ: without a
provider, spoilage timing is disabled and a warning is logged. Nutrition works without either provider.

Capsaicin and Reach Entity Attributes are bundled. Do not install standalone copies of the merged addons;
in particular, standalone NutritionZ is declared incompatible because its code is already included.

## Installation

1. Install Fabric Loader for Minecraft 1.20.1.
2. Put WandererZ and its required dependencies in the instance's `mods` folder.
3. Use the binary `wandererz-2.7.0.jar` from the [release](https://github.com/Atlasroar/WandererZ/releases/tag/v2.7.0),
   not the `-sources.jar`.
4. Install an optional season provider if you want food spoilage timing, and Mod Menu for in-game settings.
5. Launch the game. Install the same gameplay mod/dependency set on your server and clients.

## First steps in-game

- Open the WandererZ inventory tab to view your level, skill points, and stats.
- Open the Jobs tab to choose employment; see [Jobs](Player-Jobs).
- Open the skill screen using the configured keybind and spend skill points.
- Open the nutrient icon at the top-right of the survival inventory to view five nutrition meters.
  Hold either Shift key over food to show its nutrient values.
- Open **Mod Menu > WandererZ** for the seven-system config chooser.

All configs live under `config/WandererZ/`; supported older top-level files migrate automatically.
See [Configuration](Player-Configuration), [Nutrition](Player-NutritionZ), and
[Levels & Skills](Player-Levels-And-Skills).
