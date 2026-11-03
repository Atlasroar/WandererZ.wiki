# Food Spoilage

Food Spoilage (formerly the standalone *SpoiledZ* mod) makes food items spoil over time, tracked against
the current in-game season from [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) or
[Serene Seasons](https://modrinth.com/mod/serene-seasons) (either one works — see
[Requirements](#requirements)).


## How spoilage works

- Food items tracked for spoilage accumulate a spoilage percentage over time based on how many seasons have
  passed since they were obtained (configurable, 4 seasons to fully spoil by default).
- Spoilage is tracked on items sitting in your inventory, in containers, dropped on the ground, cooking in
  a furnace/campfire, and in crafting-result slots — so you can't dodge spoilage by stashing food away.
- Fully spoiled tracked stacks (0% freshness) turn into **rotten flesh**, rather than remaining edible
  variants of the original food. The player-inventory conversion check runs every 100 ticks
  (about five seconds); food can still age while stored elsewhere. Legacy spoiled models remain bundled.
- Eating food at **25% freshness** always applies Poison I for `effectDuration` ticks (400 by default).
  There is no random `effectChance` setting. If a fully spoiled stack is eaten before conversion, its
  fallback effects are Nausea and Poison II.
- Cake also has spoiled slice variants that change appearance as it ages.
- Spoiled food can still be fed to composters or thrown away; some animals may still eat it depending on
  compatibility mods installed.
- Crafting with fresh ingredients can optionally reset an item's spoilage timer back to zero (off by
  default — see `freshCrafting` in [Configuration](Player-Configuration)).

## Which items spoil

A food item with a vanilla food component spoils automatically. The `spoiledz:spoiling_items` tag
also marks non-edible perishables such as wheat, egg, milk bucket, and honey bottle.
The `spoiledz:non_spoiling_items` tag takes precedence and explicitly excludes an item.
Both tags can be extended or overridden with a datapack — see
[Datapack Creation](Developer-Datapack-Creation).

## Requirements

Food Spoilage requires either [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) or
[Serene Seasons](https://modrinth.com/mod/serene-seasons) (plus Serene Seasons' required
[GlitchCore](https://modrinth.com/mod/glitchcore) library) to be installed separately — one of them drives
the season/calendar clock spoilage timing is based on. Fabric Seasons is preferred if both are installed. If
neither is installed, spoilage timing is simply disabled rather than crashing.
[Capsaicin](https://github.com/Siphalor/capsaicin) (the food-event library Food Spoilage's hooks are built
on) is bundled directly in the jar, so no separate download is needed for it.
[Farmer's Delight](https://modrinth.com/mod/farmers-delight-fabric), Expanded Delight, and Vinery are
optional — if installed, their food/drink items and block entities (cutting boards, cooking pots, skillets,
stoves, juicers, apple presses, wood-fired ovens) are tracked for spoilage too. See
[Compatibility](Player-Compatibility) for the full list.

See [Configuration](Player-Configuration) for the config screen options.

## Nutrition interaction

As of v2.7.0, [Nutrition](Player-NutritionZ) shares Capsaicin's food/cake events with spoilage.
Each consumption is counted once for nutrition. These are independent systems: a spoilage tag does not
define nutrient amounts, and receiving nutrients does not reset freshness. Nutrition continues working
when no season provider is installed.
