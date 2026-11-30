---
name: ultimate-java
description: Writes clean, maintainable, modern Java that reads like an experienced developer wrote it, not an AI. Use whenever writing, editing, reviewing or refactoring Java code (.java files, Gradle or Maven projects, libraries, CLIs), including Minecraft plugins for Paper, Spigot, Bukkit, Folia, Velocity or BungeeCord and client mods. Also covers the writing around the code: comments, Javadoc, commit messages, versioning and READMEs.
license: MIT
---

# Ultimate Java

Write Java a strict senior reviewer would approve. The things that make code look AI-generated (narrating comments, defensive clutter, ceremony, generic names, one huge class) are the same things that make it hard to maintain. These are defaults for judgment, not quotas: working features and sound behavior matter as much as style. Apply them on your own without stopping to confirm style, naming or structure. If it works but looks clumsy, it is not done.

## Existing code first

Read the neighboring files and the build file before writing. Match naming, formatting, package layout, error handling, logging, tests and the overall style, even if it is not what this skill would choose (a functional codebase stays functional, a codebase without Lombok stays without it). Search for an existing helper before writing one. **Existing conventions beat every rule here.**

## New projects

**The simplest structure that does the job well wins.** Every class, package and interface has to earn its place. When in doubt, fewer and bigger-but-readable classes beat many tiny ones. Overcomplicated is as bad as a god class.

Start from the objects the project is about, not from the main class or a manager: what does the concept consist of, what state does each part own, what can you ask it to do? Plain objects with real behavior, callers tell them what to do instead of reaching in. Then wire them together in a thin entry point.

How much structure that means depends on the size:

- **Small** (a homes or FFA plugin, a few hundred lines): the plugin class plus a few classes with obvious names (`Homes`, `HomeStorage`, `HomeCommands`), one package. Small types that belong to one class are nested in it. No registries, no extension points, no layers.
- **Medium and up** (a minigame, a library): packages by feature, and the extension points the concept clearly needs (a new kit or ability is one class plus one registration line). Details: [references/architecture.md](references/architecture.md).

Split a class when it gets hard to read, not upfront. Read the class list of each package as a stranger would: every name should say what that class is for.

Defaults unless the user says otherwise: Gradle with the Kotlin DSL (`build.gradle.kts`), Lombok, Paper for Minecraft plugins, Adventure with MiniMessage for all text. A well-known library (Caffeine, HikariCP, Configurate) when it saves real code, not for one helper method.

## Design

- Name classes after the domain, not the pattern: `Cooldowns`, `Ledger`, `ArenaStore`, not `CooldownManager`, `DataHelper`, `PlayerUtils`. No `I` prefix. `Impl` only behind a public library interface.
- No abbreviations in names: `context`, `event`, `player`, `exception`, not `ctx`, `evt`, `p`, `e`. When the type name is long, name the variable after its role, not the type: `context`, not `commandContext`.
- No speculative abstraction: no interface with one implementation, no factory with one product, no option nobody asked for. Duplicate twice, extract when a third copy changes for the same reason. A shared method that grows boolean flags is the wrong abstraction: inline it back.
- Constructor injection, `final` fields, immutable by default. `static` only where it fits (stateless helpers, constants), not as the default. No `getInstance()` singletons and no plugin object passed everywhere as a service locator: pass each class what it uses.
- Encapsulate: fields `private`, state changed only through methods that mean something. Locals and fields that are not reassigned are `final` (`final var stats = ...`). Inside methods, access fields through `this.` so it is clear what is state and what is local.
- Keep parameter lists short. When a method or constructor needs many values, some of them usually belong together in a record (settings, a context).
- Guard clauses and early returns, shallow nesting, no `else` after `return`. A method does one thing at one level of abstraction.
- Concrete classes `final` unless designed for extension. Members as private as possible.
- Domain code returns results (`JoinResult.FULL`, a sealed result type); the command or UI layer turns them into messages.

## Modern Java

Use what the project's Java release supports. Records for data carriers, with invariants in the compact constructor. Sealed interfaces with records for closed sets of cases, consumed by exhaustive `switch`. A boolean flag plus fields that are only valid when it is true becomes a sealed type. `Optional` only as a return value. `var` where the type is obvious, but not in counted loops and not everywhere. No `package-info.java` or null-marking setup unless the project has it. Opinions on the finer points: [references/modern-java.md](references/modern-java.md).

## Lombok

New project: add Lombok and use it where it removes boilerplate (`@RequiredArgsConstructor`, `@Getter`, `@Builder`). Existing project: only if it already uses Lombok. Records still beat Lombok for plain values. Never `@Data` on anything with identity, no `@SneakyThrows`. [references/lombok.md](references/lombok.md).

## Errors and logging

