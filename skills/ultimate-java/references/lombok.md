# Lombok

New projects get Lombok from the start (`compileOnly` and `annotationProcessor`, plus a `lombok.config` with `config.stopBubbling = true` and `lombok.addLombokGeneratedAnnotation = true`). Existing projects only if they already use it.

Records beat Lombok for plain values. Lombok is for classes that cannot be records: services with injected dependencies, classes with mutable state, builders with many optional parts. Well-kept codebases mostly use constructor annotations and withers, almost never bean annotations.

## Good uses

- `@RequiredArgsConstructor` for constructor injection.
- `@Getter` on the class or on the fields callers need. In a library, a Javadoc on a `@Getter` field becomes the getter's Javadoc.
- `@AllArgsConstructor(access = AccessLevel.PRIVATE, staticName = "of")` for a named factory.
- `@Delegate` in a forwarding base class, so decorators override only what they change.
- `@With(AccessLevel.PRIVATE)` behind domain methods: Lombok copies, the public API speaks the domain.
- `@Builder` on a private static factory, with `@Singular` for lists, when the object is assembled from many parts.
- `@UtilityClass` or a `final` class with a private constructor, whichever the codebase uses.

## Avoid

- `@Data` on anything with identity. `@Value` where a record works.
- `@SneakyThrows`: it hides a checked exception from the caller.
- `@FieldDefaults`: readers see what looks like package-private mutable fields. Write `private final`.
- `@Getter @Setter @With` stacked on every field, or `@Getter` on fields of a class that already has it.
- `@Builder` on a class with three fields.
- `@Setter` on anything that should be immutable.
