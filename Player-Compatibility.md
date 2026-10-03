# Compatibility

WandererZ (with Jobs, RPG Difficulty, Tiered, Party, and Food Spoilage integrated) interoperates with several other mods. Most of these are optional — they just unlock extra behavior when present. Note: RPG Difficulty's WandererZ-based mob scaling is now built-in and always active (see [RPG Difficulty](Player-RpgDifficulty)), not conditional on a separate install anymore.

## Required dependencies

| Mod | What it's used for |
|---|---|
| [AutoTag](https://www.curseforge.com/minecraft/mc-mods/autotag) | Provides the item tags (`c:pickaxes`, `c:armor`, etc.) that Tiered's tier modifiers key off of — required, install separately |
| [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) | Drives the season/calendar clock that Food Spoilage's spoilage timing is based on — one of Fabric Seasons/Serene Seasons is required, install separately |

## Open PR: alternative season provider

[Serene Seasons](https://modrinth.com/mod/serene-seasons) (plus its required
[GlitchCore](https://modrinth.com/mod/glitchcore) library) is supported as an alternative to Fabric Seasons
for Food Spoilage in an open pull request, **not yet merged into a release**. Once merged, either season mod
will work (Fabric Seasons is preferred if both are installed), and Food Spoilage's timing is disabled rather
than broken if neither is present.

## Optional gameplay-integration mods
| Mod | What it unlocks |
|---|---|
| [TreeChop](https://modrinth.com/mod/treechop) | Lumberjack job XP is granted per tree felled via TreeChop's bulk-chop, scaled by number of chops |
| [Farmer's Delight](https://modrinth.com/mod/farmers-delight-fabric) | Farmer/cooking related compat mixins (e.g. cooking pot results) |
| [FallingTree](https://modrinth.com/mod/fallingtree) | Lumberjack-related block-wrapper compat mixin |
| [Harvest Scythes](https://modrinth.com/mod/harvest-scythes) | Scythe item compat mixin for Farmer job XP |
| [Numismatic Overhaul](https://modrinth.com/mod/numismatic-overhaul) | Job level-ups can grant in-game currency (`moneyMultiplicator` config) |
| [NamePlate](https://modrinth.com/mod/nameplate) | RPG Difficulty reads a mob's displayed RPG level to scale bonus loot chance |
| [PlayerEx](https://modrinth.com/mod/playerex) | RPG Difficulty uses PlayerEx attribute levels instead of WandererZ levels for mob scaling, including boss/Ender Dragon-specific scaling |
| [EasyAnvils](https://www.curseforge.com/minecraft/mc-mods/easy-anvils) | Tiered's reforge compat with EasyAnvils' custom anvil screen |
| [TooltipFix](https://modrinth.com/mod/tooltipfix) | Tiered tooltip-rendering compat |
| [Clumps](https://modrinth.com/mod/clumps) | Party's shared-XP system correctly handles clumped XP orbs instead of treating them as a single large orb |
| [Xaero's World Map](https://modrinth.com/mod/xaeros-world-map) | Party group members' positions can show up as markers on your map |
| [Expanded Delight](https://modrinth.com/mod/expanded-delight) | Food Spoilage compat mixins for Expanded Delight's food/block entities |
| [Vinery](https://modrinth.com/mod/lets-do-vinery) | Food Spoilage compat mixins for Vinery's cutting board, juicer, and apple press block entities |

These are all **optional compile-time dependencies**; the mixins that use them are conditionally applied only if the target mod is actually loaded (see [Developer Architecture](Developer-Architecture) for how).

## Food Spoilage datapack compatibility (no install required)

WandererZ ships optional datapack tag entries (not hard dependencies — safe if the mod isn't installed) so
food from the following mods spoils correctly out of the box:

| Mod | Compatibility |
|---|---|
| [Farmer's Delight Refabricated](https://github.com/MehVahdJukaar/FarmersDelightRefabricated) | Raw/cooked dishes spoil; Smoked Ham is exempt |
| [HerbalBrews](https://github.com/Let-s-Do-Collection/HerbalBrews) | Fresh herbs/brewed tea & coffee spoil; dried teas are exempt |
| [Vinery](https://github.com/Let-s-Do-Collection/Vinery) | Fresh grapes/cherries/juices spoil; fermented wines, ciders, and mead are exempt |
| [Meadow](https://github.com/Let-s-Do-Collection/Meadow) | Fresh cheeses, milk, and buffalo meat spoil |
| [FarmAndCharm](https://github.com/Let-s-Do-Collection/FarmAndCharm) | Fresh produce/dishes spoil; flour, yeast, barley, and oat are exempt |
| [Bakery](https://github.com/Let-s-Do-Collection/Bakery) | Fresh baked goods spoil; jams are exempt |
| [Candlelight](https://github.com/Let-s-Do-Collection/Candlelight) | Fine-dining dishes spoil |
| [Brewery](https://github.com/Let-s-Do-Collection/Brewery) | Snacks/dishes and raw hops spoil; beers, whiskeys, and dark brew are exempt |

See [Developer: Datapack Creation](Developer-Datapack-Creation#5-food-spoilage-datapacks) for the tag
format and how to customize this list yourself.

## Bundled dependency

| Mod | What it's used for |
|---|---|
| [Capsaicin](https://github.com/Siphalor/capsaicin) | Food-eaten/food-properties-modification event hooks Food Spoilage is built on — bundled directly in the jar, no separate install needed |

## Built-in resource pack compatibility

WandererZ auto-registers built-in resource packs (visual/tag compatibility layers) when the following mods are detected, so their blocks/items work correctly with job restrictions out of the box:

- Bakery
- BetterEnd
- BetterNether
- Candlelight
- EarlyStage
- Snuffles
- Supplementaries
- Vinery

These packs are enabled by default and require no manual setup.

## UI/API integrations

- **Mod Menu** — single combined config entry (see [Configuration](Player-Configuration))
- **REI** / **EMI** — recipe viewer plugins for WandererZ's custom items
- **Jade** (WAILA) — shows level-related info when looking at relevant blocks
- **libz** — shared tab-registry library used to add the WandererZ and Jobs inventory tabs
