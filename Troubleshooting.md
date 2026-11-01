# Troubleshooting

## A village has no Task Board

Boards generate with new vanilla villages. Installing Taskbound does not add pavilions to already generated chunks. Travel to new terrain or [craft a Task Board](https://github.com/VoidAnomaly/Taskbound/wiki/Getting-Started#find-or-craft-a-task-board).

If a newly generated vanilla village is missing one, note the Minecraft/mod version, seed, coordinates, village type, and other world-generation mods when reporting it. Those details help reproduce the placement.

## I cannot accept another task

The default limit is three active or completed-but-unclaimed tasks. Claim completed work or abandon an unwanted task at a board. Reputation increases available offers, not active capacity. Servers can change the limit.

## A task is not progressing

Check the selected task's exact requirements:

- Was the task accepted before the action?
- Is its current objective or phase active?
- Are the location, biome, time, weather, height, effects, and equipment correct?
- Does it require personally crafting, mining, fishing, or brewing rather than possessing an item?
- Does it need the same physical rod, weapon, crafted output, or structure?
- Has a timer expired or a survival restriction failed?

See [Task types and rules](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Types) for mechanic-specific details. For brewing, supply the final ingredient yourself and stay online through completion. For tracked fishing, use a qualifying rod when you cast. For hand-ins, inventory possession alone does not finish submission.

## Confirm is disabled in the hand-in screen

Finish non-hand-in objectives first. Fill every request slot with sufficient eligible items. Potion form, enchantments, and task-produced-item requirements can make otherwise similar items ineligible. The task must still be valid and unexpired.

If no hand-in screen opens for a custom task, check the [36-stack limit](https://github.com/VoidAnomaly/Taskbound/wiki/Tasks#item-hand-ins). Closing or canceling returns deposits; overflow may drop nearby when the inventory is full.

## I lost the journal

Craft another using one book, one feather, and one compass. The automatic first-login journal is a one-time grant.

## The reward currency did not change

Edit the active server TOML, not a client's copy. A valid custom currency overrides automatic Numismatics conversion. Invalid item IDs fall back to spurs or emeralds.

Currency settings affect newly generated rewards. Existing offers keep their payout until replaced, and accepted tasks keep it permanently. Fixed level gifts and non-emerald rewards are not converted. [Currency guide](https://github.com/VoidAnomaly/Taskbound/wiki/Rewards#currency).

## My JSON edit does not appear

Make sure you edited the server's active files and ran `/reload`. Check for a same-ID world datapack override. Inspect a new offer rather than a task already accepted before the edit.

If reloading reports an error, correct the named JSON or reference first. Common causes are trailing commas, wrong IDs, unsupported parameters, missing templates, or an empty category. A failed live reload intentionally retains the previous valid catalog.

## Deleted files keep returning, or a reset kept old tasks

Keep `.initialized` for deliberate deletions. Removing it restores missing defaults, but preserves existing modified files. A full default restoration requires moving the old definition folder aside, not merely copying over it. Back up first and follow [Restore clean defaults](https://github.com/VoidAnomaly/Taskbound/wiki/Configuration#restore-clean-defaults).

Configuration restoration does not erase saved reputation, gift claims, completed-task history, or accepted tasks. Those are separate player state.

## A removed guild left active tasks behind

This is intentional. Open the board's Active view and click the selected guild again for All active tasks. Saved work and rewards remain usable after a giver is removed; banked reputation is retained if the giver returns.

## A level gift is missing or cannot be claimed twice

Main levels 1, 5, 10, 15, and 20 unlock task tiers instead of giving an intermediate gift. Claim intermediate gifts at the board, not in the journal. Each guild/level gift is claimable once; changing or restoring its JSON does not reset an existing claim.

## Reporting another issue

Include your Taskbound, Minecraft, and NeoForge versions; what you did; what you expected; and what happened. Screenshots of the task's requirements and progress help. For a custom definition, include the relevant files and reload error. Review logs before sharing them and remove personal information.
