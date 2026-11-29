# Modern Java

Opinions on top of what you already know about the language. Check the project's Java release first.

## Types

- Records for data carriers. Copy mutable inputs in the compact constructor. The compact constructor checks what holds for every instance; context-dependent checks belong where the input arrives.
- Behavior on a record is limited to derived values (formatting, computed fields, withers). Business operations go into the class that owns the process. A record with a dozen fields hides two concepts. Entities with identity that change over time are classes, not records.
- Make illegal states unrepresentable: `Ban(boolean banned, boolean permanent, @Nullable String reason, @Nullable Instant until)` becomes a sealed `BanState` with `NotBanned`, `Permanent(reason)` and `Temporary(reason, until)`. Null checks disappear and switches are checked for completeness.
- Sealed interfaces with records for closed sets, exhaustive `switch` with no `default`. Small closed types can nest their variants (`Result.Ok`, `Result.Err`).
- A `switch` that only maps a value to another value is often a field on the enum or an `EnumMap`.
- Many-field immutable records get a factory with defaults and withers (Lombok `@With` or hand-written, returning `this` when nothing changed).

## Construction

- Named static factories over overloaded constructors: `Rectangle.ofDimensions(4, 4)`, `Colour.fromHex("#fff")`.
- Builders only for many optional parts. Check state in the setter that breaks it, not in `build()`. Offer `toBuilder()` for copies with changes. A staged builder when some combinations are invalid.
- Null objects instead of `null` returns; a stateless one is an enum singleton.
- An expensive, rarely needed constant goes in a lazy holder class.

## Optional and null

- `Optional` as a return value only. Never `isPresent()` then `get()`, never `orElse(null)` followed by a null check.
- Parsers of user or file input return `Optional`; `flatMap(Optional::stream)` drops failures from a stream.
- `get(key, fallback)` returns a default, `require(key)` throws: let the verb carry the contract.
- No JSpecify, NullAway or `package-info.java` setup unless the project already has it. Mark the few nullable values with `@Nullable`. Type-use placement: `String @Nullable []` is a nullable array.

## Errors

- Precondition messages state the broken rule and the value. Preconditions return their argument, so validate and assign in one expression.
- Impossible checked exceptions become `AssertionError`, not a log line.
- Closing several resources: close all, rethrow the first failure, `addSuppressed` the rest.
- Error factories return the exception and the caller throws it.
- Lookup failures list what was tried.
- Every `@SuppressWarnings` gets its reason on the same line.

## Idioms

- Use the return value of `add` and `put` instead of a separate `contains`.
- `var` where the type is on the same line; spell it out when the right side hides it (`Duration remaining = cooldowns.remaining(player)`).
- A stream when it reads as a sentence, a loop for early exit, checked exceptions or several accumulators. Extract a named method instead of fifteen chained lambdas.
- `List.of`, `List.copyOf`, `Stream.toList()`, `getFirst()`/`getLast()` on 21+, `EnumMap`/`EnumSet`.
- `Instant`, `Duration` and an injected `Clock`, not `long` millis and `System.currentTimeMillis()`.
- Virtual threads for blocking I/O, not for CPU work, never pooled.
- Lenient parsing: exact form first, then what people actually type.
- Unnamed `_` for parameters you must declare but do not use (22+).
