# AI tells

Patterns that make code recognizable as machine-written. Each also makes the code worse, which is the real reason to remove it.

## Code

- **Defensive clutter**: null checks on values that cannot be null, `isOnline()` checks on a player the caller just handed over.
- **Catch, log, continue**: `catch (Exception e) { log.error(...) }` and carrying on as if it worked. Recover for real or let it propagate.
- **Catching `Throwable` and returning `null`**, which hides even the failures that should crash.
- **Boolean ceremony**: `if (x) return true; else return false;`
- **Pyramids**: nested `if/else` instead of guard clauses.
- **Abstraction for one**: `ICooldownService`, `CooldownServiceImpl`, `CooldownServiceFactory` for a single class.
- **The wrong abstraction**: two similar blocks merged into one method with flags (`send(player, key, true, false, null)`).
- **Pattern names**: `PlayerManager`, `DataHandler`, `ConfigHelper`, `MessageUtils`.
- **Confetti packages**: a feature split into many tiny classes with near-identical names (`Home`, `Homes`, `HomeLimit`, `HomeLoader`, `HomeStore`, `PlayerHomes`), where nobody can tell from the list which one does what. Merge until each remaining name explains itself.
- **God classes**: one `GameManager` or a 1,500-line command class that does everything, with plain data classes around it.
- **Service locator**: the plugin object passed into every class so each can fetch whatever it wants.
- **Getter/setter reflex**: accessors for every field, `setBalance(getBalance() + x)` instead of `deposit(x)`.
- **Redundant API**: two names for one thing "for convenience", same-arity overloads.
- **Re-implementing the language**: `equals`/`hashCode` on a record, a hand-written `TriFunction`.
- **Magic numbers with an apology**: `1200 // 60 seconds` instead of a named constant.
- **Placeholders**: `// ... existing code ...`, `throw new UnsupportedOperationException("Not implemented")`.
- **Style drift**: an addition that ignores the file's indentation, `this.` usage or helpers.
- **Pointless temporaries**: `var result = compute(); return result;`.
- **Dead values**: locals, parameters, fields and imports that are never read.
- **Pasted handlers**: the same try/catch block in every method instead of one boundary.
- **Leaking internals**: `exception.getMessage()` shown to a player or client. Send a domain message, log the exception.
- **Hidden type errors**: raw types, unchecked casts or `@SuppressWarnings("unchecked")` covering a real type problem instead of fixing it.
- **Generics nobody needs**: type parameters on a class only ever used with one type.
- **Leftovers**: debug timers, a temporary `main`, scratch files and tests left in the diff.
- **Scope creep**: reformatting, renaming and "improving" code outside the task.

## Comments and docs

- Javadoc on everything, often one-line `/** */` restating the method name, added in one "docs" commit after the code.
- Class Javadoc on every class, written as a feature list: "An advanced leaderboard system that supports: ...".
- Every comment a full polished sentence of the same length, or, after being told to write short lowercase why-comments, every comment in the same shape.
- `@param` lines that repeat the parameter name, Javadoc that is only an `@return` line.
- Self-talk: comments that justify a decision instead of informing the reader (`// Blocking is fine here`, `// This is safe because ...`).
- Single-sentence Javadoc spread over three lines to dodge a "no one-liners" rule.
- Comments addressed to the requester: `// as requested`, `// Updated to use X`, `// New:`, `// Fixed:`.
- Abbreviated names: `ctx`, `e`, `p`, `cfg`, `mgr`.

## Steered but still uniform

Good rules applied mechanically become a pattern of their own: zero `var` in a whole module, every import perfectly sorted, every record with a perfect compact constructor, every comment the same density, withers written in sets for every field. Apply the rules where they help, not everywhere at once.

## Logs and build

- Narrating logs: "Starting to load kits...", "Successfully loaded all kits!"
- `log.error("Failed: {}", e.getMessage())`, which loses the stack trace.
- `website: https://github.com/` and `authors: [ contributors ]` placeholders in `plugin.yml`.
- The version declared twice in one build file.
- Emojis in CI step names (`🚀 Publish`).

## Writing

- A trailing -ing clause claiming a benefit: "..., ensuring thread safety", "..., improving readability and maintainability".
- AI vocabulary: delve, leverage, enhance, streamline, comprehensive, crucial, pivotal, showcase, foster, utilize, "serves as".
- "Not just X, but Y" framing, and lists forced into threes.
- Vague authority as justification: "following best practices", "industry standard", "clean architecture".
- Stacked hedges: "could potentially", "may help to".
- README headings in Title Case, a first sentence repeating the heading, lines about the document itself ("The table below shows").

Em dashes, middle dots, arrows, decorative symbols, "seamless" and "robust", bullet-list commit bodies, "This commit adds", a summary file nobody asked for, a chat reply announcing "production-ready code with best practices".

## Chat summaries

- Chatbot residue: "Great question", "I hope this helps", "Let me know if you would like me to...".
- Assurances nobody checked: "all existing functionality is preserved", "no breaking changes", "fully tested".
- A run-up ("Here is what I did:", re-explaining the task) and a closing "In summary" that repeats the list.
