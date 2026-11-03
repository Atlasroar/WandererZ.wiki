# Build & Release Process

## Toolchain

- **JDK 17** is the project's validated local/CI toolchain; Java compilation targets release 17.
- **Gradle 8.8** via the wrapper (`./gradlew`) with [Fabric Loom](https://github.com/FabricMC/fabric-loom) `1.7.x` (bumped from Gradle 8.1.1 / Loom 1.3 in v1.6.0 — the RpgDifficulty merge pulled in dependency jars built with a newer mixin-config `remap` format that Loom 1.3 cannot parse; see [RpgDifficulty Integration](Developer-RpgDifficulty-Integration))
- Minecraft `1.20.1`, Yarn mappings `1.20.1+build.10`

Set `JAVA_HOME` to JDK 17 for reproducible project builds. This is project toolchain guidance, not a
claim that Gradle 8.8 itself cannot run on Java 21.

## Common commands

```powershell
.\gradlew.bat compileJava
.\gradlew.bat build
.\gradlew.bat runGameTest
.\gradlew.bat runClient
.\gradlew.bat runServer
```

On Linux/macOS, use `./gradlew` with the same task names.
Build output is `build/libs/wandererz-<mod_version>.jar` and
`wandererz-<mod_version>-sources.jar`; the v2.7.0 playable jar is `wandererz-2.7.0.jar`.
`build` and `runGameTest` are separate commands: do not assume the former starts the server game tests.

The `src/gametest` source set supplies seven Nutrition integration tests: save/default compatibility,
single-counted foods, cake, effect transitions/reloads/creative cleanup, disabled behavior,
exhaustion depletion, and repeated datapack overrides. It is not part of the production mod.

## Versioning (SemVer)

`gradle.properties`'s `mod_version` follows [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`.

- **MAJOR** — breaking save-data, config, or public-API changes
- **MINOR** — new backward-compatible functionality (e.g. the v1.5.0 JobsAddon integration, the v1.6.0 RpgDifficulty integration — new features, no breaking changes)
- **PATCH** — backward-compatible bug fixes

Other relevant properties in `gradle.properties`: `minecraft_version`, `yarn_mappings`, `loader_version`, `fabric_version`, `cloth_config_version`.

## CI (`.github/workflows`)

- **`build.yml`** — runs on every push/PR on `ubuntu-24.04` and `windows-latest` with Java 17.
  Each job runs `build`, then `runGameTest`; the Linux Java 17 job uploads `build/libs/` using
  `actions/upload-artifact@v4`.
- **`publish.yml`** — manual (`workflow_dispatch`) release pipeline: builds, reads `mod_version`/`minecraft_version` from `gradle.properties`, publishes to Modrinth + CurseForge via [mc-publish](https://github.com/Kir-Antipov/mc-publish) using `CHANGELOG.md` as the changelog body, then posts a Discord webhook announcement.

## Release checklist

1. Bump `mod_version` in `gradle.properties` (following SemVer above).
2. Update `CHANGELOG.md` with Added / Fixed / Changed sections (read by `publish.yml`).
3. Merge the reviewed PR into `1.20` and wait for the merge-commit build and game-test checks.
4. Download the matching successful CI artifacts. Tag that exact commit as `vX.Y.Z` and publish a
   GitHub release with the binary jar; attach sources separately if desired. Verify the tag, version,
   attachment upload, and checksums.
5. If separately requested, dispatch `publish.yml` for Modrinth/CurseForge and Discord. A GitHub tag
   or release **does not automatically dispatch** this workflow.

The published [v2.7.0 GitHub release](https://github.com/Atlasroar/WandererZ/releases/tag/v2.7.0)
uses the successful CI-built jar from the merge of [#14](https://github.com/Atlasroar/WandererZ/pull/14).
GitHub publication alone does not mean the external publishing workflow has run.

## Shipping datapack documentation

Use [the scaffold and complete templates](Developer-Datapack-Creation#template-index) for release-specific
pack changes. Keep `pack_format: 15` for Minecraft 1.20.1, verify item/attribute IDs against the current
loaders, and distinguish server `data` files from client `assets` files. Each developer integration page
contains a focused template; Party explicitly supplies a config template because it has no datapack loader.
