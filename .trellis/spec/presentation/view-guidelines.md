# View Guidelines (Activity / Fragment / Compose)

> The View is thin: it renders state and forwards user intent. No business logic, no data access.

---

## Activity / Fragment Responsibilities

Allowed:
- Inflate layout / set content
- Observe ViewModel state and render it
- Forward user actions to the ViewModel (`viewModel.onXClicked()`)
- Handle Android framework concerns (permissions, intents, navigation)

Not allowed:
- Business rules / calculations
- Direct data-source or network calls
- Holding derived state that belongs in the ViewModel

---

## Lifecycle-Safe Flow Collection

Always collect flows with `repeatOnLifecycle` so collection stops in the background:

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            launch { viewModel.uiState.collect { render(it) } }
            launch { viewModel.events.collect { handleEvent(it) } }
        }
    }
}
```

- In Fragments, use `viewLifecycleOwner`, **not** `this` — the Fragment outlives its view.
- Never collect a Flow directly in `onCreate`/`onCreateView` without lifecycle scoping.

---

## ViewBinding

```kotlin
private var _binding: FragmentLoginBinding? = null
private val binding get() = _binding!!

override fun onCreateView(...) : View {
    _binding = FragmentLoginBinding.inflate(inflater, container, false)
    return binding.root
}

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null   // required: the view is gone, avoid leak
}
```

- Prefer ViewBinding over `findViewById`.
- Access `binding` only between `onCreateView` and `onDestroyView`.

---

## Compose (if/when introduced)

- Composables are side-effect free; hoist state up, pass state down + callbacks.
- Collect with `collectAsStateWithLifecycle()`.
- Keep `@Composable` functions free of ViewModel business calls beyond wiring.
- Screen-level composable takes `uiState` + lambdas; ViewModel wiring lives at the nav/host layer.

---

## Forbidden

- ❌ `findViewById` in new code (use ViewBinding)
- ❌ Collecting flows without `repeatOnLifecycle` (or `collectAsStateWithLifecycle`)
- ❌ Using `this` instead of `viewLifecycleOwner` in a Fragment
- ❌ Business logic or data access in the View
- ❌ Forgetting to null `_binding` in `onDestroyView`
