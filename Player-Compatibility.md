# Compatibility

WandererZ v2.7.0 includes Jobs, RPG Difficulty, Tiered, Party, Food Spoilage, and Nutrition.
Most integrations listed below are optional. WandererZ-based mob scaling is available internally,
but its `levelFactor` defaults to `0.0` until the server opts in.

## Required dependencies

| Mod | What it's used for |
|---|---|
| [Fabric API](https://modrinth.com/mod/fabric-api) | Shared Fabric hooks |
| [Cloth Config](https://modrinth.com/mod/cloth-config) | Configuration |
| [LibZ](https://modrinth.com/mod/libz) | Inventory tabs |
| [AutoTag](https://www.curseforge.com/minecraft/mc-mods/autotag) | Provides the item tags (`c:pickaxes`, `c:armor`, etc.) that Tiered's tier modifiers key off of — required, install separately |

### Optional season providers

Food Spoilage can use [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) or
[Serene Seasons](https://modrinth.com/mod/serene-seasons) with [GlitchCore](https://modrinth.com/mod/glitchcore).
Fabric Seasons is preferred if both are installed. Without either provider, spoilage timing is disabled,
not a startup failure. Nutrition does not need a season provider.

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
| [Vinery](https://modrinth.com/mod/lets-do-vinery) | Food Spoilage compat for cooking pot, apple press, and wood-fired oven block entities |
| [Dehydration](https://modrinth.com/mod/dehydration) | Nutrition for configured non-food drinks; cross-mod drink packs for Meadow, NetherVinery, and Vinery |

These remain optional at runtime. Compat mixins or event hooks activate only when their matching mods
are loaded. Since v2.7.0, PlayerEx level lookup uses the native `playerex:level` attribute without
downloading the removed PlayerEx/Data Attributes Director's Cut projects at build time.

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

## Nutrition datapack compatibility

Nutrition adds **55 built-in optional packs**, activated by default only for their detected mods.
Examples include Farmer's Delight and its addons, Bakery, Beachparty, Brewery, Candlelight,
FarmAndCharm, HerbalBrews, Meadow, Vinery, NetherVinery, Create/Create Crafts & Additions, Ad Astra,
AdventureZ, BetterEnd, BetterNether, Naturalist, Supplementaries, and other food/fishing mods.
Three combined packs require **both Dehydration and Meadow, NetherVinery, or Vinery**.

The packs appear in `/datapack list` as `wandererz:*_nutrition_compat`. They add nutrition values,
not spoilage exemptions or new items. Standalone NutritionZ must not be installed alongside WandererZ.
See [Nutrition](Player-NutritionZ) and [developer templates](Developer-Datapack-Creation#6-nutrition-datapacks)
to add support or override values.

## Bundled dependencies

| Mod | What it's used for |
|---|---|
| [Capsaicin](https://github.com/Siphalor/capsaicin) | Shared food/cake events for spoilage and nutrition, plus spoilage food-property adjustments |
| [Reach Entity Attributes](https://github.com/JamiesWhiteShirt/reach-entity-attributes) | Tiered's reach/attack-range modifiers |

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
