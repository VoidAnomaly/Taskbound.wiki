# Add, edit, and remove task givers

[Wiki home](Home) · [Tasks](Tasks) · [Rewards](Rewards)

A task giver is a guild shown on the board and in the Task Journal. Its JSON connects reputation, task categories, and reward pools. A category groups templates under that giver; it is not a separate NPC or structure.

## Add a task giver

Create `config/taskbound/data/mytasks/task_givers/watch.json`:

```json
{
  "id": "mytasks:watch",
  "display_name": "Village Watch",
  "reputation": {
    "thresholds": {
      "1": 0,
      "2": 10,
      "3": 25,
      "4": 45,
      "5": 70,
      "6": 100,
      "7": 135,
      "8": 175,
      "9": 220,
      "10": 270,
      "11": 325,
      "12": 385,
      "13": 450,
      "14": 520,
      "15": 595,
      "16": 675,
      "17": 760,
      "18": 850,
      "19": 945,
      "20": 1045
    }
  },
  "rank_names": {
    "1": "Recruit",
    "5": "Patroller",
    "10": "Guardian",
    "15": "Captain",
    "20": "Commander"
  },
  "category_ids": ["mytasks:watch/starter"],
  "reward_pool_ids": ["mytasks:watch"],
  "reward_multiplier": 1.0,
  "enabled": true,
  "icon_item": "minecraft:shield"
}
```

Create its category below, the [Zombie Patrol template](Tasks#add-a-task), and the [item reward](Rewards#add-an-item-reward) before reloading. Display and rank names may be literal text or translation keys. `icon_item` is a registered item ID. Adding a giver does not create a new villager profession or village building.

## Add a category

Create `config/taskbound/data/mytasks/task_categories/watch/starter.json`:

```json
{
  "id": "mytasks:watch/starter",
  "giver_id": "mytasks:watch",
  "minimum_reputation_level": 1,
  "maximum_reputation_level": null,
  "base_weight": 5.0,
  "soft_boost_after": 3,
  "recency_boost_per_miss": 0.2,
  "guarantee_after": 8,
  "template_ids": ["mytasks:watch/zombie_patrol"],
  "required_capabilities": [],
  "new_unlock_weight_multiplier": 2.0,
  "new_unlock_boost_draws": 3
}
```

The references must agree in both directions: giver `category_ids` includes the category, category `giver_id` names that giver, category `template_ids` includes each task, and each template `category_id` names that category. Category and template IDs must not be repeated within their lists.

Every category needs at least one template. To add another category to an existing giver, create the category and its templates, then add its ID to the giver's `category_ids`.

| Setting | Effect |
| --- | --- |
| `minimum_reputation_level` | Level required to select this category. Its templates can require higher levels. |
| `maximum_reputation_level` | Last eligible level, or `null` to keep earlier tasks available. |
| `base_weight` | Relative selection weight among eligible categories; must be positive. |
| `soft_boost_after` | Number of eligible missed selections before the recency boost begins. |
| `recency_boost_per_miss` | Added weight factor per further miss; `0` disables that boost. |
| `guarantee_after` | Positive number of eligible misses before this category is due for guaranteed selection. |
| `new_unlock_weight_multiplier` | Positive weight multiplier during the initial unlock boost. |
| `new_unlock_boost_draws` | Number of boosted draws; `0` disables the unlock boost. |

## Change reputation and rewards

Thresholds are total accumulated reputation points, not the extra points needed after the previous level. Start level 1 at zero and use strictly increasing point values. The example retains the default levels 1–20. Changing thresholds recalculates a player's level from their existing points; it does not reset their saved reputation.

`rank_names` changes the titles shown at rank milestones. `reward_pool_ids` selects pools from the reward files; it does not list individual reward IDs. An empty `reward_pool_ids` array allows **all pools**, so use explicit pool IDs for predictable payouts. `reward_multiplier` scales the reward budget and must be zero or positive; zero removes the item-selection budget, while the task's normal reputation reward remains separate.

Intermediate levels 2–4, 6–9, 11–14, and 16–19 each add one available offer automatically. This starts at three offers at level 1, four at level 2, and reaches eighteen. The eligible task catalog can limit how many distinct offers actually appear. Active-task capacity is separate. Adding or removing a [level gift](Rewards#intermediate-reputation-gifts) does not change offer capacity.

## Disable or remove a task giver

To temporarily hide a guild, change its giver JSON to `"enabled": false` and reload. Keep its category/template references valid; disabled givers are still parsed and their references are checked.

To remove a guild entirely, remove its giver JSON and reload. Taskbound omits that absent giver's categories, their templates, and its level gifts from the active definitions. Their files can remain on disk, allowing you to restore the giver later. You do **not** need to delete every associated file just to remove the guild. Reward pool files are shared resources and are not automatically deleted.

Accepted tasks remain saved and can still progress after the giver is removed. The journal can display them. To claim or abandon a specific task, open a Task Board, choose **Active**, and click the selected guild again to show **All active tasks**. When no givers remain, the board opens this all-active view automatically. Saved payouts and banked reputation remain available, including if the giver is restored later. Player commands are not required.

Check datapack overrides too: deleting only a config file will not remove a giver still defined in an enabled datapack, and removing only an override can expose the underlying config file. A wholly empty giver catalog is valid; the board reports that no guilds are enabled while the journal remains usable.

To remove only one category, remove its ID from the giver's `category_ids`, remove the category file, and remove templates that belong to it. Save the whole change before reloading. Keep all references for remaining givers and categories valid.
