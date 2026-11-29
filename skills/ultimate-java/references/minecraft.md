# Minecraft plugins

You know the platform APIs. These are the decisions that separate maintainable plugins from the usual ones.

## Target

Read the platform and version from the build before writing code. `api-version` is the oldest version you support. No Paper-only API in a Spigot plugin. A `paper-plugin.yml` has no `commands:` section, commands go through Brigadier. Declare `folia-supported` only when every task really runs on the right scheduler.

## Threads

- Nothing slow on the main thread: databases, HTTP, file writes, profile lookups, `join()`/`get()` on futures, loading worlds. Nothing from the Bukkit API off it.
- Do the slow part on one shared I/O executor with a timeout, then hop back with `getMainThreadExecutor(plugin)` (or the right Folia scheduler) to touch the world. After the hop, look the player up again by UUID: they may have left.
- An async callback re-checks that the state it was started for still holds (the same round, the same session), not only that the player is online.
- Storage backends are plain blocking code. One class turns them into futures, so threading lives in one place and backends stay easy to test.
- Snapshot on main, write off main: build the plain data (a string, records) on the main thread and hand only that to the I/O thread. A single-thread executor per file keeps writes in order.
- Write files atomically: temp file, keep a `.bak`, then move. A file that fails to parse is never overwritten with an empty one.
- If a lookup is already in flight, do not start it again.
- Never touch blocks or containers in unloaded chunks: load them with `getChunkAtAsync` and continue on the right thread.
- Name your threads. In `onDisable` the scheduler no longer runs tasks: flush saves directly, shut the executor down with a bounded wait, close pools last, restore the interrupt flag.

## Wiring and structure

- The plugin class builds the object graph in `onEnable` and passes each class what it needs. No static `getInstance()`, no plugin object passed everywhere as a service locator. If a static holder is unavoidable (an API for other plugins), name it honestly and set it once.
- Package by feature. One listener per feature. Platform code (listeners, commands) stays thin and calls domain objects.
- Extension points are registrations: a new kit or ability is one class and one `register(...)` line.
- A plugin other plugins build on gets a separate `api` module.

## Caching

Cache what rarely changes and is slow to get (UUID and name lookups, skin and profile data, parsed config) with an expiry, keyed by UUID. Never block a hot event handler on a cache miss.

## Other plugins

Optional integrations are `softdepend`: check the plugin is present before touching any of its classes, and that a service provider (Vault economy) is not null. Never call `Bukkit.reload()` and do not promise that `/reload` is safe.

## Player data

Key by `UUID`, never keep `Player`, `World`, `Entity` or `Location` in long-lived fields (store the world name). Load in `AsyncPlayerPreLoginEvent` or async on join, remove on quit, save async, batch periodic saves, flush on disable.

## Events

`ignoreCancelled = true` unless you handle cancelled events on purpose. A non-default priority gets a comment with the reason. `MONITOR` only reads. Hot events (`PlayerMoveEvent`, physics, damage) exit as early as possible, for example on `!event.hasChangedBlock()`.

## Text

Adventure and MiniMessage, no legacy color codes in new code. Texts come from a language file. Player input goes in as an unparsed placeholder, or players can inject tags. Message keys as an enum, so a typo fails to compile. Bundle defaults in the jar and merge the file over them, so a missing key shows the default text. No decorative unicode in messages or scoreboards unless the project already uses it.

## Config

- Read once into a typed record on enable and on reload, convert to real types (`Duration`, `Material`) on load, put units in the keys (`hiding-seconds`). Never `getConfig()` in event handlers.
- Validate on load with a message naming the key and value. A fallback for a bad value is logged, never silent.
- In files with many entries (kits, holograms, warps), skip a broken entry with a warning instead of failing the whole file.
- When the format changes, migrate old files with a small versioned step per change instead of breaking them.
- Optional: environment variables override file values for container setups; mask secrets when logging.

## Commands

Brigadier on modern Paper, with real argument types and suggestions. Otherwise subcommands described once as data (usage, argument count, players only, handler), so shared checks live in one place. Expected user mistakes can throw a small stackless exception carrying the reply, caught once at the command boundary, so handlers read top to bottom without an error branch after every check. Domain code returns results and the command renders them.

## Lifetimes

Whatever opens something (a round, a GUI, a hologram) owns its listeners and tasks and cancels them in `close()`. A repeating task can cancel itself through its own handle. A cooldown check that consumes the cooldown does both in one call (`tryUse`), with a read-only `isReady`.

## Persistent data and build

- `PersistentDataContainer` for small metadata on items and entities, `NamespacedKey` constants created once. Never change a key's value type after release. Larger or queryable state goes in storage. No NBT reflection, no lore parsing.
- `compileOnly` for the server API and other plugins, shade and relocate only real libraries. The `plugin.yml` version comes from the build. Keep the declared `api-version` and the compiled API version together.
- Client mods: read the loader, Minecraft version and mappings from `gradle.properties`. Client-only classes are only referenced from the client entrypoint, a side check does not stop a dedicated server from loading them. Mixins get a project prefix on added members, `@Unique` on fields, and the smallest injection that works.
