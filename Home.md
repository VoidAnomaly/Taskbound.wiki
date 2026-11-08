# Taskbound 1.1.0

By **voidanomaly**.

Version 1.1.0 adds Farmer, Porter and built-in Starcatcher and Farmer's Delight task replacements. Porter finds nearby boards automatically and provides temporary compasses, with optional Xaero Minimap waypoints. Task Board pavilions now also generate in the Nether and on the End's outer islands. Existing accepted tasks and saved reputation remain supported. See the [1.1.0 changelog](https://github.com/VoidAnomaly/Taskbound/wiki/Changelog) for the full update.

Pick up guild tasks at a Task Board, complete their objectives, and return to a board for your rewards. Your Task Journal keeps track of your work while you are away.

There are **210 selected tasks across seven guilds**, 30 per guild through tier 5, including **14 one-time finales**. The normal catalog has **47 timed tasks**; installing Starcatcher replaces the five timed vanilla fishing tasks with untimed Starcatcher tasks, giving **42 timed tasks**. Farmer's Delight replaces 15 Farmer tasks without changing these totals. Minecraft **1.21.1**, **NeoForge 21.1.242 or newer**, and **Java 21** are required. Install Taskbound on the server and every connecting client.

## Playing Taskbound

- [Getting started](https://github.com/VoidAnomaly/Taskbound/wiki/Getting-Started): install the mod, find or craft a board, and get a journal.
- [Task Board and journal](https://github.com/VoidAnomaly/Taskbound/wiki/Board-and-Journal): accept tasks, track progress, hand in items, and claim rewards.
- [Guilds and reputation](https://github.com/VoidAnomaly/Taskbound/wiki/Guilds-and-Reputation): unlock higher tiers, more offers, and level gifts.
- [Task types and rules](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Types): timers, ordered objectives, crafting, fishing, combat, and other requirements.
- [Full task catalog](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Catalog): what every task asks you to do, plus tiers, timers, rewards and optional replacements.
- [Troubleshooting](https://github.com/VoidAnomaly/Taskbound/wiki/Troubleshooting): missing boards, stalled progress, hand-ins, and configuration issues.

## Customizing a world or server

- [Configuration](https://github.com/VoidAnomaly/Taskbound/wiki/Configuration): server limits, client preferences, editable files, and clean defaults.
- [Tasks](https://github.com/VoidAnomaly/Taskbound/wiki/Tasks): change text and objectives, add tasks, or remove them.
- [Task givers and categories](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Givers): add or remove guilds and change progression.
- [Rewards and currency](https://github.com/VoidAnomaly/Taskbound/wiki/Rewards): emeralds, Numismatics spurs, custom currency, reward pools, and level gifts.
- [Objective reference](https://github.com/VoidAnomaly/Taskbound/wiki/Objective-Reference): supported JSON types and requirements.
- [Datapacks](https://github.com/VoidAnomaly/Taskbound/wiki/Datapacks): apply overrides to one world.

The guides describe Taskbound 1.1.0. A server or modpack can change the catalog, payouts, progression and task limits.

Starcatcher replaces the entire vanilla Angler offer list with 30 tasks built around its fishing minigame, species, habitats, rarity, weight and perfect catches. All Starcatcher tasks are untimed. Farmer's Delight replaces 15 of Farmer's 30 tasks with crops, cutting-board work and freshly prepared food. The other 15 Farmer tasks remain available. Both integrations are optional; Farmer and Porter also have full vanilla-compatible catalogs. Existing accepted tasks retain their original requirements.

## Add a complete example

The customization pages share a **Village Watch** example. Create these four files below `config/taskbound/data/mytasks/`, then run `/reload` as an operator after all four are saved:

| File | Complete example |
| --- | --- |
| `task_givers/watch.json` | [Village Watch giver](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Givers#add-a-task-giver) |
| `task_categories/watch/starter.json` | [Starter category](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Givers#add-a-category) |
| `task_templates/watch/zombie_patrol.json` | [Zombie Patrol task](https://github.com/VoidAnomaly/Taskbound/wiki/Tasks#add-a-task) |
| `rewards/watch/emeralds.json` | [Two-emerald reward](https://github.com/VoidAnomaly/Taskbound/wiki/Rewards#add-an-item-reward) |

The [level gift file](https://github.com/VoidAnomaly/Taskbound/wiki/Rewards#intermediate-reputation-gifts) is optional. The example uses plain text, so it needs no translation pack. Its one task means the guild can offer only one distinct task until you add more.
