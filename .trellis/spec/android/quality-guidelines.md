# Quality Guidelines

> Cross-module code standards enforced by ktlint / detekt / Android lint.
> These are the "never do this" rules. Layer-specific rules live in each
> layer's spec.

---

## Forbidden Patterns

| Pattern | Why | Instead |
|---|---|---|
| `!!` non-null assertion | Hides NPE risk, crashes at runtime | `?.`, `?:`, `requireNotNull(x) { "reason" }`, or restructure. Allowed only with a comment proving non-null. |
| `GlobalScope` | Unstructured concurrency, leaks | Lifecycle-bound scope (see [concurrency.md](./concurrency.md)) |
| `runBlocking` on main thread | Freezes UI | `suspend` + proper scope |
| `findViewById` | Verbose, unsafe, no null-checking | ViewBinding |
| Hardcoded user-facing strings | No i18n, no consistency | `strings.xml` / `getString()` |
| Blocking IO on main thread | ANR | `withContext(io)` |
| `printStackTrace()` / `System.out` | Not captured by log tooling | Project logger |
| Catching `Exception` / `Throwable` broadly | Swallows real bugs | Catch specific types; rethrow or handle deliberately |

---

## Naming

- Classes: `PascalCase`. Functions / properties: `camelCase`. Constants: `UPPER_SNAKE_CASE`.
- ViewModels end in `ViewModel`, UseCases in `UseCase`, Repositories in `Repository`.
- No Hungarian notation, no `m`-prefix on Kotlin fields.

---

## Lint / Static Analysis

- `./gradlew ktlintCheck detekt lint` must pass before commit.
- Do **not** add blanket `@Suppress` to silence a warning — fix it or justify with a comment.
- lint baseline: only add to the baseline for pre-existing debt, never for new code.

---

## Checklist

- [ ] No `!!` without a justifying comment.
- [ ] No `GlobalScope` / `runBlocking` on main / blocking IO on main.
- [ ] User-facing strings in resources.
- [ ] ViewBinding, not `findViewById`.
- [ ] `ktlintCheck detekt lint` all green.
- [ ] No new entries added to the lint baseline.
