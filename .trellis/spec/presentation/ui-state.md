# UI State & Unidirectional Data Flow

> One screen = one state model. Data flows one direction only.

---

## Unidirectional Data Flow

```
View  --(user intent / method call)-->  ViewModel
ViewModel  --(new UiState)-->  View  (renders)
```

The View never mutates state directly. It calls a ViewModel method; the ViewModel produces a new state; the View observes and renders. This makes the screen deterministic and testable.

---

## Single UiState Model

Prefer a single immutable data class per screen:

```kotlin
data class LoginUiState(
    val isLoading: Boolean = false,
    val username: String = "",
    val error: String? = null,
    val isLoginEnabled: Boolean = false,
)
```

Update immutably:

```kotlin
_uiState.update { it.copy(isLoading = true, error = null) }
```

### When distinct phases matter, use a sealed hierarchy

```kotlin
sealed interface HomeUiState {
    data object Loading : HomeUiState
    data class Success(val items: List<Item>) : HomeUiState
    data class Error(val message: String) : HomeUiState
}
```

Use the data-class-with-flags form for screens with many independent fields; use the sealed form when the screen is genuinely in one of a few mutually exclusive modes.

---

## StateFlow vs LiveData

- **New code: `StateFlow`.** Always has a value, integrates with coroutines, easy to test.
- **Legacy code with `LiveData`:** keep it consistent within that screen; don't mix both in one ViewModel. Migrate opportunistically, not as a side effect of unrelated work.

---

## One-Time Events (not State)

State is re-delivered on config change; events must not be. Model them separately:

```kotlin
sealed interface LoginEvent {
    data object NavigateHome : LoginEvent
    data class ShowError(val message: String) : LoginEvent
}
```

Emit via `Channel`/`SharedFlow(replay = 0)`, collect in the View with `repeatOnLifecycle`.

---

## Forbidden

- ❌ Multiple overlapping `StateFlow`s that must be kept in sync manually (use one state, or `combine`)
- ❌ Navigation/toast represented as a boolean flag in State (leads to duplicate firing)
- ❌ Mutating a state object in place instead of emitting a new copy
