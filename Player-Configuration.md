# Configuration

WandererZ uses [Cloth Config](https://modrinth.com/mod/cloth-config) and integrates with
[Mod Menu](https://modrinth.com/mod/modmenu). In v2.7.0, **Mod Menu > WandererZ** opens a chooser
for seven systems:

| Screen | File relative to the Minecraft instance |
|---|---|
| WandererZ | `config/WandererZ/wandererz.json5` |
| Jobs | `config/WandererZ/jobsaddon.json5` |
| RPG Difficulty | `config/WandererZ/rpgdifficulty.json` |
| Tiered | `config/WandererZ/tiered.json5` |
| Party | `config/WandererZ/partyaddon.json5` |
| Food Spoilage | `config/WandererZ/spoiledz.json5` |
| Nutrition | `config/WandererZ/nutritionz.json5` |

The shared folder was introduced in v2.6.0. Matching older top-level files migrate automatically
when the destination does not already exist. Back up files before manual edits and edit while the
client/server is stopped. RPG Difficulty uses JSON; the others use JSON5. Disabled integrations may
not generate their config file until first enabled.

## Integration toggles

The main WandererZ config's **Integrations** category exposes these booleans, all `true` by default:
`enableJobsAddon`, `enableRpgDifficulty`, `enableTiered`, `enablePartyAddon`, `enableSpoiledZ`,
and `enableNutritionZ`. **Restart after changing them** because registration occurs at startup.
The core leveling system has separate progression options, not a seventh integration toggle.

## Notable WandererZ options
- XP gain rates per activity (mining, combat, farming, fishing, brewing, etc.)
- Per-skill point effect scaling (health, strength, agility, defense, stamina, luck, archery, trade, smithing, mining, farming, alchemy)
- Max level / max skill points
- Hard mode (reset-on-death behavior)

## Notable Jobs options
| Option | Default | Meaning |
|---|---|---|
| `employedJobs` | 2 | How many jobs a player can hold at once |
| `jobChangeTime` | 24000 | Ticks before you can change jobs again |
| `resetCurrentJobXP` | true | Reset current job XP on death |
| `jobMaxLevel` | 100 | Max level per job |
| `jobXPBaseCost` / `jobXPCostMultiplicator` / `jobXPExponent` / `jobXPMaxCost` | 100 / 0.5 / 2 / 0 | XP curve: `base + multiplicator * level^exponent` (capped at `jobXPMaxCost` if non-zero) |
| `<job>XP` (e.g. `minerXP`, `farmerXP`, ...) | varies | Default XP granted per job-related action |
| `xpMultiplicator` | 3 | Vanilla XP granted per job level, times job level |
| `levelZXPMultiplicator` | 3 | WandererZ XP granted per job level, times job level |
| `moneyMultiplicator` | 20 | Numismatic Overhaul currency granted per job level (if installed) |
| `allowMaxLvlProgress` | false | Allow continuing to earn job XP past max level |

All generated files live under `config/WandererZ/`, not loose in the top-level `config/` folder.

See [Jobs](Player-Jobs) for how these options affect gameplay.

## Notable RPG Difficulty options
| Option | Default | Meaning |
|---|---|---|
| `increasingDistance` / `distanceFactor` | 300 / 0.1 | Mob factor increases 10% per 300 blocks from spawn |
| `increasingTime` / `timeFactor` | 60 / 0.05 | Mob factor increases 5% per 60 minutes survived |
| `heightDistance` / `heightFactor` | 30 / 0.1 | Mob factor increases 10% per 30 blocks above/below sea level |
| `maxFactorHealth` / `maxFactorDamage` / `maxFactorProtection` | 3.0 / 3.0 / 1.5 | Maximum multipliers for each attribute |
| `allowRandomValues` / `randomChance` / `randomFactor` | false / 10% / 10% | Optional random swing on the final factor |
| `extraXp` / `maxXPFactor` | true / 2.0 | Grant bonus vanilla XP scaled by the health multiplier, capped at 2x |
| `dropMoreLoot` / `moreLootChance` / `maxLootChance` | false / 0.02 / 0.7 | Extra loot table rolls, chance scales with mob level/multiplier |
| `levelFactor` / `playerRadius` | 0.0 / 100 | Only applies when WandererZ/PlayerEx is loaded — scales mobs by nearby players' level instead of/alongside distance-time-height |
| `allowSpecialZombie` / `bigZombieChance` / `speedZombieChance` | true / 10% / 10% | Chance to spawn oversized or speed-variant zombies |
| `dynamicBossModification` / `dynamicBossModificator` / `bossMaxFactor` | true / 0.3 / 3.0 | Each nearby player further scales boss (incl. Wither/Ender Dragon) attributes |
| `excludedEntity` | `the_bumblezone:cosmic_crystal_entity` | Entities excluded from all scaling |

See [RPG Difficulty](Player-RpgDifficulty) for how these options affect gameplay.

## Notable Tiered options
| Option | Default | Meaning |
|---|---|---|
| `wandererzReforgeModifier` | 0.01 | Reforge odds improvement per Smithing skill point (always active now that Tiered is bundled) |
| `enableReforgingTab` | true | Show the dedicated inventory Reforging tab in addition to anvil-based reforging |
| `tooltipBorders` | true | Render a colored border around tiered item tooltips matching the tier's color |
| Per-tier weight/chance options | varies | Control how common each of the six tiers (common/uncommon/rare/epic/legendary/unique) is when rolled |

See [Tiered](Player-Tiered) for how these options affect gameplay.

## Notable Party options
| Option | Default | Meaning |
|---|---|---|
| `groupSize` | 7 | Maximum number of players allowed in one group |
| `distributeVanillaXP` | true | Share vanilla XP picked up by a group member with nearby members |
| `distributeLevelZXP` | true | Share WandererZ player XP picked up by a group member with nearby members |
| `invitationTime` | 1200 | Ticks a group invitation stays valid before expiring |
| `groupXpBonus` | 0.05 | Bonus XP multiplier per additional group member |
| `fullGroupBonus` | 0.5 | Extra bonus multiplier when the group is at max size |
| `showGroupHud` / `hudMaxWidth` / `hudOpacity` / `hudPosX` / `hudPosY` | true / 55 / 0.75 / 0 / 0 | Client-only group HUD appearance/position |

See [Party](Player-PartyAddon) for how these options affect gameplay.

## Notable Food Spoilage options
| Option | Default | Meaning |
|---|---|---|
| `seasonSpoilage` | 4 | Number of seasons that pass before a tracked food item is 100% spoiled |
| `freshCrafting` | false | Reset an item's spoilage timer back to zero when crafted with fresh ingredients |
| `effectDuration` | 400 | Duration in ticks of the fixed low-freshness status effects |

Since v2.5.0, `effectChance` no longer exists. Eating food at 25% freshness always applies Poison I;
fully spoiled stacks turn into rotten flesh. Spoilage timing requires an optional season provider.
See [Food Spoilage](Player-SpoiledZ) for details.

## Nutrition options

| Option | Default | Meaning |
|---|---|---|
| `maxNutrition` | 300 | Maximum per nutrient; new/missing save values start at half |
| `negativeNutrition` | 30 | Low-range effects apply at or below this amount |
| `positiveNutrition` | 270 | High-range effects apply at or above this amount |
| `posX` / `posY` | 162 / 5 | Client inventory-button position relative to the inventory panel |
| `carbohydrateItemId` | `minecraft:sugar` | Carbohydrate meter icon |
| `proteinItemId` | `minecraft:chicken` | Protein meter icon |
| `fatItemId` | `minecraft:porkchop` | Fat meter icon |
| `vitaminItemId` | `minecraft:apple` | Vitamin meter icon |
| `mineralItemId` | `minecraft:iron_nugget` | Mineral meter icon |

Thresholds must satisfy `0 <= negativeNutrition < positiveNutrition <= maxNutrition`.
On a server, its values and thresholds control gameplay and the nutrition display; button position
and icon preferences are client-side. Per-food nutrient values and high/low effects belong in
[datapacks](Developer-Datapack-Creation#6-nutrition-datapacks), not in this config.
