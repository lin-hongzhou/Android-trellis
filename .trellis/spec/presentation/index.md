# Presentation Layer Guidelines (MVVM: View + ViewModel)

> Applies to: UI code in `feature-*` modules and `app`.
> The View renders and forwards; the ViewModel holds state and logic. No business rules here.

---

## Applies To

- `Activity` / `Fragment` (and Compose screens if introduced)
- `ViewModel` classes
- UI state models (`UiState`, sealed classes)
- ViewBinding / DataBinding usage
- Navigation and one-time UI events

Does **not** apply to: business rules (→ `domain/`), data/network/DB (→ `data/`).

---

## Pre-Development Checklist

Before writing presentation code, confirm:

- [ ] Does state live in the **ViewModel**, not the View? (No mutable UI state stashed in Activity/Fragment fields.)
- [ ] Is data flow **unidirectional**? View → intent/method → ViewModel → State → View renders.
- [ ] Does the ViewModel avoid holding any `View` / `Activity` / `Fragment` / `Context` reference?
- [ ] Are one-time events (navigation, toast, snackbar) modeled as events (`Channel`/`SharedFlow`), not as reusable State?
- [ ] Is Flow collection lifecycle-aware (`repeatOnLifecycle` / `collectAsStateWithLifecycle`)?
- [ ] For Fragments: is view access confined to between `onViewCreated` and `onDestroyView`, using `viewLifecycleOwner`?

---

## Quality Check

Before marking presentation work done:

- [ ] `./gradlew ktlintCheck detekt lint` passes for the touched module
- [ ] No `Context`/`View` stored in a `ViewModel`
- [ ] ViewModel exposes **read-only** `StateFlow`/`LiveData` (backing mutable field is private)
- [ ] No business logic (calculations, rules, orchestration) in the View
- [ ] ViewBinding is nulled in `onDestroyView` (Fragment)
- [ ] Unit tests cover ViewModel state transitions

---

## Guidelines Index

| Guide | Description |
|-------|-------------|
| [ViewModel Guidelines](./viewmodel-guidelines.md) | ViewModel responsibilities, injection, scope, exposure |
| [UI State](./ui-state.md) | Single UiState model, unidirectional data flow, StateFlow vs LiveData |
| [View Guidelines](./view-guidelines.md) | Activity/Fragment/(Compose) rendering rules and lifecycle-safe collection |

---

**Language**: All documentation in **English**. Fill each guideline file with your project's **actual** conventions and real code examples.
