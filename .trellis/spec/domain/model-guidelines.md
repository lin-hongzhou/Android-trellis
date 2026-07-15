# Domain Model Guidelines

> How to model business data in the `domain` module.

---

## Three Kinds of Model — Keep Them Separate

| Model | Layer | Purpose |
|-------|-------|---------|
| **DTO** | data | Wire/DB shape (Retrofit response, Room entity) |
| **Domain model** | domain | Business truth, framework-free |
| **UI model / state** | presentation | Exactly what the screen needs to render |

Do not let one type serve all three roles. A `UserDto` with nullable server
fields should not be what the UI renders, and should not be what business rules
reason about.

```kotlin
// domain module — clean, immutable
data class User(
    val id: UserId,
    val displayName: String,
    val email: String,
)
```

---

## Immutability

Domain models are immutable `data class`es. Use value types for IDs where it
helps (`@JvmInline value class UserId(val raw: String)`) to avoid mixing up
raw strings.

---

## Mapping Lives in Mappers

Conversions (DTO → domain, domain → UI) go in dedicated mapper functions/files,
not scattered inline across call sites.

- DTO → domain mapping: in the **data** layer.
- domain → UI model mapping: in the **presentation** layer.

```kotlin
// data module
fun UserDto.toDomain(): User = User(
    id = UserId(id),
    displayName = name.orEmpty(),
    email = email.orEmpty(),
)
```

---

## No Android / No Nullability Leaks

- No `android.*` types in domain models.
- Resolve server nullability at the mapping boundary — domain models should
  express business truth (a `User` has a `displayName`, even if the DTO's was
  null and defaulted to empty).

---

## Forbidden Patterns

| Pattern | Why |
|---------|-----|
| Reusing a DTO as the domain model | Couples business logic to the wire format |
| Scattering `.toDomain()` logic inline everywhere | Duplication; changes get missed |
| Nullable-everything domain models | Pushes null-handling into every consumer |

---

**Language**: All documentation should be written in **English**.
