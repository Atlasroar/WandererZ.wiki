# Developer Guide

This track documents WandererZ's internals: package layout, the public access-interface APIs used for cross-package/cross-mod communication, the mixin inventory, and the reasoning/methodology behind the v1.5.0 JobsAddon merge, v1.6.0 RpgDifficulty merge, v2.1.0 Tiered merge, v2.2.0 PartyAddon merge, and v2.3.0 SpoiledZ merge.

| Page | Contents |
|---|---|
| [Architecture & Internal Jar Breakdown](Developer-Architecture) | Package tree, mixin configs, what's in the jar and why |
| [API Usage](Developer-API-Usage) | Code snippets for `PlayerSyncAccess`, `JobsManagerAccess`, `PlayerAccess`, criteria, networking |
| [JobsAddon Integration (Methodology)](Developer-JobsAddon-Integration) | Why/how the Jobs merge was done, decision log, links to PRs |
| [RpgDifficulty Integration (Methodology)](Developer-RpgDifficulty-Integration) | Why/how the RPG Difficulty merge was done, decision log, link to PR |
| [Tiered Integration (Methodology)](Developer-Tiered-Integration) | Why/how the Tiered merge was done, decision log, link to PR |
| [PartyAddon Integration (Methodology)](Developer-PartyAddon-Integration) | Why/how the Party merge was done, decision log, link to PR |
| [SpoiledZ Integration (Methodology)](Developer-SpoiledZ-Integration) | Why/how the Food Spoilage merge was done, decision log, link to PR |
| [Datapack Creation](Developer-Datapack-Creation) | Per-mod datapack folders, settings, and JSON examples for WandererZ core, Jobs, RPG Difficulty, Tiered, and Food Spoilage |
| [Build & Release Process](Developer-Build-And-Release) | Gradle/Loom setup, versioning policy, CI/release workflow |

All code referenced here lives in [`src/main/java`](https://github.com/Atlasroar/LevelZ/tree/1.20/src/main/java) on the `1.20` branch.
