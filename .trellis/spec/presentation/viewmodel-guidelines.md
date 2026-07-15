# ViewModel Guidelines

> How ViewModels are structured in this project. The ViewModel is the single owner of screen state.

---

## Core Rules

1. **Never hold a View, Activity, Fragment, or plain Context.**
   - Need application context? Use `AndroidViewModel` or inject `@ApplicationContext`.
   - Holding a `View`/`Activity` reference leaks the whole view hierarchy across config changes.

2. **Depend on UseCases (or repository interfaces), injected via constructor.**
   - No `new`-ing dependencies inside the ViewModel. Use Hilt (`@HiltViewModel` + `@Inject constructor`).

3. **Run work in `viewModelScope`.**
   - Cancelled automatically when the ViewModel clears. Never use `GlobalScope`.

4. **Expose read-only state.**
   ```kotlin
   private val _uiState = MutableStateFlow(LoginUiState())
   val uiState: StateFlow<LoginUiState> = _uiState.asStateFlow()
   ```
   The `Mutable*` backing field stays private.

5. **One-time events are not State.**
   - Navigation, snackbar, "show dialog once" → `Channel(Channel.BUFFERED).receiveAsFlow()` or `SharedFlow(replay = 0)`.
   - Putting them in `StateFlow` causes re-emission on config change (duplicate navigation).

---

## Shape

```kotlin
@HiltViewModel
class LoginViewModel @Inject constructor(
    private val login: LoginUseCase,
) : ViewModel() {

    private val _uiState = MutableStateFlow(LoginUiState())
    val uiState: StateFlow<LoginUiState> = _uiState.asStateFlow()

    private val _events = Channel<LoginEvent>(Channel.BUFFERED)
    val events = _events.receiveAsFlow()

    fun onLoginClicked(user: String, pass: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            when (val result = login(user, pass)) {
                is Result.Success -> _events.send(LoginEvent.NavigateHome)
                is Result.Failure -> _uiState.update {
                    it.copy(isLoading = false, error = result.message)
                }
            }
        }
    }
}
```

---

## Forbidden

- ❌ `Context`/`View`/`Activity`/`Fragment` fields
- ❌ `GlobalScope.launch` (use `viewModelScope`)
- ❌ Business rules in the ViewModel (delegate to UseCase)
- ❌ Exposing `MutableStateFlow`/`MutableLiveData` publicly
- ❌ Blocking calls (`runBlocking`) in the ViewModel

---

## Testing

- ViewModel is a plain class — test without Android.
- Use a test dispatcher (`StandardTestDispatcher` / `MainDispatcherRule`) and fake UseCases.
- Assert on emitted `uiState` sequence and events.
