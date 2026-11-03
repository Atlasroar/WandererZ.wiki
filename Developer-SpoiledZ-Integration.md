# SpoiledZ Integration — Methodology

This page documents *why* and *how* [Globox1997/SpoiledZ](https://github.com/Globox1997/SpoiledZ/tree/1.20) was merged directly into WandererZ in v2.3.0, following the same playbook as the [JobsAddon](Developer-JobsAddon-Integration), [RpgDifficulty](Developer-RpgDifficulty-Integration), [Tiered](Developer-Tiered-Integration), and [PartyAddon](Developer-PartyAddon-Integration) merges.

**Current state (v2.7.0):** The methodology below describes v2.3.0, not today's dependency rules.
Serene Seasons support shipped in **v2.4.0**; either season provider is optional at startup, with
spoilage timing disabled when neither is available. v2.5.0 replaced chance-based eating effects and
added rotten-flesh conversion. Config now lives at `config/WandererZ/spoiledz.json5`.
v2.7.0 adds Nutrition alongside spoilage, sharing the bundled Capsaicin library.

## Datapack templates

Start with the [pack scaffold](Developer-Datapack-Creation#pack-scaffold-and-installation).
File: `data\spoiledz\tags\items\spoiling_items.json`

```json
{
  "replace": false,
  "values": [
    {"id": "modid:perishable_ingredient", "required": false}
  ]
}
```

Replace the placeholder ID with a real non-food ingredient. Edible items already spoil automatically
unless exempt; the optional-entry form is safe when the supplying mod is absent.

File: `data\spoiledz\tags\items\non_spoiling_items.json`

```json
{
  "replace": false,
  "values": [
    "minecraft:bread",
    {"id": "modid:preserved_food", "required": false}
  ]
}
```

This makes bread and the optional preserved food shelf-stable. The exemption tag takes precedence.
`replace: false` preserves built-in/other-pack tag entries. Season timing and eating effects are not
configured by these tags; see [all spoilage template notes](Developer-Datapack-Creation#5-food-spoilage-datapacks).
Nutrient values are a separate [Nutrition format](Developer-Datapack-Creation#6-nutrition-datapacks).

## Why this merge was different

Unlike the LevelZ-specific coupling in Tiered and PartyAddon, SpoiledZ is a
**general-purpose food-spoilage mod** by the same author with **zero
LevelZ/WandererZ references anywhere in its source tree** (confirmed via a full-repo grep for
`levelz`/`LevelZ` — zero matches). This made the merge mechanically simpler (no compat-point rewriting
needed at all) but introduced new dependency-management considerations instead.

Both mods also:

- target the same Minecraft version (1.20.1) and Yarn mappings
- use a fully disjoint Java package (`net.spoiledz.*`) and resource namespace (`assets/spoiledz`,
  `data/spoiledz`), a clean sibling to the other four merged packages
- SpoiledZ additionally ships **vanilla resource overrides** under `assets/minecraft/*` (a cake blockstate
  + 41 item-model predicate overrides adding "spoiled" variants) — the first merged addon to touch the
  `minecraft` namespace directly, verified to have zero collision with any prior merge's resources

## Step-by-step methodology

1. **Inventory the tree.** Cloned SpoiledZ's `1.20` branch (36 Java files: entrypoints, config, mixins,
   compat). Grepped for `levelz` — zero matches, confirming no compat rewrite was needed.
2. **Map the dependency graph.** Three categories, same as Tiered's AutoTag/Reach Entity Attributes
   precedent but with a third flavor added:
   - **Required, separately-installed:** [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) — used
     unconditionally (no `isModLoaded` guard) in `SpoiledUtil` and `ServerWorldMixin` for season-based
     spoilage timing. Declared only in `fabric.mod.json`'s `depends` (`"seasons": "*"`), not bundled —
     matching upstream SpoiledZ's own `modCompileOnly modRuntimeOnly` (not `include`) Gradle declaration.
   - **Bundled (shaded into the jar):** [Capsaicin](https://github.com/Siphalor/capsaicin) — the
     food-eaten/food-properties-modification event library `EventInit` hooks into. Shipped inside the final
     jar via Loom's `include()`, same pattern as Tiered's Reach Entity Attributes. Required adding the
     `maven.siphalor.de` Maven repository (Capsaicin's Maven group `de.siphalor` isn't on Maven Central or
     the Fabric/Modrinth maven).
   - **Optional soft-compat (gated by `FabricLoader.isModLoaded(...)` in `SpoiledzMixinPlugin`):**
     Farmer's Delight (already present in WandererZ's own `build.gradle` at a matching version — no change
     needed), Expanded Delight, and Vinery (both newly added as `modCompileOnly`).
3. **Copy source wholesale**, keeping `net.spoiledz` as the package name — no renames needed since there
   was no LevelZ coupling to rewrite.
4. **Extract the Mod Menu screen.** Same single-entrypoint-per-id constraint as every previous merge.
   SpoiledZ's standalone `config/ModMenuIntegration.java` was deleted, and WandererZ's combined chooser
   screen gained a sixth button that opens `AutoConfig.getConfigScreen(SpoiledZConfig.class, this)`.
5. **Merge the manifest.** `fabric.mod.json`: appended SpoiledZ's `main`/`client` entrypoints, registered
   `spoiledz.mixins.json` alongside the existing four mixin configs, added `"seasons": "*"` to `depends`.
   Dropped the stray `"suggests": {"another-mod": "*"}` entry — a leftover from the unmodified
   fabric-example-mod template upstream SpoiledZ was scaffolded from (its `contact.sources` field even
   still points at the FabricMC example-mod repo) — rather than propagate a meaningless entry.
6. **Copy resources, verifying no collisions.** Checked the main repo had zero pre-existing
   `assets/minecraft/*` content before copying SpoiledZ's cake blockstate + 41 item-model overrides —
   confirmed safe, since no prior merge had ever touched the vanilla namespace.
7. **Add Gradle dependencies.** Added the `maven.siphalor.de` repository, Fabric Seasons as
   `modCompileOnly modRuntimeOnly` (not bundled), Capsaicin as bundled `modImplementation(include(...))`,
   and Expanded Delight + Vinery as optional `modCompileOnly` soft-compat.
8. **Validate.** `gradlew build` on JDK 17 succeeded, producing `wandererz-2.3.0.jar`. Verified the jar
   contains the expected `net/spoiledz/**` classes (34), the merged `fabric.mod.json` (entrypoints +
   `seasons` depend entry present), and `META-INF/jars/capsaicin-1.20-*.jar` bundled alongside the
   pre-existing Reach Entity Attributes bundle.
9. **Version bump.** `mod_version` went from `2.2.0` → `2.3.0` — a **MINOR** semver bump (additive
   functionality, no breaking changes).

## Things deliberately *not* changed

- `compat/AppleSkinPlugin.java` is fully commented-out dead code in upstream SpoiledZ (not wired to any
  entrypoint) — copied as-is for fidelity with upstream rather than deleted, since it compiles fine and
  matches the "copy wholesale" pattern used for other merged addons' similarly-inert code.
- Farmer's Delight's existing `build.gradle` dependency — SpoiledZ uses the same version (`1.4.3`) WandererZ
  already depended on from the JobsAddon merge, so no version bump was needed.
- Non-English SpoiledZ lang files — copied as-is; there was no WandererZ/LevelZ brand string to rebrand
  since SpoiledZ never referenced LevelZ in the first place.

## Serene Seasons compatibility (shipped in v2.4.0)

A later PR added [Serene Seasons](https://github.com/Glitchfiend/SereneSeasons/tree/1.20.1) as an
*alternative* season provider for Food Spoilage, alongside Fabric Seasons. This is merged and released,
not an outstanding PR. It replaced the original hard dependency with provider selection. Key points:

- A `net.spoiledz.compat.season.SeasonProvider` interface abstracts "what season is it / how long is a
  season" away from any specific mod. `SeasonProviderInit` picks `FabricSeasonsProvider` or
  `SereneSeasonsProvider` at startup based on `FabricLoader.isModLoaded(...)` (Fabric Seasons preferred if
  both are present), or disables spoilage timing (logging a warning) if neither is installed.
- `SereneSeasonsProvider` calls Serene Seasons' `SeasonHelper`/`ISeasonState` API entirely via **reflection**
  rather than a compile-time dependency: Serene Seasons' Fabric artifact is compiled against Mojang's
  official mappings (not Yarn intermediary), so its public API types (e.g. `Level`) don't resolve in this
  Yarn-mapped project at compile time. Reflection sidesteps that since it resolves against actual runtime
  classes, which are identical regardless of which mapping set named them at compile time.
  `FabricSeasonsProvider` still calls Fabric Seasons directly, since that mod is a normal Yarn-mapped Fabric
  artifact.
- `fabric.mod.json`'s `"seasons": "*"` moved from `depends` to `suggests`, with `sereneseasons` and its
  required `glitchcore` library added alongside it — none of the three are hard requirements anymore.
- Serene Seasons' GlitchCore dependency (Glitchfiend's cross-loader abstraction library) is published on
  Modrinth as `maven.modrinth:glitchcore`, so it's declared the same way as Serene Seasons itself
  (`modRuntimeOnly`, not `modCompileOnly`, for the same mapping-mismatch reason above).

## Risk register (resolved)

| Risk | Resolution |
|---|---|
| Mod Menu only showing one config per button slot | Added a sixth button to the existing combined chooser `Screen` |
| `assets/minecraft/*` overrides silently clobbering another mod's vanilla resource customization | Verified zero pre-existing content at that path across all prior merges before copying |
| Capsaicin's Maven group (`de.siphalor`) not resolving | Added the `maven.siphalor.de` repository to `build.gradle` |
| Original hard Fabric Seasons dependency | Initially declared in `depends`; since v2.4.0 provider selection supports Fabric/Serene Seasons and disables timing if neither is installed |
| Stray template leftover (`"another-mod"` suggests entry) propagating into the merged manifest | Dropped during the merge rather than carried forward |
| Hidden package/mixin-target/resource collisions | Verified none exist via full file-tree review before copying — `net.spoiledz` is fully disjoint from all other merged packages |
