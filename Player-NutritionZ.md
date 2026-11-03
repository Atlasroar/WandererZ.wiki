# Nutrition

WandererZ **v2.7.0** integrates NutritionZ directly. No standalone NutritionZ download or new required
dependency is needed. The nutrition system works independently of the season providers used by
[Food Spoilage](Player-SpoiledZ).

## Reading your nutrients

Open the nutrient icon in your **survival inventory** (default position: `posX = 162`, `posY = 5`,
relative to the inventory panel). The nutrition screen shows five meters:

| Nutrient | Typical sources to investigate |
|---|---|
| Carbohydrates | Bread, potatoes, other starchy foods |
| Protein | Meat and fish |
| Fat | Meat and rich foods |
| Vitamins | Fruit and vegetables |
| Minerals | Mixed foods; check tooltips |

Hold **either Shift key** while hovering over an item to see its configured nutrient amounts.
Those are authoritative server values, not calculated from hunger or saturation. The nutrition screen
refreshes while it is open and shows the server's maximum and thresholds.

## Gaining and losing nutrition

- Eating a configured food adds its positive nutrient amounts, capped at the configured maximum.
- Eating a slice of cake provides its configured cake nutrients.
- When exhaustion actually reduces the hunger bar after saturation is depleted, all five nutrients
  decrease by one. This is not a flat countdown per minute.
- With Dehydration installed, configured non-food drinks can also provide nutrients. Edible drinks use
  the normal food event and are not counted twice.
- Food with no nutrition definition adds no nutrients. Its normal hunger/saturation behavior is unchanged.

By default each meter has a maximum of **300**. New players, and existing players whose save lacks
nutrition data, start at **150**. Nutrition is saved with the player's hunger data.

## Thresholds and effects

Default ranges are **0-30 low**, **31-269 neutral**, and **270-300 high**. Effects are checked about
once per second. Temporary attribute modifiers are replaced or removed when the range changes; status
effects already granted expire normally rather than being instantly cleared. Creative and spectator
players do not receive nutrition attribute/status-effect refreshes.

The shipped upstream defaults are:

| Nutrient | High range | Low range |
|---|---|---|
| Carbohydrates | +0.5 attack speed, +0.02 movement speed | Same attribute bonuses |
| Protein | +2 attack damage, +1 attack knockback | Same attribute bonuses |
| Fat | +2 armor, +0.1 knockback resistance | Same attribute bonuses |
| Vitamins | +2 max health, Regeneration I | +2 max health, Weakness I |
| Minerals | +1 armor toughness, Haste I | +1 armor toughness, Unluck II |

**Low does not automatically mean every effect is a penalty.** These are the imported NutritionZ defaults.
Server owners can replace both sides with datapacks, including choosing actual negative attribute values.
Nutrition modifiers stack through the attribute system with skill/equipment bonuses rather than replacing
their base values.

## Configuration and compatibility

Use **Mod Menu > WandererZ > Nutrition**, or edit `config/WandererZ/nutritionz.json5` while stopped.
The main WandererZ config's `enableNutritionZ` toggle controls registration and requires a restart.
A legacy `config/nutritionz.json5` migrates automatically when the new file does not already exist.

WandererZ includes **55 optional nutrition compatibility packs**. They are enabled by default when
their matching mods are present; cross-mod drink packs also require Dehydration. See
[Compatibility](Player-Compatibility#nutrition-datapack-compatibility).

Nutrition and spoilage share the bundled Capsaicin food events but remain separate systems:
adding nutrients does not make food fresh, and excluding an item from spoilage does not give it nutrients.
At 25% freshness, the existing spoilage Poison effect still applies. Fully spoiled tracked food becomes
rotten flesh under the spoilage system.

For exact JSON formats, see [NutritionZ integration](Developer-NutritionZ-Integration) and the
[nutrition datapack templates](Developer-Datapack-Creation#6-nutrition-datapacks).
