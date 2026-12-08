---
name: java-team-standards
description: Apply team Java style, Elegant Objects design, and JVM testing standards when writing, modifying, or reviewing Java code or JVM tests.
whenToUse: When the user asks for Java implementation, refactoring, code review, or JVM test work and repository instructions do not override these standards.
---

# Java Team Standards

Repository instructions take precedence over these defaults.

## Java Code Style

Follow the Google Java Style Guide:

- 2-space indentation, no tabs
- 100-character column limit
- K&R braces, always — including single-statement blocks
- No wildcard imports; static imports only for test utilities (AssertJ, Mockito)
- Javadoc on all public classes and methods

Never use 4-space indent and never omit braces.

## OOP Design

Follow **Elegant Objects** (Yegor Bugayenko) principles:

- **No utility classes.** No `XxxUtils` / `XxxHelper` holding `static` methods. Model the
  concept as an object with behaviour: not `PathUtils.toAbsolute(tenant, path)` but
  `scope.absolute(path)`.
- **No getters/setters.** Objects expose behaviour, not data. The one exception is a bean a
  framework reflects over (JPA entities, `DataTable`/`TableFormat` bindings) — keep the
  accessors, state in a comment that the framework requires them, and move the behaviour
  into a separate object.
- **No NULL.** Replace a nullable value with a polymorphic null-object, or `Optional` at a
  boundary. "No tenant" is a `WholeTree` object, not `null`.
- **Polymorphism instead of boolean flags.** An `if (mode.isEnabled())` repeated across call
  sites becomes two implementations of one interface, chosen once at construction.
- **Name objects for what they are, not what they do.** Avoid "-er" doer names (Manager,
  Helper, Translator, Validator, Parser). Prefer `TenantOf`, `Isolation`, `WithinTenant` —
  the Cactoos style (`TextOf`, `LengthOf`).
- Small, immutable objects; `final` fields; constructors assign only, no logic.
- Fail fast: reject bad arguments in the constructor rather than returning a sentinel.

Alongside these:

- Prefer composition over inheritance. Only extend abstract classes or implement
  interfaces — **never extend a concrete class**. Flag any design that does.
- Constructor injection with `final` fields.
- Layer cross-cutting concerns (logging, caching, metrics, retry) via the Decorator
  pattern rather than modifying core classes.
- Reach for Strategy, Factory, Builder, Observer, and Command where they fit — as objects,
  not as static factory methods.
- SOLID: single responsibility; open/closed via interfaces + decorators; Liskov
  substitution; interface segregation; dependency inversion.

When proposing new classes or refactors, default to composition and decorator wrapping.
Before writing a class, ask whether it is a bag of statics or a bag of data — if it is,
redesign it as an object with behaviour.

## Testing (JVM)

- JUnit 5 with `@ExtendWith(MockitoExtension.class)` — never `Mockito.openMocks`
- AssertJ for all assertions — never JUnit's `assertEquals` / `assertTrue`
- BDDMockito style: `given(...).willReturn(...)`, not `when(...).thenReturn(...)`
- `SoftAssertions.assertSoftly` when verifying multiple properties
- AAA structure: Arrange / Act / Assert

Naming: short, simple method names (e.g. `processAliasesNullInput`), plus a
`@DisplayName("human readable description")` on every test method to convey intent.

Independence:

- No shared mutable static state between tests
- Each test sets up its own fixtures
- All tests must be safe for parallel execution (see `junit-platform.properties`)

Coverage: 80% line minimum; 100% on critical paths (domain, payment, auth).
