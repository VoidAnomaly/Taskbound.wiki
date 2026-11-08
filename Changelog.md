# Taskbound 1.1.0

For Minecraft 1.21.1 and NeoForge 21.1.242 or newer. Requires Java 21. Update both the server and connecting clients.

## Guilds and tasks

- Added **Porter**, with 30 tasks through tier 5. Deliver parcels, collect supplies, bring back receipts and complete multi-stop circuits. Higher tiers include fragile cargo and Nether/End routes.
- Renamed **Gathering to Farmer** and replaced its default mining and gathering tasks with 30 tasks focused on crops, food and ranching. Harvest crops, milk cows, shear sheep, breed animals and collect honey. Farmer now uses an iron hoe icon. Existing reputation and accepted Gathering tasks carry over.
- Added built-in **Starcatcher** integration. When installed, 30 Starcatcher tasks replace the vanilla Angler list. Objectives include species, habitats, rarity, weight and perfect catches. All Starcatcher tasks are untimed to account for its slower, more demanding fishing.
- Added built-in **Farmer's Delight** integration. When installed, 15 Farmer tasks are replaced with tasks for its crops, cutting board, cooking pot and meals. The other 15 Farmer tasks remain available.
- The selected catalog now contains **210 tasks across seven guilds**, with 30 tasks per guild through tier 5 and 14 one-time finales. There are **47 timed tasks**, or **42 with Starcatcher installed**. Optional replacements do not increase the selected task count.
- Balanced payments for the new catalogs. Ordinary same-dimension Porter routes also reward travel distance. Existing emerald, Numismatics spur and custom-item currency settings apply.

## Deliveries and navigation

- Porter can use nearby registered boards without requiring you to visit each one first. Boards are discovered when their chunks load; searching for a route does not generate unexplored terrain. Starter routes use boards 256–768 horizontal blocks apart.
- Added a custom **Delivery Compass** that points to the next assigned board, updates at each stop and is removed when the task ends. It spins outside the target dimension. Lost guides are not automatically replaced.
- Added automatic delivery waypoints with **Xaero's Minimap**. They follow the current stop and can be disabled with `ui.porter_xaero_waypoints`. World Map alone uses the compass fallback. The compass is always supplied.
- Parcels now use cardboard boxes with varied warm colors and top-face postage stamps: **green for the Overworld, red for the Nether and purple for the End**. Tooltips show the delivery board's X/Z coordinates.
- Journal details show assigned stops, delivery actions and fragile-cargo allowances. Completing the final assigned stop pays the route reward automatically.
- Added `tasks.porter_allow_teleportation`, disabled by default. Ordinary portals work for dimension routes once the required portal travel has been established.

## Nether and End pavilions

- Added standalone Task Board pavilions on dry Nether cave floors below the bedrock roof. Their random placement uses **23-chunk spacing**, roughly two-thirds of vanilla village spacing.
- Added pavilions on substantial outer End islands with **85-chunk spacing**, 2.5 times vanilla village spacing.
- Nether pavilions use polished basalt pillars, Nether brick slabs and walls, blackstone ground and a soul lantern.
- End pavilions use purpur pillars, End stone brick slabs and walls, End stone ground and an end rod.
- Each pavilion retains the 7×7 footprint and contains one Task Board. Terrain and biome checks can make the actual gaps larger. **These structures appear only in newly generated chunks.**

## Custom tasks and compatibility

- Kill objectives can require a specific damage type or damage-type tag, including explosion-only kills. Configured restrictions appear in the board and journal.
- Improved recognition of player-owned projectiles, primed TNT and weapon information supplied by modded damage sources. Kills still need player attribution; anonymous damage is not assigned to a nearby player.
- Some orbital-weapon and missile damage paths do not retain an owner. This update does not provide complete compatibility with Orbital Railgun: Renewed or Project: Explosive.
- New default content is added through a one-time update. Edited definitions, accepted tasks and saved progress are preserved. Customized guild/category lists may need a manual merge to use the new catalogs; see [Configuration](https://github.com/VoidAnomaly/Taskbound/wiki/Configuration#restore-clean-defaults).

## Wiki

- Updated the player and customization guides for 1.1.0.
- The [full task catalog](https://github.com/VoidAnomaly/Taskbound/wiki/Task-Catalog) now includes what each task requires, including multi-step objectives and restrictions, alongside its tier, timer and reward information.
