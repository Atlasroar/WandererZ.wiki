# Configuration

LevelZ uses [Cloth Config](https://modrinth.com/mod/cloth-config) and integrates with [Mod Menu](https://modrinth.com/mod/modmenu). Since v1.5.0 a single **LevelZ** entry in Mod Menu opens a small chooser screen with two buttons:

- **LevelZ** — opens the original LevelZ config (`LevelzConfig`, saved as `config/levelz.json`)
- **Jobs** — opens the Jobs config (`JobsAddonConfig`, saved as `config/jobsaddon.json`)

This chooser exists because Mod Menu can only register one config screen per mod id, and merging the mod meant both config screens now live under the single `levelz` id.

## Notable LevelZ options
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
| `levelZXPMultiplicator` | 3 | LevelZ XP granted per job level, times job level |
| `moneyMultiplicator` | 20 | Numismatic Overhaul currency granted per job level (if installed) |
| `allowMaxLvlProgress` | false | Allow continuing to earn job XP past max level |

All config files live in your instance's `config/` folder and can also be hand-edited while the server/client is stopped.

See [Jobs](Player-Jobs) for how these options affect gameplay.