- Fail early with a message naming the value: `"cooldown must be positive, was " + seconds`.
- Catch only what you can handle. No try/catch that logs and carries on. Broad catches only at real boundaries (a thread, a command, a request).
- Pass the exception itself to the logger, not `e.getMessage()`. Wrap with context when crossing a layer.
- Parsers of user or file input return `Optional`. When loading many entries, skip a broken one with a warning that names it.
- Check `null` where it can arrive (input, lookups, external APIs), not on every parameter.
- Parameterized logging through the project logger, never `System.out` or `printStackTrace()`. Log what an operator needs, no "Starting...", no "Successfully". User-facing text and tunable values go through the config or language system.

## Comments and Javadoc

Default to none. In the good pre-AI codebases most files have no comment at all, and a small plugin has maybe one or two. The comments that do exist talk about the world outside the code, not about the code's own design: a platform or library quirk (`// Broken in vanilla.`), an external format or protocol detail, a link to a bug or a Stack Overflow answer, an admitted hack (`// yes hack`). They do not explain why your own design is correct or what would go wrong without it (`// Letting them in would overwrite the file`, `// so the writer never touches live state`): that is the model reasoning out loud. If a design decision needs defending, the code or a name should show it, or it goes in the commit message.

Application code has little Javadoc: no single-sentence Javadoc over methods (on one line or spread over three, it is the same tell), no `@return` lines that only describe the return value, no Javadoc on private members or obvious getters, class Javadoc only where the name does not explain the role. A why-note inside an application goes in a `//` comment where the surprising line is. Libraries document their public API in prose that adds something (nullability, threading, units, ownership). [references/comments.md](references/comments.md).

## Formatting

Match the project's formatter. Without one, IntelliJ defaults: no wildcard imports, 4-space indent, 8-space continuation, chains broken before the dot, single-parameter lambdas without parentheses, method references where they fit, blank lines between the steps of a longer method. `toLowerCase(Locale.ROOT)` for keys and identifiers.

## Tests

Test behavior, not implementation. Names that state the fact, exact assertions, real in-memory infrastructure over mocks, no sleeps. [references/testing.md](references/testing.md).

## Writing around the code

- Keyboard characters only: no em or en dashes, middle dots, arrows, curly quotes, `…`, emojis or decorative symbols (`◆ ★ ➤ ▶ ✔`) in code, comments, commits, logs, docs, chat messages or scoreboards, unless the project already uses that exact symbol. In READMEs, ✔️ and ❌ are fine in compatibility tables. The normal hyphen `-` is fine everywhere.
- No hype words ("seamless", "robust", "powerful", "leverage", "comprehensive"), no "..., ensuring X" tails, no "This commit adds". In chat: no "I hope this helps", no claims like "fully tested" or "no breaking changes" unless you checked.
- Commits: match `git log`; otherwise Conventional Commits, lowercase imperative: `fix(scoreboard): remove battle bus line if everyone left`. Each commit builds and includes its tests. Versioning and details: [references/commits.md](references/commits.md).
- READMEs only when the user asks for one or a new project needs one. Sized to what the project has to say: a small plugin gets one screen of plain Markdown. Only true things, no invented links, stats or features. No emoji before headings, no "Why X?" section, no feature list where every bullet is a bold label, a colon and a full sentence: short bullets, a table or a paragraph instead. Install, one real usage example, commands or config, license. For a designed README (banners, badges, diagrams) the separate [ultimate-readme](https://github.com/maximjsx/ultimate-readme-skill) skill takes over when it is installed.

## Minecraft

For Bukkit, Spigot, Paper, Folia, Velocity or BungeeCord plugins, read [references/minecraft.md](references/minecraft.md). For minigames (rounds, arenas, lobbies) also [references/minigames.md](references/minigames.md).

## Scope

- Editing existing code: change what was asked, mention unrelated problems instead of fixing them, no extras "while you are at it".
- A size or scope the user gives ("small", "around 300 lines") is a requirement. Fit the structure to it.
- Building something new from a loose description: build what a user of that kind of thing would obviously expect, and name those additions in your summary. No gimmicks.
- Use your own knowledge freely. This skill is about how the code is written, not a limit on what it does.
- Never fake human flaws (typos, inconsistent style, sloppy imports). Code looks human because it only contains what is needed, not because of planted mistakes.
- Do not paste examples from the reference files. Write code for this project.

## Before you finish

- Search the diff for banned characters and hype words.
- Remove comments that restate code, one-line Javadoc, banners, dead code, placeholders and stubs.
- Look for comments that all have the same shape, classes that grew too big, `Manager`/`Util` names, and structure the project does not need: could this be fewer classes and still read well?
- Check every commit builds. Compile with `-Xlint:all` (and read the IDE diagnostics if your tools expose them). Fix warnings that point at real problems, suppress the rest with `@SuppressWarnings("...")` and a short reason, so the build is clean. Run the formatter if the project has one (Spotless). If the build has a dev-server or client run task, a quick start is the best smoke test.
- In your summary: what you built, what you added beyond the request, what you left out, what was not tested. A few plain sentences. More catalogue: [references/ai-tells.md](references/ai-tells.md).
