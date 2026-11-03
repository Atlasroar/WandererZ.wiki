# Architecture & Internal Jar Breakdown

WandererZ **v2.7.0** ships as a single jar (`wandererz-2.7.0.jar`) under Fabric mod id **`wandererz`**,
with seven codebases retaining their Java packages and resource namespaces.
For editable data rather than implementation details, use the
[datapack template index](Developer-Datapack-Creation#template-index).

## Top-level package split

```
net.wandererz.*        – the original WandererZ mod (player levels, skills, stats)
net.jobsaddon.*     – the former JobsAddon mod (job system), merged in v1.5.0
net.rpgdifficulty.* – the former RpgDifficulty mod (mob difficulty scaling), merged in v1.6.0
draylar.tiered.*    – the former Tiered mod (item rarity tiers + anvil reforging), merged in v2.1.0
net.partyaddon.*    – the former PartyAddon mod (player parties/groups, shared XP), merged in v2.2.0
net.spoiledz.*      – the former SpoiledZ mod (seasons-based food spoilage), merged in v2.3.0
net.nutritionz.*    – the former NutritionZ mod (food nutrients and threshold effects), merged in v2.7.0
```

The package roots are disjoint, even where class names repeat (`ConfigInit`, `EventInit`,
`PlayerEntityMixin`, and others). Keeping upstream roots makes integrations easier to audit.
Tiered alone retains a `draylar` rather than `net` root. SpoiledZ and NutritionZ are general-purpose
food systems; the Nutrition merge adds explicit shared food-event handling rather than duplicating it.
See the individual [integration histories](Developer-Guide) for decisions and current templates.

### `net.wandererz` subpackages
| Package | Responsibility |
|---|---|
| `access` | Mixin-implemented interfaces exposed as a public API (`PlayerSyncAccess`, `PlayerStatsManagerAccess`, `PlayerListAccess`, `PlayerBreakBlockAccess`, `PlayerDropAccess`, `MobEntityAccess`) |
| `compat` | REI/EMI recipe plugin integration |
| `config` | `WandererzConfig` (Cloth Config `@Config`) + the combined `ModMenuIntegration` |
| `criteria` | Custom advancement criteria/predicates for skill-based advancements |
| `data` | `LevelLoader`/`LevelLists` — data-driven interaction/item/crafting restrictions |
| `entity` / `entity.render` | `LevelExperienceOrbEntity` and its renderer |
| `init` | Registration classes (commands, compat hooks, config, criteria, entities, events, items, JSON readers, keybinds, rendering, tags) |
| `item` | Custom items (`RareCandyItem`, `StrangePotionItem`) |
| `mixin.*` | ~90 mixins across `block`, `compat`, `entity`, `item`, `misc`, `player` — see below |
| `network` | `PlayerStatsClientPacket` / `PlayerStatsServerPacket` custom payloads |
| `screen` | Skill list/info screens + widgets |
| `stats` | `PlayerStatsManager`, `Skill` |
| `util` | `TooltipUtil` |
| `waila` | Jade/WAILA plugin integration |

### `net.jobsaddon` subpackages
| Package | Responsibility |
|---|---|
| `access` | `JobsManagerAccess` (fetches the per-player `JobsManager`), `PlayerAccess` (block-break/recipe tracking helpers used to prevent XP farming exploits) |
| `config` | `JobsAddonConfig` (Cloth Config `@Config`) |
| `criteria` | `JobUpCriterion` / `JobPredicate` — advancement triggers for job level-ups |
| `data` | `JobLoader` / `JobLists` — data-driven per-job XP tables loaded from `data/jobsaddon/<job>/*.json` |
| `init` | Registration classes (commands `/jobmanager`, config, criteria, events, JSON readers, rendering, tags) |
| `jobs` | `JobsManager` (core per-player job state machine) and `JobHelper` |
| `mixin.block` / `mixin.compat` / `mixin.entity` / `mixin.misc` / `mixin.player` | 18 mixins, several gated behind optional-mod checks (see below) |
| `network` | `JobsClientPacket` / `JobsServerPacket` custom payloads |
| `screen` | `JobScreen` + `JobTab` inventory tab widget |

### `net.rpgdifficulty` subpackages
| Package | Responsibility |
|---|---|
| `access` | `EntityAccess` / `ZombieEntityAccess` (mob-level NBT state), `ScreenAccess` (lets `RpgDifficultyConfigScreen` add the clock widget to the generic `Screen`) |
| `api` | `MobStrengthener` — the core static methods that scale a mob's attributes, XP drop, and loot, invoked from mixins |
| `config` | `RpgDifficultyConfig` (Cloth Config `@Config`), `RpgDifficultyConfigScreen` (factored out of the original `ModMenuApi` entrypoint so WandererZ's combined chooser can reuse it), `ConfigClock` (in-game-time widget) |
| `data` | `DifficultyLoader` — data-driven per-dimension difficulty overrides |
| `mixin.*` | 20 mixins across the root package, `access`, `client`, `compat`, and `entity` — see below |

### `draylar.tiered` subpackages
| Package | Responsibility |
|---|---|
| `api` | `ModifierUtils` — core tier-roll/reforge-odds math, including the Smithing-skill/Luck weighted-reroll bonus |
| `block` / `item` | Tiered-specific block/item classes |
| `config` | `TieredConfig` (Cloth Config `@Config`, including `wandererzReforgeModifier`) |
| `mixin.*` | ~15 mixins across the root package, `client`, and `compat` — see below |
| `network` | `TieredServerPacket` custom payload |
| `screen` | Reforging tab screen + widgets |
| `util` | `CommandInit` (`/tiered tier` / `/tiered untier`), `TieredItemTags`, `CustomEntityAttributes` |

### `net.partyaddon` subpackages
| Package | Responsibility |
|---|---|
| `access` | `GroupLeaderAccess` / `GroupManagerAccess` (per-player group state), `WorldMapAccess` (Xaero's World Map compat hook) |
| `config` | `PartyAddonConfig` (Cloth Config `@Config`) |
| `group` | `GroupManager` — core group/invite/membership state machine |
| `init` | Registration classes (`/party join`/`/party leave` commands, compat, config, events, rendering) |
| `mixin.compat` | `LevelExperienceOrbEntityMixin` (WandererZ XP-orb share hook), `GuiMapMixin`/`ControlsHandlerMixin` (Xaero's World Map), `LevelZServerPlayerEntityMixin` (name kept unchanged, see [PartyAddon Integration](Developer-PartyAddon-Integration)) |
| `mixin.misc` / `mixin.player` | `ExperienceOrbEntityMixin`, `PlayerEntityMixin`, `PlayerManagerMixin`, `ServerPlayerEntityMixin`, `ServerWorldMixin` |
| `network` | `PartyAddonClientPacket` / `PartyAddonServerPacket` custom payloads |
| `screen` | `PartyScreen`, `PartyTab` inventory tab widget |
| `util` | `NameHelper`, `GroupHelper` |

### `net.spoiledz` subpackages
| Package | Responsibility |
|---|---|
| `access` | `ServerWorldAccess` (season-tracking state hook) |
| `compat` | Optional compatibility; `compat.season` selects Fabric/Serene Seasons or disables timing |
| `config` | `SpoiledZConfig` (Cloth Config `@Config`) |
| `init` | Registration classes (config, food-eaten/food-properties event hooks via Capsaicin, model providers, tags) |
| `mixin.*` | ~20 mixins across the root package, `access`, `client`, and `compat` — see below |
| `util` | `SpoiledUtil` — core spoilage-time calculation and item-stack spoilage state helpers |

### `net.nutritionz` subpackages
| Package | Responsibility |
|---|---|
| `access` | `HungerManagerAccess` for five nutrient levels |
| `compat` | Isolated optional Dehydration event listener, avoiding hard classloading dependency |
| `config` / `init` | Config, loader, food-event, and built-in compatibility-pack registration |
| `data` | `NutritionLoader` and `NutritionEffects`; item tuples and high/low attribute/status-effect definitions |
| `mixin` / `mixin.client` | Hunger persistence/depletion/effects, inventory button, Shift-hover food tooltips |
| `network` | `NutritionServerPacket` and `NutritionClientPacket`; server-authoritative snapshots and separate client caches |
| `screen` | `NutritionScreen`; its inventory entry icon is injected by `InventoryScreenMixin` |

## Mixin configuration files

Seven Mixin config JSONs are declared in `fabric.mod.json`'s `"mixins"` array:

- `wandererz.mixins.json` — package `net.wandererz.mixin`, plugin `net.wandererz.mixin.WandererzMixinPlugin`
- `jobsaddon.mixins.json` — package `net.jobsaddon.mixin`, plugin `net.jobsaddon.mixin.compat.JobsAddonMixinPlugin`
- `rpgdifficulty.mixins.json` — package `net.rpgdifficulty.mixin`, plugin `net.rpgdifficulty.mixin.compat.RpgDifficultyMixinPlugin`
- `tiered.mixins.json` — package `draylar.tiered.mixin`, plugin `draylar.tiered.mixin.compat.TieredMixinPlugin`
- `partyaddon.mixins.json` — package `net.partyaddon.mixin`, plugin `net.partyaddon.mixin.PartyAddonMixinPlugin`
- `spoiledz.mixins.json` — package `net.spoiledz.mixin`, plugin `net.spoiledz.mixin.SpoiledzMixinPlugin`
- `nutritionz.mixins.json` — package `net.nutritionz.mixin`; no plugin, runtime enable guards in hooks

Mixin plugins implement `IMixinConfigPlugin.shouldApplyMixin(...)` to skip optional-mod targets.
JobsAddon has the following checks; `CookingPotResultSlotMixin` is present in source but is not
registered in the mixin JSON:

| Mixin | Only applied if loaded |
|---|---|
| `TomatoBushCropBlockMixin`, `CookingPotResultSlotMixin` | `farmersdelight` |
| `BlockWrapperMixin` | `fallingtree` |
| `ScytheItemMixin`, `MacheteItemMixin` | `harvest_scythes` |

For RpgDifficulty, two mixins are gated:

| Mixin | Only applied if loaded |
|---|---|
| `compat.ChangeAttributeMixin` | `wandererz` — **always true post-merge**, see [RpgDifficulty Integration](Developer-RpgDifficulty-Integration) |
| `compat.PlayerExCompatMixin` | `playerex` |

For Tiered, two mixins are gated:

| Mixin | Only applied if loaded |
|---|---|
| `mixin.compat.SkillInfoScreenMixin` | `wandererz` — **always true post-merge**, see [Tiered Integration](Developer-Tiered-Integration) |
| `mixin.compat.ModAnvilScreenMixin` | `easyanvils` |

For PartyAddon, the compatibility checks are:

| Mixin | Only applied if loaded |
|---|---|
| `mixin.compat.LevelExperienceOrbEntityMixin`, `mixin.compat.LevelZServerPlayerEntityMixin` | `wandererz` — **always true post-merge**, see [PartyAddon Integration](Developer-PartyAddon-Integration) |
| `mixin.compat.GuiMapMixin`, `mixin.compat.ControlsHandlerMixin` | `xaeroworldmap` |

For SpoiledZ, several mixins are gated:

| Mixin | Only applied if loaded |
|---|---|
| `mixin.compat.SkilletItemMixin`, `SkilletBlockEntityMixin`, `CuttingBoardBlockEntityMixin`, `StoveBlockEntityMixin`, `CookingPotBlockEntityMixin` | `farmersdelight` |
| `mixin.compat.JuicerBlockEntityMixin` | `expandeddelight` |
| `mixin.compat.CookingPotEntityMixin`, `ApplePressBlockEntityMixin`, `WoodFiredOvenBlockEntityMixin` | `vinery` |

The remaining mixins do not need those optional-mod checks. Registration toggles do not unload a
package or remove its interfaces from vanilla objects: feature hooks and initialization provide the
runtime behavior guards.

## Resource namespaces

Resource/data pack namespaces are **independent of the Fabric mod id** — they key off the `assets/<namespace>` / `data/<namespace>` folder name, not the owning mod. So `assets/jobsaddon/*`, `data/jobsaddon/*`, `assets/rpgdifficulty/*`, `assets/partyaddon/*`, and `assets/spoiledz/*`/`data/spoiledz/*` continue to work unmodified inside the `wandererz`-id jar; nothing needed renaming here. Lang files merge globally by key across every `assets/*/lang/<locale>.json`. RpgDifficulty's `data/c/tags/entity_types/bosses.json` uses Fabric's shared common-tag convention (`c` namespace, not `rpgdifficulty`) with `"replace": false`, so it merges additively with any other mod/datapack contributing to the same tag. PartyAddon ships no `data/` folder at all — it has no datapack-configurable content. SpoiledZ is the first merged addon to ship **vanilla resource overrides** directly under `assets/minecraft/*` (a cake blockstate + 41 item-model predicate overrides adding "spoiled" variants) rather than only its own namespace — verified to have zero collision with any prior merge's resources before copying.

The jar also bundles `resourcepacks/*_compat/` — eight small built-in resource packs (bakery, betterend, betternether, candlelight, earlystage, snuffles, supplementaries, vinery) that add job-restriction tag data for those mods' blocks/items when detected at runtime.

Nutrition additionally retains `assets/nutritionz`, `data/nutritionz/nutrition`, and
`data/nutritionz/nutrition_manager`, plus **55** optional `resourcepacks/*_nutrition_compat` directories.
Their registered pack IDs use `wandererz`, not `nutritionz`. Per-system complete examples and their
exact paths are in [Datapack Creation](Developer-Datapack-Creation).

## Entrypoints (`fabric.mod.json`)

```json
{
  "entrypoints": {
    "main": ["net.wandererz.WandererzMain", "net.jobsaddon.JobsAddonMain", "net.rpgdifficulty.RpgDifficultyMain", "draylar.tiered.Tiered", "net.partyaddon.PartyAddonMain", "net.spoiledz.SpoiledZMain", "net.nutritionz.NutritionMain"],
    "client": ["net.wandererz.WandererzClient", "net.jobsaddon.JobsAddonClient", "net.rpgdifficulty.RpgDifficultyClient", "draylar.tiered.TieredClient", "net.partyaddon.PartyAddonClient", "net.spoiledz.SpoiledZClient", "net.nutritionz.NutritionClient"],
    "modmenu": ["net.wandererz.config.ModMenuIntegration"]
  }
}
```

This is the gameplay/Mod Menu portion of the manifest, not a complete replacement for
`fabric.mod.json`. Fabric invokes every listed `main`/`client` entrypoint; Mod Menu exposes one
config factory per mod ID. The combined chooser now has **seven system buttons plus Done**.
All generated configs use `config/WandererZ/`; `ConfigMigration` moves matching legacy files when safe.
RPG Difficulty uses Gson `.json`; the other six configs use Jankson `.json5`.

The core config has six restart-required integration toggles. Nutrition registers its config before
checking its toggle, preserving chooser access when disabled; it skips food hooks/loaders/network
registration when disabled.

## Bundled vs. required-separate dependencies

Tiered introduced the jar's first example of both patterns side by side, and SpoiledZ added a third dependency category on top:

- **Bundled nested jars via Loom `include(...)`**: Reach Entity Attributes and Capsaicin; no separate download.
- **Required separately**: Fabric API, Cloth Config, LibZ, and AutoTag.
- **Optional season providers**: Fabric Seasons, or Serene Seasons with GlitchCore. Fabric Seasons wins
  if both are present; without either, spoilage timing is disabled with a warning.
- **Other optional integrations**: Dehydration for non-food drink nutrition, and mod-specific mixins/
  data packs. Dehydration classes are isolated so nutrition works without that mod.

Nutrition's server maps must not be reused as client display caches: an integrated server shares a JVM.
Separate caches and server-authoritative snapshots prevent client packets from mutating gameplay state.
Capsaicin supplies a single food/cake-consumption path shared with spoilage.

## One important runtime detail: `FabricLoader.getModContainer(id)`

Unlike resource namespaces, `FabricLoader.getModContainer(id)` **is** id-sensitive — it only resolves real registered Fabric mod ids. `net.jobsaddon.init.EventInit` uses this to register the 8 built-in compat resource packs via `ResourceManagerHelper.registerBuiltinResourcePack(...)`. Because the merged mod's id is `wandererz` (not `jobsaddon`), all 8 call sites use `FabricLoader.getInstance().getModContainer("wandererz")` — using the old `"jobsaddon"` id here would throw `NoSuchElementException` via `.orElseThrow()`. RpgDifficulty's source has no equivalent `getModContainer` calls, so no analogous fix was needed there.

Nutrition applies the same rule to all 55 built-in packs: use the real owning `wandererz` container while
retaining original data namespaces. See [NutritionZ Integration](Developer-NutritionZ-Integration).
