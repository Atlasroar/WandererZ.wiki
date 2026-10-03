# Architecture & Internal Jar Breakdown

LevelZ v1.5.0+ ships as a single jar (`levelz-<version>+<mc>.jar`) under Fabric mod id **`levelz`**, but internally it is composed of two previously-separate codebases that still live in their own Java packages and resource namespaces. This page documents how the jar is actually laid out.

## Top-level package split

```
net.levelz.*      – the original LevelZ mod (player levels, skills, stats)
net.jobsaddon.*   – the former JobsAddon mod (job system), merged in v1.5.0
```

These are **fully disjoint namespaces** — including several intentionally-duplicated class *names* (`ConfigInit`, `EventInit`, `RenderInit`, `TagInit`, `CriteriaInit`, `CommandInit`, `JsonReaderInit` exist once under each package). This is legal in Java and was a deliberate choice during the merge: each mod's own init classes stay self-contained rather than being combined into one, which kept the merge mechanical/low-risk (see [JobsAddon Integration](Developer-JobsAddon-Integration)).

### `net.levelz` subpackages
| Package | Responsibility |
|---|---|
| `access` | Mixin-implemented interfaces exposed as a public API (`PlayerSyncAccess`, `PlayerStatsManagerAccess`, `PlayerListAccess`, `PlayerBreakBlockAccess`, `PlayerDropAccess`, `MobEntityAccess`) |
| `compat` | REI/EMI recipe plugin integration |
| `config` | `LevelzConfig` (Cloth Config `@Config`) + the combined `ModMenuIntegration` |
| `criteria` | Custom advancement criteria/predicates for skill-based advancements |
| `data` | `LevelLoader`/`LevelLists` — data-driven XP tables |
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

## Mixin configuration files

Two separate Mixin config JSONs ship in the jar and are both declared in `fabric.mod.json`'s `"mixins"` array:

- `levelz.mixins.json` — package `net.levelz.mixin`, plugin `net.levelz.mixin.LevelzMixinPlugin`
- `jobsaddon.mixins.json` — package `net.jobsaddon.mixin`, plugin `net.jobsaddon.mixin.compat.JobsAddonMixinPlugin`

Both plugins implement `IMixinConfigPlugin.shouldApplyMixin(...)` to conditionally skip mixins targeting classes from mods that may not be installed. For JobsAddon, four mixins are gated this way:

| Mixin | Only applied if loaded |
|---|---|
| `TomatoBushCropBlockMixin`, `CookingPotResultSlotMixin` | `farmersdelight` |
| `BlockWrapperMixin` | `fallingtree` |
| `ScytheItemMixin`, `MacheteItemMixin` | `harvest_scythes` |

All other Jobs mixins (`PlayerManagerMixin`, `PlayerEntityMixin`, `ServerPlayerEntityMixin`, `FishingBobberEntityMixin`, the screen-handler mixins, `BlockMixin`, `TntBlockMixin`, `SweetBerryBushBlockMixin`, `ComposterBlockMixin`) always apply.

## Resource namespaces

Resource/data pack namespaces are **independent of the Fabric mod id** — they key off the `assets/<namespace>` / `data/<namespace>` folder name, not the owning mod. So `assets/jobsaddon/*` and `data/jobsaddon/*` continue to work unmodified inside the `levelz`-id jar; nothing needed renaming here. Lang files merge globally by key across every `assets/*/lang/<locale>.json`, so `assets/jobsaddon/lang/*.json` and `assets/levelz/lang/*.json` both just work.

The jar also bundles `resourcepacks/*_compat/` — eight small built-in resource packs (bakery, betterend, betternether, candlelight, earlystage, snuffles, supplementaries, vinery) that add job-restriction tag data for those mods' blocks/items when detected at runtime.

## Entrypoints (`fabric.mod.json`)

```json
"entrypoints": {
  "main":   ["net.levelz.LevelzMain", "net.jobsaddon.JobsAddonMain"],
  "client": ["net.levelz.LevelzClient", "net.jobsaddon.JobsAddonClient"],
  "modmenu": ["net.levelz.config.ModMenuIntegration"]
}
```

`main`/`client` are **additive arrays** — Fabric Loader calls `onInitialize()`/`onInitializeClient()` on every listed class, so JobsAddon's entrypoints were simply appended without touching its initializer logic. `modmenu` is **not** additive (Mod Menu keys its config-screen map by mod id, one slot per id), which is why only one combined class is registered there — see [JobsAddon Integration](Developer-JobsAddon-Integration) for the reasoning.

## One important runtime detail: `FabricLoader.getModContainer(id)`

Unlike resource namespaces, `FabricLoader.getModContainer(id)` **is** id-sensitive — it only resolves real registered Fabric mod ids. `net.jobsaddon.init.EventInit` uses this to register the 8 built-in compat resource packs via `ResourceManagerHelper.registerBuiltinResourcePack(...)`. Because the merged mod's id is `levelz` (not `jobsaddon`), all 8 call sites use `FabricLoader.getInstance().getModContainer("levelz")` — using the old `"jobsaddon"` id here would throw `NoSuchElementException` via `.orElseThrow()`.
