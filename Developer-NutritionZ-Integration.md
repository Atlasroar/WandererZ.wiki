# NutritionZ Integration and Templates

WandererZ **v2.7.0** integrates the MIT-licensed
[xR4YM0ND/NutritionZ 1.20 branch](https://github.com/xR4YM0ND/NutritionZ/tree/1.20), pinned to
[`de5d32a33840bb39ee0aaa1bd64ea5cb14435eec`](https://github.com/xR4YM0ND/NutritionZ/commit/de5d32a33840bb39ee0aaa1bd64ea5cb14435eec).
The implementation was merged in [#14](https://github.com/Atlasroar/WandererZ/pull/14).
The jar includes `LICENSE-NutritionZ` with the upstream MIT notice and credits Globox_Z and xR4YM0ND.
This does not relicense the rest of WandererZ.

## Packaging and registration

- Java stays under `net.nutritionz`; assets, data, and packet IDs retain `nutritionz`.
- `NutritionMain` and `NutritionClient` join the existing Fabric entrypoint arrays.
  `nutritionz.mixins.json` is the seventh mixin configuration.
- `config/WandererZ/nutritionz.json5` has a Mod Menu chooser button. Matching legacy top-level config
  migrates if the destination does not already exist. Config is registered even when nutrition is disabled.
- `enableNutritionZ` in the core config controls registration and requires a restart.
  Standalone `nutritionz` is declared incompatible to prevent duplicate code and hooks.
- The 55 imported optional compatibility packs use `getModContainer("wandererz")` and are registered as
  `wandererz:<name>_nutrition_compat`, enabled by default for detected matching mods. Data namespaces
  inside them are unchanged. Three drink cross-packs additionally require Dehydration.
- No extra hard dependency was introduced. Capsaicin was already bundled for SpoiledZ. Dehydration's
  event/API use is isolated in `compat.DehydrationCompat` and initialized only when installed.

## Shared food events and spoilage

The merged implementation uses **Capsaicin `FoodEvents.EATEN`**, not a second ordinary-food injection.
The nullable food context supplies either a consumed item stack or a block state for cake. Each food
or cake consumption adds nutrients exactly once. Dehydration's drink listener handles **non-food**
drinks only so edible drinks are not counted again.

Spoilage still owns freshness tracking, fixed low-freshness effects, and rotten-flesh conversion.
Nutrition owns nutrient values and threshold effects. They do not overwrite each other's saved state
or require each other's toggle/season provider.

## Persistence, effects, and synchronization

`HungerManagerMixin` implements `HungerManagerAccess` for five integer levels:
`0` carbohydrates, `1` protein, `2` fat, `3` vitamins, `4` minerals.
The retained NBT keys are `CarbohydrateLevel`, `ProteinLevel`, `FatLevel`, `VitaminLevel`, and
`MineralLevel`. Numeric upstream float saves are accepted, missing values start at half the maximum,
and values are clamped to `0..maxNutrition`.

All five levels decrease when exhaustion reduces hunger after saturation is depleted.
The server checks effects every 20 ticks. Nutrient-specific temporary attribute modifiers are removed
or replaced on transitions and datapack reloads rather than stacked repeatedly. Creative/spectator
players receive no nutrition-effect refreshes. Previously granted status effects keep their normal
remaining duration.

Server maps and client display caches are **separate**, including on an integrated server.
The server sends food values at join and successful datapack reload. Screen requests return nutrient
levels, the server's maximum/thresholds, and effects; the open screen refreshes every 20 ticks.
The inventory button is hidden when the server does not advertise the request channel.

## Food-value datapack template

Start with [pack metadata and installation](Developer-Datapack-Creation#pack-scaffold-and-installation).
File: `data\wandererz_custom\nutrition\custom_foods.json`

```json
{
  "minecraft:bread": {
    "carbohydrates": 12,
    "protein": 2,
    "fat": 1,
    "vitamins": 0,
    "minerals": 1
  },
  "minecraft:cake": {
    "carbohydrates": 8,
    "protein": 2,
    "fat": 4,
    "vitamins": 0,
    "minerals": 1
  }
}
```

Values must be nonnegative integers. Omitted fields become zero; each item definition replaces its
whole tuple. Cake amounts apply per slice. Use a real installed mod item ID for modded food or drinks.

## Effect datapack template

File: `data\wandererz_custom\nutrition_manager\protein.json`

```json
{
  "protein": {
    "replace": true,
    "positive": {
      "minecraft:generic.attack_damage": {
        "operation": "ADDITION",
        "value": 2.0
      }
    },
    "negative": {
      "minecraft:weakness": {
        "duration": 319,
        "amplifier": 0
      }
    }
  }
}
```

This deliberately sets high protein to +2 attack damage and low protein to Weakness I.
Shipped upstream low-range defaults are **not all penalties**; inspect
[`default.json`](https://github.com/Atlasroar/WandererZ/blob/1.20/src/main/resources/data/nutritionz/nutrition_manager/default.json)
before assuming their intent. Attribute entries use `value`; Tiered uses `amount`.

Each provided `positive`/`negative` object replaces that side; `replace: true` first clears both.
An empty side `{}` disables it. Defaults are low `<= 30`, high `>= 270`, max `300`; thresholds belong
in the JSON5 config, not in effect data.

Both nutrition loaders select the highest-priority pack for matching resource paths. Across different
paths they load namespace `nutritionz` first, then other namespaces in identifier order; later definitions
win. `wandererz_custom` therefore loads after defaults, but another later-sorting namespace can still
override it. Use an exact original path for a targeted pack-priority override.

See the [complete nutrition reference](Developer-Datapack-Creation#6-nutrition-datapacks) for clearing
effects and reload behavior, and [API Usage](Developer-API-Usage#nutrition-hungermanageraccess) for code.

## Regression coverage

`.\gradlew.bat runGameTest` runs seven real Fabric server tests covering save/default compatibility,
single-counted foods, cake, effect transitions/reload cleanup/creative cleanup, disabled behavior,
exhaustion depletion, and repeated datapack overrides. The Linux and Windows build jobs run these
after `build`; see [Build & Release](Developer-Build-And-Release).
