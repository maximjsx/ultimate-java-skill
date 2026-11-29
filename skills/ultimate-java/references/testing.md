# Tests

Follow the project's test style. Without one: JUnit 5 and AssertJ, test classes `final` and package-private.

- **Names state the fact**, so the list reads like a spec: `expiredCooldownAllowsClaim`, `parseRejectsUnknownUnit`, `http404Async`. No `test` prefix, no `should_when_then`. `@Nested` classes group by subject. `@DisplayName` is rarely needed.
- **One behavior per test.** Setup, action and assertion separated by blank lines, never labeled with `// Arrange` comments. Long setup goes into a small fixture or helper, not a base class hierarchy.
- **Parameterized tests** (`@CsvSource`) for tables of inputs and outputs.
- **Fixtures with defaults and withers**, so each test states only what matters: `TestKit.create().withCooldown(Duration.ofHours(1))`. Names obviously fake and memorable: a kit `starter`, a player `Notch`, not `test1`.
- **Exact assertions.** Pin error messages with `assertThatThrownBy(...).hasMessage(...)`; they are part of the API. Generated text (YAML, messages, source) is compared whole against one text block.
- **Real infrastructure over mocks:** `@TempDir` or Jimfs for files, `MockWebServer` or the JDK `HttpServer` on port 0 for HTTP, an injected `Clock` for time, small hand-written fakes for collaborators. Mock only what you cannot run. Code that reads an endpoint or a path from a constant cannot be tested this way, so take it through the constructor.
- **Async without sleeping:** `future.get(5, SECONDS)` or a latch with a bounded wait.
- **What to test:** domain rules, parsing, edge cases, anything that broke once. Not getters, not the framework. Platform code (Bukkit events) stays thin so the logic behind it can be tested without a server.
- Tests are committed together with the code they cover.
