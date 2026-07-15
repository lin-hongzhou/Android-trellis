---
name: android-conventions
description: >-
  Use when writing or reviewing Android code in this project
  (Kotlin/Java mixed, MVVM, multi-module Gradle). Routes to the correct
  spec layer and Gradle checks before implementing so layer rules,
  Kotlin/Java interop, lifecycle safety, and DI conventions are honored.
---

# Android Conventions Router

This project is Kotlin/Java mixed, MVVM, multi-module. Before writing or
reviewing Android code, read the spec layer that matches where the change lands.

## Route by layer

| Change lands in | Read first |
| --- | --- |
| UI / ViewModel (`feature-*`, `app`) | `.trellis/spec/presentation/index.md` |
| Business logic (`domain` module) | `.trellis/spec/domain/index.md` |
| Data / network / DB / DI (`data`, `core`) | `.trellis/spec/data/index.md` |
| Lifecycle / mixed language / concurrency / quality | `.trellis/spec/android/index.md` |

**Crossing a Kotlin/Java boundary → REQUIRED read:**
`.trellis/spec/android/kotlin-java-interop.md`

Reviewing code → also read `.trellis/spec/guides/android-review-guide.md`.

## Pre-commit checks

```bash
./gradlew ktlintCheck detekt lint
./gradlew :<module>:testDebugUnitTest
```

## Hard rules (top of mind, full list lives in spec)

- ViewModel never holds a View, Activity, Fragment, or non-application Context.
- No IO on the main thread; no `GlobalScope`; no `runBlocking` on the main thread.
- No unexplained `!!` non-null assertions.
- Repository interfaces are defined in `domain`, implemented in `data`.
- `domain` module has zero `android.*` imports.
- Null-annotate Java APIs consumed from Kotlin; handle platform types (`T!`) explicitly.

## Reminder

Creating or editing a spec does not auto-inject it into a task. Attach it to the
active task so implement/check agents actually read it:

```bash
py -3 ./.trellis/scripts/task.py add-context <task> implement "<spec-path>" "<reason>"
```
