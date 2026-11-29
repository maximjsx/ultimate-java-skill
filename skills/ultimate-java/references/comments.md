# Comments

A comment is a debt: it has to stay true while the code changes. In well-kept codebases they are rare in ordinary code and more frequent in genuinely hard code (concurrency, protocols, algorithms), where each one explains something. AI code is recognizable when every block has a neat explanatory sentence, hard or not.

The test: would a competent reader who can see this code be surprised or misled without the comment? If not, leave it out.

## What earns a comment

Comments in the good pre-AI codebases are about things outside the code, which a reader cannot know from the source:

- A platform or library quirk: `// Broken in vanilla.`, `// paper fires this twice for offhand clicks`
- An external fact: a protocol detail, a server that rejects a request without a header, a client limit.
- A link: the bug report, the Stack Overflow answer, the spec section the code follows.
- A format or unit the type does not show, above a parser: `// world:x:y:z[:yaw:pitch]`
- A value that must stay in sync with another file.
- An admitted hack or something that looks wrong on purpose: `// yes hack`, `// Kept as ShowOwnTagMod, renaming it resets everyone's settings.`
- Provenance: where an algorithm or port came from.
- In genuinely hard code (a concurrent cache, a protocol state machine), a design comment at the top or a signpost per phase.

Not a comment: why your own design is correct, what would break without a line you wrote, which thread something runs on, why an ordinary choice is fine. That is reasoning, and reads as such. Make it visible through names and structure, or put it in the commit message.

## Voice

- Match the file: some codebases write `// Broken in vanilla.`, others `// a trap in mid-air would never be stepped on`. Pick what the file uses and keep it, also across sessions.
- Short, plain words, the way you would say it to a colleague.
- Above the line it explains, `//` inside code.
- Not every comment in the same shape. If three comments read like a template ("X, so Y"), rewrite or delete two.
- Rename or extract a method instead of commenting what code does. A long method split by comments wants to be several methods.
- Write for the next developer, not for yourself. `// Blocking is fine here: the server is still starting`, `// Letting them in would overwrite the file on the next save` and `// Serializes on the calling thread so the writer never touches live state` are the model thinking out loud. Delete them.
- A named catch variable (`catch (NumberFormatException notANumber)`) can replace a comment.

## Never

Comments that restate the line, step narration, banners and section labels (also as `/** TNT Balloons */`), IDE template leftovers, changelog notes, commented-out code, `// TODO: implement` for something you could implement now. A TODO has a reason or a ticket.

## Javadoc

**Applications** (plugins, servers, bots) have little. No one-line `/** */` over methods: a reason for a method goes in a `//` comment inside it, at the surprising line, or nowhere if the name says enough. No Javadoc on private members, obvious getters, overrides, tests, no `@author`. Class Javadoc only where the name does not explain the role or to say why the class exists, which is a minority of classes. Units and ranges go into names and types (`radiusBlocks`, `Duration`), not `@param` lines.

**Libraries** document their exported API: nullability, thrown exceptions, threading, units, who owns returned objects, `@since`. Write prose that adds something, as a normal multi-line block, with `@param` and `@return` only where they say more than the name. With Lombok, a Javadoc on a `@Getter` field becomes the getter's Javadoc. If a lint rule demands Javadoc everywhere, write the one sentence that says something, never filler like "Gets the name".

Deprecation says since when, what to use instead and when it goes: `@deprecated since 4.2.0, use {@link #progress()}. Removed in 5.0.0.` with `@Deprecated(since = "4.2.0", forRemoval = true)`.

## Drift

The worst comment is a wrong one. When you change code, read the comments around it and fix or delete them in the same change.
