# API Usage

These v2.7.0 APIs bridge the integrated systems and can be used by Java addons. Perform gameplay
mutations on the server thread and check the relevant integration is enabled; an interface being
present does not mean every feature has registered its networking/events.
For data-only customizations use the [template index](Developer-Datapack-Creation#template-index).

## Granting WandererZ XP / levels from other code

`net.wandererz.access.PlayerSyncAccess` is implemented on `PlayerEntity` and lets any code (including Jobs) grant WandererZ progression without depending on WandererZ's internal stats manager:

```java
package net.wandererz.access;

public interface PlayerSyncAccess {
    void syncStats(boolean syncDelay);
    void addLevelExperience(int experience);
    void levelUp(int levels, boolean deductXp, boolean ignoreMaxLevel);
}
```

Usage from `net.jobsaddon.jobs.JobsManager#addJobExperienceLevels` — granting WandererZ XP proportional to a job level-up:

```java
if (ConfigInit.CONFIG.levelZXPMultiplicator > 0)
    ((PlayerSyncAccess) playerEntity).addLevelExperience(ConfigInit.CONFIG.levelZXPMultiplicator * jobLevel);
```

## Reading/writing a player's job state

`net.jobsaddon.access.JobsManagerAccess` is implemented on `PlayerEntity` and exposes the per-player `JobsManager` (job levels, job XP, employed jobs list — persisted via NBT):

```java
public interface JobsManagerAccess {
    JobsManager getJobsManager();
}
```

```java
JobsManager jobsManager = ((JobsManagerAccess) player).getJobsManager();

int minerLevel = jobsManager.getJobLevel("miner");
jobsManager.setJobLevel("miner", minerLevel + 1);

// Grant job XP (handles level-ups, sounds, advancement triggers, and network sync internally)
jobsManager.addJobXP(player, "miner", 25);

boolean isMiner = jobsManager.isEmployedJob("miner");
boolean canSwitch = jobsManager.canEmployJob("farmer");
jobsManager.employJob("farmer");
```

`JobsManager` recognizes the 8 job name strings: `"brewer"`, `"builder"`, `"farmer"`, `"fisher"`, `"lumberjack"`, `"miner"`, `"smither"`, `"warrior"`.

The job XP curve (used internally by `getNextJobLevelExperience`) is:

```java
int experienceCost = (int) (ConfigInit.CONFIG.jobXPBaseCost
        + ConfigInit.CONFIG.jobXPCostMultiplicator * Math.pow(getJobLevel(string), ConfigInit.CONFIG.jobXPExponent));
```

## Preventing XP-farming exploits

`net.jobsaddon.access.PlayerAccess` is implemented on `PlayerEntity` and tracks the last block broken / recipe crafted per player, so mixins can avoid granting repeat XP for spamming the same action (e.g. repeatedly breaking/placing the same block):

```java
public interface PlayerAccess {
    boolean setLastBlockId(BlockPos blockPos, boolean building, int id);
    int getLastBlockId();
    Identifier getLastRecipeId();
    void setLastRecipeId(Identifier identifier);
    boolean isQuickCrafted();
    void setQuickCraftedRecipe(boolean quickCrafted);
}
```

Example from the TreeChop compat hook in `net.jobsaddon.init.EventInit`:

```java
TreeChopEvents.AFTER_CHOP.register((world, player, pos, state, data, felled) -> {
    if (player != null && !world.isClient() && felled) {
        if (((JobsManagerAccess) player).getJobsManager().isEmployedJob("lumberjack")
                && ((PlayerAccess) player).setLastBlockId(pos, false, 0)) {
            int xpCount = JobLists.lumberjackBlockIdMap.getOrDefault(
                    Registries.BLOCK.getRawId(state.getBlock()), ConfigInit.CONFIG.lumberjackXP) * data.getNumChops();
            if (xpCount > 0) {
                JobsServerPacket.writeS2CJobXPPacket((ServerPlayerEntity) player, "lumberjack", xpCount);
            }
        }
    }
});
```

## Networking

Both mods use Fabric's networking API with their own custom payload classes:

- `net.wandererz.network.PlayerStatsClientPacket` / `PlayerStatsServerPacket`
- `net.jobsaddon.network.JobsClientPacket` / `JobsServerPacket`

Example — pushing a job-sync packet to the client after a server-side change (used throughout `JobsManager`, `PlayerManagerMixin`, `CommandInit`):

```java
JobsServerPacket.writeS2CJobPacket(jobsManager, serverPlayerEntity);
```

Both packet namespaces are self-contained (`jobsaddon:*` / `wandererz:*` channel identifiers) and do not collide.

## Advancement criteria

Both mods register custom advancement criteria so datapacks/advancements can react to level-ups:

- `net.wandererz.criteria.WandererZCriterion` / `SkillCriterion` (+ their `*Predicate`s)
- `net.jobsaddon.criteria.JobUpCriterion` / `JobPredicate`

`JobUpCriterion` is triggered from `JobsManager#addJobXP` on every job level-up:

```java
CriteriaInit.JOB_UP.trigger((ServerPlayerEntity) playerEntity, string, getJobLevel(string));
```

### Advancement datapack template

File: `data\wandererz_custom\advancements\miner_20.json`

```json
{
  "criteria": {
    "miner_level_20": {
      "trigger": "jobsaddon:job_up",
      "conditions": {
        "job_name": "miner",
        "job_level": 20
      }
    }
  }
}
```

Use the [pack scaffold](Developer-Datapack-Creation#pack-scaffold-and-installation) to install it.
Core `wandererz:level` and `wandererz:skill` examples are included in
[core templates](Developer-Datapack-Creation#advancement-criteria).
Party and Nutrition register no dedicated advancement criterion.

## Cross-referencing player data on respawn

`net.jobsaddon.mixin.player.PlayerManagerMixin#respawnPlayerMixin` shows the canonical pattern for migrating per-player job state across the respawn entity swap:

```java
JobsManager jobsManager = ((JobsManagerAccess) player).getJobsManager();
JobsManager newJobsManager = ((JobsManagerAccess) serverPlayerEntity).getJobsManager();

newJobsManager.setJobLevel("miner", jobsManager.getJobLevel("miner"));
newJobsManager.setJobXP("miner", keepInventory ? jobsManager.getJobXP("miner") : 0);
```

## RpgDifficulty reading WandererZ levels (`PlayerStatsManagerAccess`)

`net.rpgdifficulty.mixin.compat.ChangeAttributeMixin` is the reverse direction of the bridge: a mixin in the *RpgDifficulty* package reading state from WandererZ's own `net.wandererz.access.PlayerStatsManagerAccess`, scaling a mob's health/damage/protection factor by the average overall level of players within `playerRadius`:

```java
double level = ((PlayerStatsManagerAccess) playerEntity).getPlayerStatsManager().getOverallLevel();
```

This mixin is runtime-gated by `RpgDifficultyMixinPlugin` on `FabricLoader.isModLoaded("wandererz")`, which is always `true` in the merged jar — see [RpgDifficulty Integration](Developer-RpgDifficulty-Integration) for why that's intended.

See [Architecture](Developer-Architecture) for the full package/mixin map these APIs live in.

## Party GroupManager static utilities

Party's `GroupManagerAccess` is implemented on players. Its manager exposes `getGroupPlayerIdList()`
and `getGroupLeaderId()` for membership queries. Check `enablePartyAddon` before invoking membership
operations. The following calls take a **server player** and run on the server thread:

```java
net.partyaddon.group.GroupManager group =
        ((net.partyaddon.access.GroupManagerAccess) serverPlayer).getGroupManager();
if (group.getInvitationPlayerId() != null) {
    net.partyaddon.group.GroupManager.tryJoinGroup(serverPlayer, group.getInvitationPlayerId());
}
```

For a voluntary departure:

```java
net.partyaddon.group.GroupManager.leaveGroup(serverPlayer, false);
```

Pass the manager's stored inviter UUID, not a UUID supplied unchecked by a client. `tryJoinGroup`
does not itself establish that an arbitrary inviter UUID is an authorized invitation.
`leaveGroup`'s boolean distinguishes a kick from a voluntary departure.
Party size and XP sharing are config-only, not datapack settings; see the
[complete config template](Developer-PartyAddon-Integration#configuration-template-not-a-datapack).

## Nutrition HungerManagerAccess

`net.nutritionz.access.HungerManagerAccess` is implemented on the vanilla `HungerManager`,
**not** directly on the player:

```java
public interface HungerManagerAccess {
    void addNutritionLevel(int type, int level);
    void decrementNutritionLevel(int type, int level);
    void setNutritionLevel(int type, int level);
    int getNutritionLevel(int type);
}
```

| Index | Nutrient |
|---|---|
| 0 | carbohydrates |
| 1 | protein |
| 2 | fat |
| 3 | vitamins |
| 4 | minerals |

Example in server-side addon code:

```java
if (!player.getWorld().isClient() && net.nutritionz.NutritionMain.isEnabled()) {
    net.nutritionz.access.HungerManagerAccess hunger =
            (net.nutritionz.access.HungerManagerAccess) player.getHungerManager();
    hunger.addNutritionLevel(1, 10);
    int protein = hunger.getNutritionLevel(1);
}
```

Use only indices `0..4`. Mutations clamp levels to `0..maxNutrition`, are persisted with hunger NBT,
and are reflected by periodic server effect checks/screen requests. Do not write client-side levels
as authoritative gameplay state.

To apply the configured values of an entire food item from a custom **nonstandard consumption**
path, use `net.nutritionz.init.EventInit.addNutrition(player, stack)` instead of reading static maps
yourself. It already checks the feature toggle and server side. **Do not call it again for normal
food/cake consumption**, since Capsaicin already processes that event once. Prefer
[food/effect datapacks](Developer-NutritionZ-Integration#food-value-datapack-template) when no code is needed.
