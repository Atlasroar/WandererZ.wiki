# FAQ

**Do I still need to download JobsAddon separately?**
No. As of WandererZ v1.5.0, Jobs is built into the WandererZ jar. Remove any standalone JobsAddon jar to avoid duplicate-mod-id conflicts.

**Will my old JobsAddon world/save data still work?**
Yes. Job data is stored per-player (NBT) the same way it always was; the integration only changed how the mod is packaged, not the data format.

**Why is there only one entry in Mod Menu now?**
Mod Menu can only show one config screen per mod id. Since Jobs is now part of the `wandererz` mod, opening **WandererZ** in Mod Menu shows a small chooser between the WandererZ config and the Jobs config. See [Configuration](Player-Configuration).

**I'm missing some job-related visuals/items from another mod — what do I do?**
Check [Compatibility](Player-Compatibility) for the list of mods WandererZ/Jobs detects automatically. If your mod isn't listed, please open a [bug report or feature request](https://github.com/Atlasroar/LevelZ/issues/new/choose).

**Where do I report bugs or suggest features?**
Use the issue templates on GitHub: [Bug report](https://github.com/Atlasroar/LevelZ/issues/new?template=bug_report.yml) or [Feature request](https://github.com/Atlasroar/LevelZ/issues/new?template=feature_request.yml).

**I'm a developer — where do I find the API/internals docs?**
Start at the [Developer Guide](Developer-Guide).
