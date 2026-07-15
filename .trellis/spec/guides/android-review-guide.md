# Android Review Guide

> **Purpose**: Android-specific review checkpoints. Each item pairs a common defect with *how to quickly verify* it, so a reviewer (human or AI) does not just flag by pattern.

---

## Why a separate Android guide?

Generic review guides miss failure modes that only exist on Android: lifecycle-bound leaks, main-thread I/O, Kotlin/Java interop null holes, and DI scope misuse. These rarely fail at compile time — they fail at runtime, under configuration changes, or only on specific devices. This guide lists them with a fast verification step each.

---

## Checkpoints

### 1. Memory leaks (Context / View held too long)

**Smell**: a `Context`, `Activity`, `View`, or `Fragment` reference stored in a longer-lived object (ViewModel, singleton, static field, companion object, or a callback that is never unregistered).

**How to verify**:
- Trace the reference's owner lifetime vs the referenced object's lifetime. Owner outlives referenced? → leak.
- ViewModel holding a `View`/`Activity`/non-application `Context`? → confirmed leak (ViewModel survives config changes).
- Listener/observer registered but no matching unregister in the mirror lifecycle callback (`onStop`/`onDestroyView`)? → leak.

### 2. Fragment view lifecycle

**Smell**: accessing `binding`/views in a coroutine or callback that can fire after `onDestroyView`; collecting a Flow with `this` instead of `viewLifecycleOwner`.

**How to verify**:
- Flow collection in a Fragment uses `viewLifecycleOwner.lifecycleScope` + `repeatOnLifecycle`, not `lifecycleScope` on the Fragment itself.
- `ViewBinding` field is nulled in `onDestroyView`.
- No view access in a callback whose lifetime can exceed the view (network callback, timer, bus event).

### 3. Main-thread I/O / blocking

**Smell**: file, network, DB, or heavy CPU work on the main thread; `runBlocking` on the main thread.

**How to verify**:
- Follow the call chain from a UI callback (`onClick`, `onCreate`) — does it reach I/O without a dispatcher switch (`withContext(Dispatchers.IO)`) or without being inside a suspend fun launched on a non-main scope?
- Room/Retrofit synchronous calls invoked directly from UI? → confirmed.

### 4. `!!` non-null assertion

**Smell**: `foo!!` in Kotlin.

**How to verify**:
- Is there a comment or a preceding guard proving non-null? If not → flag.
- Frequent on platform types (`T!`) coming from Java — this is where NPEs hide.

### 5. Concurrency scope misuse

**Smell**: `GlobalScope.launch`, bare `new Thread(...)`, work that outlives its owner.

**How to verify**:
- Launched work bound to a lifecycle scope (`viewModelScope`, `viewLifecycleOwner.lifecycleScope`)? If it uses `GlobalScope` → flag (leaks + no cancellation).
- Java side: work submitted to a managed Executor, not an ad-hoc `Thread`?

### 6. Kotlin ↔ Java boundary null safety

**Smell**: Kotlin consuming a Java API without checking nullability; Java API used by Kotlin lacking `@Nullable`/`@NonNull`.

**How to verify**:
- Java method return used directly as non-null in Kotlin (platform type) — is nullability actually guaranteed? Check the Java source/annotations.
- Kotlin API meant to be called from Java: does it expose the intended surface (`@JvmStatic`, `@JvmOverloads`, `@JvmField`)? Is a `suspend`/`Flow` being exposed to Java without a bridge?

### 7. DI scope errors

**Smell**: a stateful/expensive dependency provided with the wrong scope; `@Singleton` holding a `Context`-bound object; module in the wrong layer.

**How to verify**:
- Singleton dependency transitively holds an Activity/Fragment `Context`? → leak.
- `@Binds` used to bind an interface to its impl (correct) vs `@Provides` returning a manually constructed object — is the choice consistent with project convention?
- Repository interface bound in the `data` layer module, not `domain`?

### 8. Layer purity (domain has no Android)

**Smell**: `import android.*` anywhere in the `domain` module; domain model exposing Android types.

**How to verify**:
- Grep the domain module for `android.` imports → any hit is a violation.

---

## AI reviewer false-positive notes (Android)

- **"Context leak"** — verify the `Context` is not `applicationContext`. Application context in a singleton is fine.
- **"Missing null check"** — verify the value is a platform type from Java that is actually guaranteed non-null by contract before demanding a check.
- **"Blocking call on main thread"** — verify the enclosing function is actually invoked on the main thread; a `suspend` fun on an IO dispatcher is not.

**Verification rule**: confirm every finding against the real call site and lifetime before ranking it. Lifecycle and threading claims are the easiest to get wrong from pattern-matching alone.
