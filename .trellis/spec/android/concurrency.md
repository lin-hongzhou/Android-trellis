# Concurrency Guidelines

> Kotlin coroutines are the default for async work. Java code uses Executors and
> bridges into coroutines at the boundary. Read this before adding any
> background task, network call, or DB access.

---

## Kotlin Side (default)

**Scope selection:**
- `viewModelScope` — work owned by a ViewModel (cancelled with the ViewModel).
- `viewLifecycleOwner.lifecycleScope` — UI work in a Fragment.
- `lifecycleScope` — UI work in an Activity.
- Repository / data layer — take a `CoroutineScope` or `suspend` from the caller; do **not** create your own top-level scope.

**Dispatchers** (inject, don't hardcode — makes tests deterministic):
- `Dispatchers.Main` — UI updates only.
- `Dispatchers.IO` — network, disk, DB.
- `Dispatchers.Default` — CPU-bound work (parsing, sorting).

```kotlin
class UserRepository(
    private val io: CoroutineDispatcher = Dispatchers.IO,
) {
    suspend fun load(id: String): User = withContext(io) { api.fetch(id).toDomain() }
}
```

**Flow:**
- Cold `Flow` for streams of values; `StateFlow` for observable current state; `SharedFlow` for one-off events.
- Do the heavy work upstream with `.flowOn(io)`; collect on Main.

---

## Java Side

- Use a shared `ExecutorService` (injected), never a raw `new Thread()`.
- Post results back to the main thread via a `Handler(Looper.getMainLooper())` or the injected main executor.
- Always shut executors down / tie them to a lifecycle.

---

## Kotlin ↔ Java Bridging

- Expose `suspend` functions to Java as callback-based or `ListenableFuture` variants (see [kotlin-java-interop.md](./kotlin-java-interop.md)).
- Don't call `runBlocking` to consume a `suspend` fun from Java on the main thread — it freezes the UI.
- Wrap Java callback APIs for Kotlin with `suspendCancellableCoroutine` / `callbackFlow`.

---

## Forbidden

- ❌ `GlobalScope.launch` — unstructured, leaks. Use a lifecycle-bound scope.
- ❌ `runBlocking` on the main thread.
- ❌ Any IO (network / disk / DB) on `Dispatchers.Main` or the UI thread.
- ❌ Hardcoded `Dispatchers.IO` inside classes that need to be unit-tested — inject it.
- ❌ Raw `new Thread()` in Java for repeated work — use an Executor.

---

## Checklist

- [ ] Coroutine launched in a lifecycle-bound scope (not `GlobalScope`).
- [ ] Dispatcher injected, not hardcoded, in testable classes.
- [ ] No blocking IO on the main thread.
- [ ] Java async bridges to Kotlin via callback/Future, not `runBlocking`.
- [ ] Executors are shut down or lifecycle-scoped.
