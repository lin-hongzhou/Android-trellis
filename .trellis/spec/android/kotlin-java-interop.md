# Kotlin / Java Interop Guidelines

> This project mixes Kotlin and Java. The boundary between them is where most
> null-safety bugs and awkward APIs come from. Read this before writing code
> that will be called across the language line.

---

## The Core Problem: Platform Types

When Kotlin calls an unannotated Java method, the return type is a **platform type** (`String!`).
Kotlin does **not** enforce null checks on it, so a `null` from Java can crash later with no compile error.

**Rule**: Annotate every Java API that Kotlin consumes.

```java
// Bad — Kotlin sees String! and can dereference a null with no warning
public String getName() { return name; }

// Good — Kotlin sees String? and is forced to handle null
@Nullable public String getName() { return name; }
@NonNull  public String getId()   { return id; }
```

Use `androidx.annotation.Nullable` / `@NonNull` (or JetBrains annotations) consistently on:
- method return types
- method parameters
- fields exposed to Kotlin

---

## Exposing Kotlin to Java

Kotlin generates Java-unfriendly signatures by default. Add interop annotations when a
Kotlin declaration is called from Java:

| Annotation | When to add |
|------------|-------------|
| `@JvmStatic` | `companion object` / `object` function or property that Java should call as a static |
| `@JvmField` | Property Java should access as a plain field (no getter/setter) |
| `@JvmOverloads` | Function with default args that Java needs multiple arities of |
| `@JvmName("...")` | Rename a function whose Kotlin name is illegal or ambiguous in Java |
| `@Throws(IOException::class)` | Kotlin function whose checked exception Java must `catch`/declare |

```kotlin
class TokenStore {
    companion object {
        @JvmStatic fun create(context: Context): TokenStore = ...
    }
    @JvmOverloads fun refresh(force: Boolean = false) { ... }
}
```

---

## suspend / Flow across the boundary

Java cannot call `suspend` functions or collect a `Flow` directly. Do **not** leak coroutine
types into Java-facing APIs. Provide a callback or future bridge instead.

```kotlin
// Kotlin-internal suspend API stays suspend.
suspend fun fetchUser(id: String): User = repository.getUser(id)

// Java-facing bridge: expose a callback or ListenableFuture / CompletableFuture.
@JvmOverloads
fun fetchUserAsync(
    id: String,
    scope: CoroutineScope,
    onResult: (Result<User>) -> Unit,
) {
    scope.launch { onResult(runCatching { fetchUser(id) }) }
}
```

If Java code is the caller, prefer exposing `ListenableFuture` (Guava / `kotlinx-coroutines-guava`)
or a plain callback interface — never a raw `Continuation`.

---

## Forbidden / High-Risk Patterns

- **Do not** consume a Kotlin `data class` `copy()` or component functions (`component1()`) from Java — they are unusable/brittle. Give Java a builder or explicit getters.
- **Do not** expose Kotlin `internal` declarations expecting Java visibility — `internal` compiles to `public` with a mangled name; Java can technically see it but must not depend on it. Mark truly-shared API as `public`.
- **Do not** return a Kotlin `Unit`, `Nothing`, or unmangled inline-class type to Java.
- **Do not** rely on Kotlin default arguments from Java without `@JvmOverloads`.

---

## Checklist Before Crossing the Boundary

- [ ] Every Java method Kotlin calls is `@Nullable`/`@NonNull` annotated.
- [ ] Every Kotlin declaration Java calls has the right `@Jvm*` annotation.
- [ ] No `suspend`/`Flow`/coroutine type appears in a Java-facing signature.
- [ ] Platform types (`T!`) reaching Kotlin are explicitly null-checked at the boundary.
