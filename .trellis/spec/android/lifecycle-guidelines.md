# Lifecycle & Memory Guidelines

> Most Android leaks and crashes come from holding a reference past its owner's
> lifecycle, or touching a view after it's gone. Read this before writing code
> that touches Activity / Fragment / View / Context.

---

## Context & View Leaks

Never hold a long-lived reference to an `Activity`, `Fragment`, `View`, or non-application `Context`.

Common leak sources — avoid all:
- `static` field holding a `Context`/`View`.
- A non-static inner class or lambda that captures the outer Activity and outlives it (handlers, callbacks, singletons).
- Registered listeners / observers / `BroadcastReceiver` never unregistered.
- Coroutines / RxJava subscriptions not tied to a lifecycle scope.

```kotlin
// Bad — singleton holds Activity context forever
object Cache { var ctx: Context? = null }

// Good — use application context when a Context must outlive the screen
class Cache(context: Context) { private val app = context.applicationContext }
```

---

## Fragment View Lifecycle

A Fragment outlives its view. Accessing views after `onDestroyView` crashes.

**Rules:**
- Use `viewLifecycleOwner` (not `this`) when observing LiveData / collecting Flow in a Fragment.
- Only touch views between `onViewCreated` and `onDestroyView`.
- Null out `ViewBinding` in `onDestroyView`.

```kotlin
private var _binding: FragmentHomeBinding? = null
private val binding get() = _binding!!

override fun onCreateView(...): View {
    _binding = FragmentHomeBinding.inflate(inflater, container, false)
    return binding.root
}

override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.state.collect { render(it) }
        }
    }
}

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null   // required — prevents leaking the view hierarchy
}
```

---

## Flow Collection & Lifecycle

- Collect UI-facing `Flow`/`StateFlow` with `repeatOnLifecycle(STARTED)` (or `flowWithLifecycle`) so collection pauses in background and doesn't leak.
- Never collect a UI Flow in `lifecycleScope.launch { ... }` without a `repeatOnLifecycle` guard.
- In a Fragment, always scope to `viewLifecycleOwner`, not the Fragment itself.

---

## Configuration Changes & State

- Survive rotation with `ViewModel` + `SavedStateHandle`; do not stash UI state in the Activity.
- Do not assume a single `onCreate` — code must be re-entrant across config changes.

---

## Checklist

- [ ] No `static` / singleton holds a non-application `Context` or `View`.
- [ ] Fragment uses `viewLifecycleOwner` for observers and Flow collection.
- [ ] `ViewBinding` nulled in `onDestroyView`.
- [ ] Every registered listener/receiver/observer has a matching unregister or lifecycle scope.
- [ ] UI Flow collection is lifecycle-aware (`repeatOnLifecycle`).
