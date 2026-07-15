# UseCase Guidelines

> How to write business-logic UseCases in the `domain` module.

---

## One UseCase, One Responsibility

Each UseCase represents a single business action. If a class is doing two
things, split it.

```kotlin
// Good — single action, invoke() convention
class LoginUseCase(
    private val authRepository: AuthRepository,   // interface, defined in domain
) {
    suspend operator fun invoke(email: String, password: String): Result<User> =
        authRepository.login(email, password)
}
```

Call site reads naturally: `loginUseCase(email, password)`.

---

## Depend Only on Interfaces

UseCases depend on **repository interfaces defined in the domain module**. The
data module implements them. This is what keeps domain Android-free and testable.

```kotlin
// domain module
interface AuthRepository {
    suspend fun login(email: String, password: String): Result<User>
}
```

Do **not** import concrete repository implementations, Retrofit services, Room
DAOs, or `Context` here.

---

## Stateless

A UseCase holds no mutable state between invocations. All input comes from
parameters, all output is returned. State lives in the ViewModel (presentation)
or the repository (data).

---

## Return Types

- Return a **domain model** or a `Result<DomainModel>` / sealed result type.
- Never return a DTO or a Retrofit `Response`.
- For flows of data, return `Flow<DomainModel>` — the mapping from DTO happens
  in the data layer, not here.

---

## Threading

Suspend functions must be main-safe from the caller's perspective, but the
UseCase itself does **not** pick a dispatcher tied to Android (`Dispatchers.Main`
is forbidden in domain). Dispatcher choice for IO belongs in the data layer.

---

## Forbidden Patterns

| Pattern | Why |
|---------|-----|
| `import android.*` | Breaks the pure-Kotlin contract of this layer |
| Depending on a concrete `XxxRepositoryImpl` | Inverts the dependency; couples domain to data |
| Holding mutable state in a UseCase | Makes behavior order-dependent and untestable |
| Returning DTOs | Leaks data-layer shape into business logic |

---

**Language**: All documentation should be written in **English**.
