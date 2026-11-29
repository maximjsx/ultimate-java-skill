# Architecture

How to structure a project so the next feature has an obvious place to go. For existing projects, follow their structure instead.

All of this scales down. A homes plugin of a few hundred lines is the plugin class, a `Homes` object that owns the data and its limits, a store, and the commands, in one package. The structure below is for projects that will grow into it, not a template to apply to everything.

## Start from the domain

Before writing the entry point, write down (in code) the nouns of the concept and what each one is responsible for. For a battle royale: `Arena` (where things happen, its spawn points and loot chests), `Round` (one match: its players, its zone, its lifecycle), `Zone`, `LootTable`, `PlayerStats`. For a hologram library: `Hologram`, its lines, who sees it, how it is updated.

Each of these is a class that owns its state and offers methods that mean something in the domain: `round.eliminate(player)`, `zone.shrinkTo(size, duration)`, `arena.isReady()`. Callers ask the object to do something; they do not pull its fields out and do the work elsewhere. Invariants live inside the object, so nobody can put it into a broken state.

Avoid the anemic split where data classes have only getters and setters and one `GameManager` does everything to them. That shape is what produces 1,500-line files.

## Grow in layers

1. Domain objects and their rules, with no platform code where possible. They are easy to test.
2. Storage and configuration behind small interfaces when there is more than one implementation, or a plain class when there is one.
3. Platform glue: listeners, commands, schedulers. Thin, translating events and input into calls on domain objects.
4. The entry point (`onEnable`, `main`) builds the object graph and registers things. It contains no logic.

Build these in order and keep each layer working before adding the next. Commit them as separate steps.

## Packages

Package by feature: `arena/`, `round/`, `loot/`, `stats/`, `command/`. Not by layer (`managers/`, `listeners/`, `utils/`). A feature package holds its model, its listener and its storage. Package-private is the default visibility inside a feature.

For a plugin that other plugins build on, split the build into an `api` module (interfaces, records, events, error types) and the implementation module. Other plugins compile against `api` only.

## Extension points

Design the obvious ones from the start, and only those:

- A registry the entry point fills: adding a kit, ability or game mode is one class and one `register(...)` line.
- A template method for a fixed flow with variable steps: a `final` method does the shared checks, an abstract method does the part that differs.
- A sealed interface when the set of cases is closed and known; a regular interface when others will add cases.
- A storage interface only when there are, or will clearly be, two backends.

## Size

A class does one job you can name without "and" or "manager". When a class or file becomes hard to hold in your head, split it along its responsibilities before adding more: a command with twenty subcommands becomes one class per subcommand group, a 1,600-line service becomes the three or four objects hiding in it. Many small, focused files that each read top to bottom beat two big ones. The other direction is a smell too: a 1,000-line plugin split into twenty files, half of them a single record or a three-line listener, is structure for its own sake. Scale the structure to the project. A tiny type used by one class is a nested `record` or `enum` of that class (`Homes.Home`, `Round.Phase`). Move it to its own file when a second class needs it or it grows real behavior. Several such types that belong together can get a subpackage, one is not worth it.

## Results and errors

Expected outcomes are values: an enum (`JoinResult.FULL`) or a sealed result type, mapped to a message at the edge. Error enums per feature (`ClanError.NAME_TAKEN`) keep codes and texts in one place. A `Result<Boolean, Error>` that only says "it worked" is a `Result<Void, Error>` or a plain exception. Exceptions are for bugs and broken environments.

## Lifetimes

Whatever starts something owns stopping it. A round, a GUI or a session registers its own listeners and tasks and cancels them in `close()`. Nothing leaks after the owner is gone, and there is no global list to clean up.
