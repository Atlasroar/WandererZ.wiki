# Datapack Creation

This reference targets **WandererZ v2.7.0 / Minecraft 1.20.1**. The seven integrated codebases retain
their original data namespaces. Core restrictions, job XP, dimension difficulty, Tiered modifiers,
spoilage tags, and nutrition can be changed through server datapacks. Party uses config/API controls,
not a datapack loader. Global skill bonuses and other system settings still live in
[config files](Player-Configuration).

Every `json` block below is a complete JSON document. Save it at the path immediately above it;
paths are relative to the pack root unless explicitly marked as configuration or a resource pack.
Templates are alternatives, not a requirement to install every example together.

## Template index

| System | Templates |
|---|---|
| Pack setup | [Metadata, installation, overrides, and reloading](#pack-scaffold-and-installation) |
| Core progression | [Seven restriction folders, custom targets, enchanting tiers, advancements](#1-wandererz-core-datapacks) |
| Jobs | [All eight jobs, tags, restricted recipes, job advancements](#2-jobs-datapacks) |
| RPG Difficulty | [Dimension overrides and boss tag](#3-rpg-difficulty-datapacks) |
| Tiered | [Attribute modifiers, verifiers/NBT, reforging, tags, client tooltip resources](#4-tiered-datapacks) |
| Food Spoilage | [Spoiling/exemption tags and optional mod entries](#5-food-spoilage-datapacks) |
| Nutrition | [Food values, high/low effects, and clearing effects](#6-nutrition-datapacks) |
| Party | [Config-only template; no invented datapack format](#7-party-configuration-not-a-datapack) |

## Pack scaffold and installation

Create a folder such as `wandererz_custom` containing `pack.mcmeta` and a `data` folder. For example:

```text
wandererz_custom\
  pack.mcmeta
  data\
    wandererz_custom\
      nutrition\
        custom_foods.json
```

File: `pack.mcmeta`

```json
{
  "pack": {
    "pack_format": 15,
    "description": "WandererZ 2.7.0 server customizations"
  }
}
```

Put the folder, or a ZIP with `pack.mcmeta` at its root, inside the world's `datapacks` directory
(`saves\<world>\datapacks` in singleplayer). Run `/reload` with operator permission, check
`/datapack list enabled`, and inspect the server log for invalid IDs/fields. The associated integration
must be enabled at startup. Custom item/block/entity IDs must exist in the installed mod set.

For any loader, a higher-priority pack wins when it supplies **the same namespace and resource path**.
To change an existing file, copy its exact path from
[the built-in data](https://github.com/Atlasroar/WandererZ/tree/1.20/src/main/resources/data).
For additions, choose a new filename; do not assume two differently named files combine identically
across every system. Standard tags merge unless `"replace": true`; other loaders have their own rules
described below. Avoid competing definitions of the same target in multiple different files.

`/reload` is the first step, but older Jobs/reforge collections can retain removed entries. Restart
after removing definitions if stale behavior persists. Nutrition explicitly clears/rebuilds its maps,
resends food values, and removes stale attribute modifiers on the next effect check.
Client tooltip assets require a **resource pack** and a client resource reload, not `/reload`.

---

## 1. WandererZ (core) datapacks

Folder path: `data\wandererz\<folder>\<name>.json`. These loaders also scan other namespaces, but
using the original namespace makes overrides easy to trace.

Each locking file can choose its depending skill except for the mining and brewing list. The available
skills are:

* health
* strength
* agility
* defense
* stamina
* luck
* archery
* trade
* smithing
* mining
* farming
* alchemy

There are 7 different folders for different locking things:

1. block
2. entity
3. item
4. brewing
5. mining
6. smithing
7. crafting

### 1. Block

The block category restricts interactions with named vanilla blocks.
File: `data\wandererz\block\wiki_anvil.json`

```json
{
    "replace": true,
    "skill": "smithing",
    "level": 10,
    "block": "minecraft:anvil"
}
```

"replace": has to be "true" if you want to overwrite the default setting.\
"skill": has to be one of the skills listed above.\
"level": is the level when the player unlocks the interaction of the block.\
"block": has to be one of the following strings:\
``
"minecraft:anvil","minecraft:barrel","minecraft:beacon","minecraft:beehive","minecraft:blast_furnace","minecraft:brewing_stand",
"minecraft:cartography_table","minecraft:cauldron","minecraft:composter","minecraft:enchanting_table","minecraft:grindstone","minecraft:lectern",
"minecraft:loom","minecraft:pumpkin","minecraft:smithing_table","minecraft:smoker","minecraft:stonecutter","minecraft:fletching_table","minecraft:crafting_table"
``

It will only cancel the interaction with the block. Custom block restrictions are also supported. This runnable example restricts a vanilla chest;
replace `object` with an installed mod's block ID to target a modded block.
File: `data\wandererz\block\wiki_chest.json`

```json
{
    "replace": false,
    "skill": "smithing",
    "level": 10,
    "block": "minecraft:custom_block",
    "object": "minecraft:chest"
}
```

The enchanting table uses **`enchanting_tier`**, not `enchanting`, for its three tier unlocks.
File: `data\wandererz\block\wiki_enchanting_table.json`

```json
{
  "replace": true,
  "skill": "alchemy",
  "level": 5,
  "block": "minecraft:enchanting_table",
  "enchanting_tier": [5, 10, 18]
}
```

### 2. Entity

Locks interaction with the set entity.
File: `data\wandererz\entity\wiki_cow.json`

```json
{
    "replace": true,
    "skill": "farming",
    "level": 7,
    "entity": "minecraft:cow"
}
```

"entity": has to be one of the following strings:\
``
"minecraft:cow","minecraft:mooshroom","minecraft:sheep","minecraft:snow_golem","minecraft:villager","minecraft:wandering_trader",
"minecraft:axolotl","minecraft:piglin","minecraft:wolf","minecraft:tadpole","minecraft:allay","minecraft:goat"
``

Custom entity restrictions are also supported. Replace `object` to target a modded entity.
File: `data\wandererz\entity\wiki_chicken.json`

```json
{
    "replace": false,
    "skill": "smithing",
    "level": 10,
    "entity": "minecraft:custom_entity",
    "object": "minecraft:chicken"
}
```

### 3. Item

Locks the use of items.
File: `data\wandererz\item\wiki_crossbow.json`

```json
{
    "replace": true,
    "skill": "archery",
    "level": 10,
    "item": "minecraft:crossbow"
}
```

"item": has to be one of the following strings:\
``
"minecraft:bow","minecraft:bucket","minecraft:crossbow","minecraft:dragon_breath","minecraft:elytra","minecraft:fishing_rod",
"minecraft:flint_and_steel","minecraft:shield","minecraft:totem_of_undying","minecraft:shears","minecraft:compass","minecraft:trident"
``

There are also five material categories: `armor`, `axe`, `sword`, `tool`, and `hoe`.
File: `data\wandererz\item\wiki_iron_armor.json`

```json
{
    "replace": true,
    "skill": "defense",
    "level": 8,
    "item": "minecraft:armor",
    "material": "iron"
}
```

It takes a fifth argument called "material" to determine which material of items will be locked. Each of
these items has to be in the corresponding fabric item tag.

Custom item restrictions are also supported. Replace `object` to target a modded item.
File: `data\wandererz\item\wiki_spyglass.json`

```json
{
    "replace": false,
    "skill": "smithing",
    "level": 10,
    "item": "minecraft:custom_item",
    "object": "minecraft:spyglass"
}
```

### 4. Brewing

Locks the use of brewing ingredient items at the brewing table.
File: `data\wandererz\brewing\wiki_golden_carrot.json`

```json
{
    "replace": false,
    "level": 4,
    "item": [
        "minecraft:golden_carrot"
    ]
}
```

It locks the slots of the brewing table, so players can't insert items to brew the resulting potion before
they reach the level. See the [Brewing Wiki](https://minecraft.wiki/w/Brewing) for the list of brewing
items. Hardcoded to the alchemy skill.

### 5. Mining

Locks drops from blocks, using the mining skill.
File: `data\wandererz\mining\wiki_coal.json`

```json
{
    "replace": false,
    "level": 5,
    "block": [
        "minecraft:coal_ore",
        "minecraft:coal_block",
        "minecraft:deepslate_coal_ore"
    ]
}
```

The player can still break the listed blocks, but they won't drop anything and the block-breaking process
is 50% slower (by default). Use explicit block IDs here: this core loader does not support `#block_tags`.

### 6. Smithing

Restricts crafting items at the smithing table.
File: `data\wandererz\smithing\wiki_netherite.json`

```json
{
    "replace": false,
    "level": 20,
    "item": [
        "minecraft:netherite_sword",
        "minecraft:netherite_pickaxe"
    ]
}
```

Locks the crafting recipe of the smithing table, so players can't pull out crafted result items before
they reach the level. Hardcoded to the smithing skill.

### 7. Crafting

Restricts crafting items at the crafting table and player GUI.
File: `data\wandererz\crafting\wiki_sticks.json`

```json
{
    "replace": false,
    "level": 4,
    "skill": "luck",
    "item": [
        "minecraft:stick",
        "minecraft:wooden_axe"
    ]
}
```

### Disable access to entities

To permanently disable access to an entity, set the skill requirement higher than the `maxLevel` property
configured in `wandererz.json5`.

### Full list of available entities

See [`data/wandererz`](https://github.com/Atlasroar/WandererZ/tree/1.20/src/main/resources/data/wandererz)
in the repo for the current built-in defaults.

### Example Datapack

Check out [`exampleDatapack`](https://github.com/Atlasroar/WandererZ/tree/1.20/exampleDatapack)
for a working layout, including the new nutrition examples. Do not assume every setting in that pack
is zero. Mining/brewing/smithing `replace` acts on the whole level group; crafting also matches the
skill. Named block/entity/item replacement acts on the target category/material/object.

### Advancement criteria

WandererZ provides two advancement criterion triggers, `wandererz:level` and `wandererz:skill`.

The first one triggers when the player reaches the set level.
File: `data\wandererz_custom\advancements\level_100.json`

```json
{
  "criteria": {
    "levelexample": {
      "trigger": "wandererz:level",
      "conditions": {
        "level": 100
      }
    }
  }
}
```

The second one triggers when the player reaches the set skill level.
File: `data\wandererz_custom\advancements\health_20.json`

```json
{
  "criteria": {
    "otherlevelexample": {
      "trigger": "wandererz:skill",
      "conditions": {
        "skill_name": "health",
        "skill_level": 20
      }
    }
  }
}
```

### Dev-mode tip for easier datapack creation

In the config, there is a developer-mode setting. When enabled, hover over an item/block in the creative
menu and press F8 (default key) to append that item/block's id to `idlist.json` in your Minecraft folder —
handy for building datapack JSON files without hunting down ids manually.

---

## 2. Jobs datapacks

Folder path: `data\jobsaddon\<job>\<name>.json`.

There are 8 different folders, one per job:

1. brewer
2. builder
3. farmer
4. fisher
5. lumberjack
6. miner
7. smither
8. warrior

The structure is similar for each job. This is a complete smither XP file:
`data\jobsaddon\smither\wiki_iron_sword.json`

```json
{
    "5": {
        "replace": false,
        "items": [
            "minecraft:iron_sword"
        ]
    }
}
```

The key (`"5"` in this example) is **XP per qualifying action, not the required job level**.
The loader only reads keys from `0` through `jobMaxLevel - 1`; keep XP keys in that range.
`"replace": true` replaces the XP bucket for that job, not just the listed item. To override one built-in
file reliably, use its exact resource path. The meaning of the `"items"`
list (or other lists) depends on which job folder it's in — e.g. within `smither` it's item outputs from
the anvil/smithing table, within `fisher` it's catchable fish items.

### 1. Brewer

Defines `"effects"` as **potion registry IDs**, not status-effect IDs, and `"enchantments"` as enchantment
IDs. For example, use `minecraft:swiftness`, not `minecraft:speed`.
File: `data\jobsaddon\brewer\wiki_brewer.json`

```json
{
    "5": {
        "replace": false,
        "effects": [
            "minecraft:regeneration",
            "minecraft:swiftness",
            "minecraft:water_breathing"
        ]
    },
    "10": {
        "replace": false,
        "effects": [
            "minecraft:fire_resistance",
            "minecraft:poison"
        ],
        "enchantments": [
            "minecraft:sharpness",
            "minecraft:fire_aspect"
        ]
    }
}
```

### 2. Builder

Defines `"blocks"` for placing blocks on the ground. Block tags can be used — put a `#` in front.
File: `data\jobsaddon\builder\wiki_builder.json`

```json
{
    "5": {
        "replace": false,
        "blocks": [
            "minecraft:grass_block",
            "minecraft:dirt",
            "#minecraft:planks"
        ]
    },
    "10": {
        "replace": false,
        "blocks": [
            "minecraft:sand"
        ]
    }
}
```

### 3. Farmer

Defines `"items"` for crop drops, `"crafting"` for crafted outputs, and a separate `"smoker"` array
for smoker outputs.
File: `data\jobsaddon\farmer\wiki_farmer.json`

```json
{
    "5": {
        "replace": false,
        "items": [
            "minecraft:wheat"
        ],
        "crafting": [
            "minecraft:cake"
        ],
        "smoker": [
            "minecraft:baked_potato"
        ]
    }
}
```

### 4. Fisher

Defines `"items"` for item drops while fishing, `"entities"` for killing entities, and `"crafting"` for
craftable items.
File: `data\jobsaddon\fisher\wiki_fisher.json`

```json
{
    "5": {
        "replace": false,
        "items": [
            "minecraft:cod"
        ],
        "entities": [
            "minecraft:cod"
        ],
        "crafting": [
            "minecraft:fishing_rod"
        ]
    }
}
```

### 5. Lumberjack

Defines `"blocks"` for breaking these blocks.
File: `data\jobsaddon\lumberjack\wiki_lumberjack.json`

```json
{
    "5": {
        "replace": false,
        "blocks": [
            "minecraft:birch_log"
        ]
    }
}
```

### 6. Miner

Defines `"blocks"` for breaking these blocks.
File: `data\jobsaddon\miner\wiki_miner.json`

```json
{
    "5": {
        "replace": false,
        "blocks": [
            "minecraft:coal_ore"
        ]
    }
}
```

### 7. Smither

Defines `"items"` for craftable items including other furnace outputs.
File: `data\jobsaddon\smither\wiki_smither.json`

```json
{
    "5": {
        "replace": false,
        "items": [
            "minecraft:netherite_sword",
            "minecraft:iron_ingot"
        ]
    }
}
```

### 8. Warrior

Defines `"entities"` for killing them.
File: `data\jobsaddon\warrior\wiki_warrior.json`

```json
{
    "5": {
        "replace": false,
        "entities": [
            "minecraft:zombie"
        ]
    }
}
```

### Tags

A few built-in tags provide extra hooks:

- `fisher_crafting_items` — items which can be crafted, used for fisher experience
- `farmer_crafting_items` — items which can be crafted and are not a food item, for farmer experience
- `farmer_breaking_items` — items which are a drop from plant blocks and their instances, for farmer experience
- `builder_placing_blocks` — blocks which the builder can place for experience
- `miner_breaking_blocks` — blocks which the miner can break for experience

Item tags use `data\jobsaddon\tags\items\<tag>.json`; block tags use
`data\jobsaddon\tags\blocks\<tag>.json`. Tags classify actions but do not by themselves set an XP amount;
define the matching job XP mapping too. Only the builder's XP `"blocks"` list above supports the
`#tag` syntax; do not assume the other XP arrays expand tags.

File: `data\jobsaddon\tags\blocks\builder_placing_blocks.json`

```json
{
  "replace": false,
  "values": ["minecraft:oak_planks"]
}
```

File: `data\jobsaddon\tags\items\farmer_crafting_items.json`

```json
{
  "replace": false,
  "values": ["minecraft:paper"]
}
```

### Restriction

You can restrict recipes by their id from granting Jobs experience. The file goes in a folder called
`restricted`. This does **not** disable crafting the recipe.
File: `data\jobsaddon\restricted\wiki_recipes.json`

```json
{
    "replace": false,
    "recipes": [
        "minecraft:golden_sword"
    ]
}
```

### Advancement criterion

Jobs provides an advancement criterion trigger called `jobsaddon:job_up`. It triggers when the player
reaches the set job level.
File: `data\wandererz_custom\advancements\miner_100.json`

```json
{
  "criteria": {
    "miner_level_100": {
      "trigger": "jobsaddon:job_up",
      "conditions": {
        "job_name": "miner",
        "job_level": 100
      }
    }
  }
}
```

---

## 3. RPG Difficulty datapacks

Folder path: `data\rpgdifficulty\difficulty\YOURFILE.json`

Most RPG Difficulty settings are global (config file), but per-dimension overrides require a datapack.
Boss modifiers apply to all mobs in the `c:bosses` common entity-type tag. If the mod is used on a server,
turning `timeFactor` to 0 is recommended.

Settings which can be overridden per-dimension:

- `distanceCoordinatesX`
- `distanceCoordinatesZ`
- `increasingDistance`
- `distanceFactor`
- `increasingTime`
- `timeFactor`
- `heightDistance`
- `heightFactor`
- `maxFactorHealth`
- `maxFactorDamage`
- `maxFactorProtection`
- `maxFactorSpeed`
- `startingFactor`
- `startingDistance`
- `startingTime`
- `startingHeight`
- `positiveHeightIncreasion`
- `negativeHeightIncreasion`

Example: a Nether-specific curve. Coordinates below explicitly choose the origin as the distance center;
omit them to use the loader's default center behavior. Preserve the upstream spellings
`positiveHeightIncreasion` and `negativeHeightIncreasion`.
File: `data\rpgdifficulty\difficulty\wiki_nether.json`

```json
{
    "dimension": "minecraft:the_nether",
    "distanceCoordinatesX": 0,
    "distanceCoordinatesZ": 0,
    "increasingDistance": 300,
    "distanceFactor": 0.1,
    "increasingTime": 60,
    "timeFactor": 0.05,
    "heightDistance": 30,
    "heightFactor": 0.1,
    "maxFactorHealth": 3.0,
    "maxFactorDamage": 3.0,
    "maxFactorProtection": 1.5,
    "maxFactorSpeed": 2.0,
    "startingFactor": 1.0,
    "startingDistance": 0,
    "startingTime": 0,
    "startingHeight": 62,
    "positiveHeightIncreasion": true,
    "negativeHeightIncreasion": true
}
```

See [Player: RPG Difficulty](Player-RpgDifficulty) for what each of these config fields controls in plain
language.

Global-only settings such as `levelFactor` and `playerRadius` stay in
`config/WandererZ/rpgdifficulty.json`; adding them to a dimension JSON does not make them per-dimension.
Omitted supported fields inherit the global config. Avoid multiple files targeting the same dimension.

File: `data\c\tags\entity_types\bosses.json`

```json
{
  "replace": false,
  "values": ["minecraft:elder_guardian"]
}
```

This adds Elder Guardians to the common boss classification without removing other packs' entries.

---

## 4. Tiered datapacks

Folder path: `data\tiered\item_attributes\FOLDER\YOURFILE.json`

Tiered is entirely data-driven, which means you can add, modify, and remove tier modifiers as you see fit.
Use any subfolder name you like under `item_attributes` to organize your files (the built-in defaults use
folders like `all_armor`, `melee_weapons`, `ranged_weapons`, etc.).
New modifiers need a unique JSON `"id"` and filename. To change an existing modifier, override its
**exact original resource path**; do not put duplicate modifier IDs in differently named files.

Here's an example modifier called "Hasteful," which grants additional dig speed when any of the valid
tools are held. `ADDITION` is used because the custom dig-speed attribute starts at zero; a purely
multiplicative modifier on a zero base would not provide the intended bonus.
File: `data\tiered\item_attributes\custom\hasteful.json`

```json
{
  "id": "wandererz_custom:hasteful",
  "verifiers": [
    {
      "tag": "c:pickaxes"
    },
    {
      "tag": "c:shovels"
    },
    {
      "tag": "c:axes"
    }
  ],
  "weight": 10,
  "style": {
    "color": "green"
  },
  "attributes": [
    {
      "type": "tiered:generic.dig_speed",
      "modifier": {
        "name": "wandererz_custom:hasteful",
        "operation": "ADDITION",
        "amount": 0.10
      },
      "optional_equipment_slots": [
        "MAINHAND"
      ]
    }
  ]
}
```

### Attributes

Tiered provides four custom attributes: Dig Speed, Crit Chance, Durability, and Ranged Attack Damage.
Dig Speed increases block-breaking speed (think: haste), Crit Chance adds a random chance to crit when
using a tool, and Durability increases the item's max durability.

Available attribute types: `minecraft:generic.armor`, `minecraft:generic.armor_toughness`, `tiered:generic.dig_speed`,
`tiered:generic.durable`, `generic.max_health`, `generic.movement_speed`, `reach-entity-attributes:reach`,
`generic.luck`, `generic.attack_damage`, `tiered:generic.crit_chance`, `reach-entity-attributes:attack_range`,
`tiered:generic.range_attack_damage`.

### Verifiers

A verifier (in the `"verifiers"` array of a modifier file) defines whether a given item or tag is valid for
the modifier.

A specific item verifier can be used instead of the tag verifiers above. This complete second modifier
also demonstrates optional custom NBT.
File: `data\tiered\item_attributes\custom\lucky_sword.json`

```json
{
  "id": "wandererz_custom:lucky_sword",
  "verifiers": [{"id": "minecraft:iron_sword"}],
  "weight": 10,
  "style": {"color": "green"},
  "attributes": [
    {
      "type": "minecraft:generic.luck",
      "modifier": {
        "name": "wandererz_custom:lucky_sword",
        "operation": "ADDITION",
        "amount": 1.0
      },
      "optional_equipment_slots": ["MAINHAND"]
    }
  ],
  "nbtValues": {"PackMakerMark": "lucky"}
}
```

For a tag verifier use `{"tag": "c:helmets"}` inside `verifiers`, as in the full Hasteful example.
Verifiers are alternatives (OR). Attribute operations are `ADDITION`, `MULTIPLY_BASE`, or
`MULTIPLY_TOTAL`; valid slot names are `MAINHAND`, `OFFHAND`, `HEAD`, `CHEST`, `LEGS`, and `FEET`.

Tiered uses [AutoTag](https://github.com/apace100/autotag), a required separately installed dependency,
to generate convention-based item tags,
documented on its own repo README. Example tags AutoTag provides: `c:tools`, `c:pickaxes`, `c:axes`,
`c:shovels`, `c:hoes`, `c:swords`, `c:armor`, `c:helmets`, `c:chestplates`, `c:leggings`, `c:boots`, and
several more.

### Weight

The `"weight"` field determines the commonness of the tier — higher weights increase the chance of being
applied to an item, and vice versa.

### Nbt

Custom NBT can be added via `"nbtValues"`; it supports only string, boolean, integer, and double values.
Caution! Once applied, NBT keys won't get removed if the modifier changes later — only the values update.

The complete Lucky Sword example above adds a string NBT value without overwriting vanilla durability.

### Tooltip borders

Custom tooltip borders are **client resource-pack content**, not server datapack content.
Use a separate resource pack with the same `pack_format: 15` metadata scaffold:

- The border texture has to be in the `assets\tiered\textures\gui` folder.
- The definition has to be a JSON file placed inside the `assets\tiered\tooltips` folder.
- `background_gradient` can also be set.
- Gradients use hex color codes; see [this gist](https://gist.github.com/lopspower/03fb1cc0ac9f32ef38f4) for
  transparency reference.
- Check out the built-in resource definitions under
  [`src/main/resources/assets/tiered/tooltips`](https://github.com/Atlasroar/WandererZ/tree/1.20/src/main/resources/assets/tiered/tooltips)
  in the repo for examples.

File (client resource pack): `assets\tiered\tooltips\wiki_tooltips.json`

```json
{
    "tooltips": [
        {
            "index": 0,
            "start_border_gradient": "FFBABABA",
            "end_border_gradient": "FF565656",
            "texture": "tiered_borders",
            "decider": [
                "wandererz_custom:hasteful",
                "wandererz_custom:lucky_sword"
            ]
        }
    ]
}
```

### Reforge items

Reforging items into a different tier is done at the anvil, in a slot called "base" on the left and a slot
called "addition" on the right. The addition slot only accepts items in the `tiered:reforge_addition` item
tag. The base slot accepts the item's own reforging material if one exists in the datapack definition,
otherwise it falls back to the `tiered:reforge_base_item` tag.

Base-slot overrides go in `data\tiered\reforge_items\<name>.json`.
File: `data\tiered\reforge_items\wiki_bow.json`

```json
{
  "items": [
    "minecraft:bow"
  ],
  "base": [
    "minecraft:string"
  ]
}
```

The `tiered:modifier_restricted` item tag can exclude items from modifiers/reforging.
File: `data\tiered\tags\items\modifier_restricted.json`

```json
{
  "replace": false,
  "values": ["minecraft:wooden_sword"]
}
```

File: `data\tiered\tags\items\reforge_addition.json`

```json
{
  "replace": false,
  "values": ["minecraft:diamond"]
}
```

File: `data\tiered\tags\items\reforge_base_item.json`

```json
{
  "replace": false,
  "values": ["minecraft:iron_ingot"]
}
```

These are tag additions. Use `replace: true` only when intentionally replacing all defaults in that tag.

### Commands

`/tiered tier <players> common|uncommon|rare|epic|legendary|unique` — forces the target players' held item
to roll the given tier.\
`/tiered untier <players>` — removes the tier from the target players' held item.

---

## 5. Food Spoilage datapacks

Folder path: `data\spoiledz\tags\items\FOLDER.json`

Food Spoilage controls which items spoil purely through two item tags — no per-item JSON files or special
folder structure, just standard Fabric/vanilla item tags. Caution! Datapack tag files with the same path
merge with (rather than replace) the built-in defaults unless you set `"replace": true`.

- `spoiledz:spoiling_items` — items that spoil over time (wheat, egg, milk bucket, honey bottle, cake, and
  more by default).
- `spoiledz:non_spoiling_items` — items explicitly excluded from spoilage, even if a mod/datapack elsewhere
  tags them as spoiling.

**Important:** an item spoils if it's `spoiledz:spoiling_items` **or** already has a vanilla food component
(`ItemStack#isFood()` — i.e. it's edible/has hunger+saturation values), unless it's also in
`spoiledz:non_spoiling_items`. This means most edible items from other mods (cooked dishes, raw meat, fresh
produce with a food component, etc.) already spoil automatically with **zero datapack changes needed** —
`spoiledz:spoiling_items` only needs entries for perishable items that *aren't* technically "food" (raw
ingredients like flour, milk, or crafting components without a food component). Use
`spoiledz:non_spoiling_items` to opt a food item *out* of spoiling (e.g. alcohol, jam, cured/dried goods —
anything shelf-stable that would otherwise auto-spoil just by being edible).

File: `data\spoiledz\tags\items\spoiling_items.json`

```json
{
    "replace": false,
    "values": [
        {"id": "modid:perishable_ingredient", "required": false}
    ]
}
```

Replace the placeholder ID with a real non-food ingredient. `required: false` makes the template safe
when the supplying mod is absent. Optional tag syntax is not the same as nutrition's item-value format.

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

This example deliberately makes bread shelf-stable, plus optionally exempts a modded preserved food.
Removing an edible item from `spoiling_items` alone will **not** stop it spoiling: use the exemption tag.

Non-tag spoilage behavior (season count to fully spoil, whether crafting resets spoilage) is controlled
entirely through the config screen — see [Configuration](Player-Configuration) and
[Player: Food Spoilage](Player-SpoiledZ). As of v2.5.0, the negative effects from eating spoiled food are
fixed/static (no RNG) and only trigger once an item is 25% freshness or less remaining — not datapack- or
config-driven for chance or effect selection. `effectDuration` remains configurable. At 0% freshness,
tracked stacks become rotten flesh; see [Food Spoilage](Player-SpoiledZ).

### Bundled optional compat (v2.5.1+)

WandererZ ships `spoiledz:spoiling_items`/`spoiledz:non_spoiling_items` tag entries (as *optional* tag
entries — `{"id": "modid:item", "required": false}` — so nothing breaks if the mod isn't installed) for
several popular farming/cooking mods, so their food spoils correctly out of the box with no extra setup:

| Mod | Perishable items added | Exempted (won't spoil) |
|---|---|---|
| [Farmer's Delight Refabricated](https://github.com/MehVahdJukaar/FarmersDelightRefabricated) | raw/cooked dishes & ingredients | Smoked Ham |
| [HerbalBrews](https://github.com/Let-s-Do-Collection/HerbalBrews) | fresh herbs, brewed teas/coffee | dried teas |
| [Vinery](https://github.com/Let-s-Do-Collection/Vinery) | fresh grapes, cherries, juices | all wines/ciders/mead |
| [Meadow](https://github.com/Let-s-Do-Collection/Meadow) | fresh cheeses, milk, buffalo meat | — (no shelf-stable items in this mod) |
| [FarmAndCharm](https://github.com/Let-s-Do-Collection/FarmAndCharm) | fresh produce & dishes | flour, yeast, barley, oat |
| [Bakery](https://github.com/Let-s-Do-Collection/Bakery) | fresh baked goods | jams |
| [Candlelight](https://github.com/Let-s-Do-Collection/Candlelight) | fine-dining dishes | — (no shelf-stable items in this mod) |
| [Brewery](https://github.com/Let-s-Do-Collection/Brewery) | snacks/dishes, raw hops | beers, whiskeys, dark brew |

This is pure data (no Java compat code, no new Gradle dependency) — if you want to tweak it for your own
pack, add/override entries in your own `data/spoiledz/tags/items/*.json` the same way as any other datapack
tag.

---

## 6. Nutrition datapacks

NutritionZ is integrated in v2.7.0. Its original `nutritionz` namespace is retained for data, but its
55 optional built-in compatibility packs are registered as `wandererz:*_nutrition_compat`.
See [integration details](Developer-NutritionZ-Integration).

### Food and cake values

File: `data\wandererz_custom\nutrition\custom_foods.json`

```json
{
  "minecraft:bread": {
    "carbohydrates": 12,
    "protein": 2,
    "fat": 1,
    "vitamins": 0,
    "minerals": 1
  },
  "minecraft:cake": {
    "carbohydrates": 8,
    "protein": 2,
    "fat": 4,
    "vitamins": 0,
    "minerals": 1
  }
}
```

Each entry maps a real item ID to **nonnegative integer** amounts. Omitted nutrient fields become zero.
An item override replaces its entire five-value tuple; it does not add to the default tuple. Cake values
are applied per consumed slice. For food/drinks from a mod, replace a key with its installed item ID.
No `values` array or per-item `required` field is supported here.

Both `nutrition` and `nutrition_manager` scan all namespaces. For **different resource paths**, the
`nutritionz` namespace loads first, followed by other namespaces in identifier order; later definitions
win. A different filename is not a guaranteed override within `nutritionz`. To override a specific
built-in file, use its exact namespace/path in your higher-priority pack. The `wandererz_custom`
namespace used above loads after `nutritionz` defaults; a later-sorting namespace can still redefine it.

To disable one food's nutrition, define its item ID with all five amounts zero. Removing an override file
restores definitions supplied by lower-priority packs on reload.

### High and low effects

File: `data\wandererz_custom\nutrition_manager\protein.json`

```json
{
  "protein": {
    "replace": true,
    "positive": {
      "minecraft:generic.attack_damage": {
        "operation": "ADDITION",
        "value": 2.0
      }
    },
    "negative": {
      "minecraft:weakness": {
        "duration": 319,
        "amplifier": 0
      }
    }
  }
}
```

Group keys are `carbohydrates`, `protein`, `fat`, `vitamins`, and `minerals`.
`positive` is used at/above `positiveNutrition`; `negative` at/below `negativeNutrition`.
Thresholds/max belong in `config/WandererZ/nutritionz.json5`.

Attribute entries use a registry ID, `operation` (`ADDITION`, `MULTIPLY_BASE`, `MULTIPLY_TOTAL`),
and **`value`** (not Tiered's `amount`). Negative values are allowed for attribute penalties.
Status-effect entries use a registry ID, positive integer `duration` in ticks, and nonnegative
zero-based `amplifier` (`0` means level I).

Each supplied side replaces that entire side; an omitted side is preserved unless `"replace": true`
clears both first. An empty object disables the supplied side. The imported upstream defaults include
positive attribute values on some low-nutrition sides; this example intentionally replaces protein's
low side with Weakness rather than assuming it is already a penalty.

### Clearing a group's effects

File: `data\wandererz_custom\nutrition_manager\disable_minerals.json`

```json
{
  "minerals": {
    "replace": true,
    "positive": {},
    "negative": {}
  }
}
```

This leaves the mineral meter/food values in place but removes both mineral-effect definitions.
After `/reload`, item tooltips are resynchronized to connected players and attribute changes are
reconciled on the next periodic check (about one second). Previously applied status effects expire
normally. Attribute modifiers do not stack repeatedly across reloads or threshold transitions.

---

## 7. Party configuration (not a datapack)

Party has **no datapack loader, data namespace, or party-specific advancement criterion**.
Do not create a fictitious `data\partyaddon\...` folder expecting party-size/XP-sharing controls.
Use the [Party configuration template](Developer-PartyAddon-Integration#configuration-template-not-a-datapack)
or the [GroupManager API](Developer-API-Usage#party-groupmanager-static-utilities).
Normal vanilla advancements/functions can still be included in the same pack, but that does not make
Party's configuration datapack-driven.
