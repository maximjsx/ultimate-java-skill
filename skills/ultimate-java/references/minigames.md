# Minigames

A round borrows the world and the players and gives both back exactly as it found them. What players of a minigame expect, even if nobody listed it:

- **Structure:** an `Arena` (static setup: spawns, chests, bounds) and a `Round` (one match: players, phase, zone, its own listener and tasks). The round's phases are a sealed type or an enum with clear transitions. Several arenas run as independent rounds; two arenas never share a world border.
- **World rollback:** keep the `BlockState` from before every change (placed, including what it replaced and both halves of doors and beds, broken, burnt, exploded, bucket fill and empty) and restore in reverse order. Setting placed blocks to air loses the grass underneath.
- **Cleanup:** dropped items, arrows, XP orbs and fireworks are removed and filled chests emptied before the next round.
- **World settings:** a changed gamerule, border or time is saved and put back. For a single respawn call `player.spigot().respawn()` instead of changing `IMMEDIATE_RESPAWN`.
- **Player state:** save inventory, armor, location (as world name and coordinates), game mode, health, food, XP, effects, flight and fire ticks; restore all of it, falling back to the main spawn if the world is gone.
- **Command lock:** alive players get an allow list of commands, so `/home` or `/spawn` cannot take them out of the round and stall it forever.
- **Quitting** counts as dying: drop the loot where they stood, then restore their snapshot.
- **Lobby:** no damage, no hunger, void falls put back on the spawn.
- **Expected features:** grace period, more than one arena, a shorter countdown when the arena fills up, a setup command that lists what is still missing, spectators after death.
- **Async callbacks** check that their round is still the one running before they teleport or change anything.
