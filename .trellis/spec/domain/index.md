# Domain Layer Guidelines

> Applies to: the `domain` module — **pure Kotlin/Java business logic**.
> No Android framework dependencies allowed here.

---

## Scope

This layer holds business rules, expressed as UseCases and domain models, plus
the repository *interfaces* that the data layer implements. It is the stable
core of the app: it knows nothing about Android, UI, networking, or databases.

Applies to code in:

- The `domain` Gradle module.
- Any pure business logic extracted out of `feature-*` or `data`.

---

## Pre-Development Checklist

Before writing code in this layer, confirm:

- [ ] **No Android import** — this file has zero `import android.*` / `androidx.*`.
- [ ] The behavior belongs to business rules, not to UI orchestration or data access.
- [ ] Repository dependencies are **interfaces defined in this module** (implemented in `data`).
- [ ] Inputs/outputs are domain models, not DTOs and not UI models.
- [ ] The UseCase does one thing; it is stateless.

---

## Quality Check

Before considering work done:

- [ ] `./gradlew :domain:testDebugUnitTest` (or the module's JVM test task) passes.
- [ ] No `android.*` / `androidx.*` imports anywhere in the module.
- [ ] No `kotlinx.coroutines.android` or `Dispatchers.Main` references (Main is an Android concern).
- [ ] Public API returns domain models or `Result`, never DTOs.

---

## Guidelines

| Guide | Description |
|-------|-------------|
| [UseCase Guidelines](./usecase-guidelines.md) | One responsibility, `invoke()` convention, interface deps |
| [Model Guidelines](./model-guidelines.md) | Domain models vs DTO vs UI model, immutability, mapping |

---

**Language**: All documentation should be written in **English**.
