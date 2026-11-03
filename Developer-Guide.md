# Developer Guide

This track documents WandererZ v2.7.0: package layout, public access interfaces, mixins, and the
JobsAddon, RPG Difficulty, Tiered, PartyAddon, SpoiledZ, and NutritionZ integrations.

**Making a modpack? Start with the [datapack template index](Developer-Datapack-Creation#template-index).**
It includes complete JSON files and exact paths for all seven core restriction categories, all eight jobs,
advancements, dimension difficulty, equipment modifiers/reforging, spoilage tags, and nutrition.
The relevant integration pages also contain focused copy-ready examples. Party is config/API-driven,
not datapack-driven; its page explains the supported alternative.

| Page | Contents |
|---|---|
| [Architecture & Internal Jar Breakdown](Developer-Architecture) | Package tree, mixin configs, what's in the jar and why |
| [API Usage](Developer-API-Usage) | Code snippets for `PlayerSyncAccess`, `JobsManagerAccess`, `PlayerAccess`, criteria, networking |
| [JobsAddon Integration (Methodology)](Developer-JobsAddon-Integration) | Why/how the Jobs merge was done, decision log, links to PRs |
| [RpgDifficulty Integration (Methodology)](Developer-RpgDifficulty-Integration) | Why/how the RPG Difficulty merge was done, decision log, link to PR |
| [Tiered Integration (Methodology)](Developer-Tiered-Integration) | Why/how the Tiered merge was done, decision log, link to PR |
| [PartyAddon Integration (Methodology)](Developer-PartyAddon-Integration) | Why/how the Party merge was done, decision log, link to PR |
| [SpoiledZ Integration (Methodology)](Developer-SpoiledZ-Integration) | Why/how the Food Spoilage merge was done, decision log, link to PR |
| [NutritionZ Integration and Templates](Developer-NutritionZ-Integration) | v2.7.0 food events, persistence, client/server sync, nutrient/effect templates, licensing |
| [Datapack Creation](Developer-Datapack-Creation) | Ready-to-copy pack metadata and per-system JSON templates, override rules, reload guidance, troubleshooting |
| [Build & Release Process](Developer-Build-And-Release) | Gradle/Loom setup, versioning policy, CI/release workflow |

All code referenced here lives in [`src/main/java`](https://github.com/Atlasroar/WandererZ/tree/1.20/src/main/java) on the `1.20` branch.
