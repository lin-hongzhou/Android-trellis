# Android Platform Guidelines

> Cross-module conventions for all Android code in this project.
> Stack: **Kotlin/Java mixed · MVVM · multi-module Gradle**.

---

## Applies To

All Android modules (`app`, `feature-*`, `data`, and any module that imports the Android SDK).
Pure-JVM business logic lives in `domain` — see [domain/index.md](../domain/index.md) instead.

---

## Pre-Development Checklist

Before writing code in any Android module, ask:

- [ ] Does this touch an Activity/Fragment lifecycle? → read [lifecycle-guidelines.md](./lifecycle-guidelines.md)
- [ ] Does this cross a Kotlin ↔ Java boundary? → **must** read [kotlin-java-interop.md](./kotlin-java-interop.md)
- [ ] Does this start any background work (coroutine, thread, executor)? → read [concurrency.md](./concurrency.md)
- [ ] Am I holding a reference to `Context`, `View`, `Activity`, or `Fragment`? → check for leaks in [lifecycle-guidelines.md](./lifecycle-guidelines.md)
- [ ] Am I adding a user-facing string, dimension, or color? → use resources, not literals (see [quality-guidelines.md](./quality-guidelines.md))

---

## Quality Check

Before marking work done, all of these must pass:

```bash
./gradlew ktlintCheck detekt lint
```

- No new `lint` errors (warnings triaged against the baseline).
- No `!!` non-null assertions without an inline comment justifying safety.
- No hardcoded user-facing strings.
- No `Context`/`View` stored in a longer-lived scope than its owner.

---

## Guidelines Index

| Guide | Description |
|-------|-------------|
| [Kotlin/Java Interop](./kotlin-java-interop.md) | Rules for the mixed-language boundary (the project's highest-risk area) |
| [Lifecycle Guidelines](./lifecycle-guidelines.md) | Activity/Fragment lifecycle, view lifecycle, leak avoidance |
| [Concurrency](./concurrency.md) | Coroutines/Flow on the Kotlin side, Executors on the Java side, and the bridge between them |
| [Quality Guidelines](./quality-guidelines.md) | Forbidden patterns, naming, lint/detekt policy |

---

**Language**: All documentation is written in **English**; code comments follow the surrounding file.
