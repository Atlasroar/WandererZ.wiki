# FAQ

**Do I need separate JobsAddon, RPG Difficulty, Tiered, PartyAddon, SpoiledZ, or NutritionZ jars?**
No. Their gameplay systems are already merged into WandererZ. Remove standalone duplicates; in
particular, v2.7.0 explicitly rejects standalone NutritionZ. Required external libraries are listed in
[Getting Started](Player-Getting-Started).

**Will old JobsAddon save data still work?**
Job state retains its existing per-player NBT format. Nutrition also reads the upstream five nutrient
keys, including the older float-valued fat/vitamin/mineral saves. Missing nutrition values start neutral,
not empty.

**Where did my config files move?**
Since v2.6.0, they live under `config/WandererZ/`. Matching legacy top-level files migrate when the
destination does not already exist. Nutrition adds `nutritionz.json5`; RPG Difficulty uses `.json`,
while the other system configs use `.json5`. See [Configuration](Player-Configuration).

**Why is there only one Mod Menu entry?**
WandererZ is one Fabric mod id. Its entry opens seven separate system config screens.

**Can I disable one merged system?**
Use the main config's Integrations category and restart. Nutrition uses `enableNutritionZ`.
See [Configuration](Player-Configuration#integration-toggles).

**Do I need a seasons mod for nutrition?**
No. A season provider is only needed for food spoilage timing. Without one, spoilage timing is disabled
with a warning, while nutrition still works.

**Why am I getting bonuses at low nutrition?**
The shipped upstream NutritionZ data gives some identical attribute bonuses in both ranges. This is
data-driven, not an automatic penalty calculation. See the [default effect table](Player-NutritionZ#thresholds-and-effects)
and [effect templates](Developer-Datapack-Creation#6-nutrition-datapacks).

**Can a datapack change party size or XP sharing?**
No. Party has no datapack loader or party-specific advancement criterion. Use its config/API instead;
see [Party integration](Developer-PartyAddon-Integration#configuration-template-not-a-datapack).

**Where are the datapack examples?**
The [developer template index](Developer-Datapack-Creation#template-index) links to complete examples
for every supported system, with exact paths and override rules.

**Where do I report bugs or suggest features?**
Use the [GitHub issue templates](https://github.com/Atlasroar/WandererZ/issues/new/choose).
For internals and APIs, start at the [Developer Guide](Developer-Guide).
