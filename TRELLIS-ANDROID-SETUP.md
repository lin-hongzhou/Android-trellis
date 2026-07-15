# Trellis Android 定制方案（0 → 1）

> 目标：把当前这套通用 Trellis 脚手架，改造成**你自己的 Android 工程专用**工作流。
> 技术栈：Kotlin/Java 混合 · MVVM 架构 · 多模块 Gradle 工程。
>
> 本文档是「照着做」的操作手册，包含：核心原理、实施步骤、完整文件清单、每个文件的内容概览、命令速查。

---

## 0. 先搞懂 Trellis 的定制模型（关键，别跳过）

Trellis 的核心哲学写在 `.trellis/workflow.md` 里：

> **"Specs injected, not remembered"** —— 编码规范是通过 hook 自动注入给 AI 的，不是靠 AI 记忆。

这句话决定了所有定制的方向：

- **skill 只负责「触发 + 路由」**：它告诉 AI「写代码前该读哪些规则、跑什么校验命令」，本身保持通用。
- **真正的规则住在 `.trellis/spec/`**：这些内容会被 hook 自动注入到 implement / check 子 agent 的上下文里。这才是你要写 Android 知识的主战场。

### Bundled skill vs 项目自有 skill（决定你该改哪里）

你项目里 **9 个 skill 全是 bundled**（被 `.trellis/.template-hashes.json` 跟踪）：

```
trellis-before-dev      trellis-brainstorm      trellis-break-loop
trellis-channel         trellis-check           trellis-meta
trellis-session-insight trellis-spec-bootstrap  trellis-update-spec
```

| | Bundled skill | 项目自有 skill |
|---|---|---|
| 来源 | Trellis CLI 模板，`trellis init/update` 自动分发 | 你自己创建 |
| 直接修改会怎样 | **下次 `trellis update` 被覆盖回默认** | 永久保留，不受影响 |
| 正确做法 | 不要改；把定制放进 spec 或新建同类 skill | 自由编辑 |

**结论**：不要去改 `trellis-brainstorm`、`trellis-check` 等 bundled skill。要让 Trellis「变成 Android 的」，就是：
1. 重写 `.trellis/spec/` 的分层（主要工作）；
2. 新建一个**换了名字**的项目自有 skill `android-conventions`（不与 bundled 撞名）；
3. 在 `.trellis/config.yaml` 声明多模块 `packages`。

---

## 1. 目标结构总览

改造完成后，`.trellis/` 关键部分长这样（★ = 新建/改写）：

```
.trellis/
├── config.yaml                      ★ 声明多模块 packages + default_package
├── workflow.md                       （不动，bundled 语义）
└── spec/
    ├── android/                     ★ 平台通用约定（跨所有模块）
    │   ├── index.md
    │   ├── kotlin-java-interop.md   ★ 混合语言互操作规则（你的重点）
    │   ├── lifecycle-guidelines.md  ★ Activity/Fragment/生命周期/内存泄漏
    │   ├── concurrency.md           ★ 协程/Flow + Java 线程/异步桥接
    │   └── quality-guidelines.md    ★ ktlint/detekt/lint 禁用模式
    ├── presentation/                ★ MVVM 的 View + ViewModel 层
    │   ├── index.md
    │   ├── viewmodel-guidelines.md
    │   ├── ui-state.md              ★ StateFlow/LiveData 单向状态
    │   └── view-guidelines.md       ★ Activity/Fragment/(可选 Compose)
    ├── domain/                      ★ 业务层：UseCase + Model
    │   ├── index.md
    │   ├── usecase-guidelines.md
    │   └── model-guidelines.md
    ├── data/                        ★ 数据层：Repository + 数据源 + DI
    │   ├── index.md
    │   ├── repository-guidelines.md
    │   ├── datasource-guidelines.md
    │   └── di-guidelines.md         ★ Hilt/Dagger 约定
    └── guides/                       （保留 + 补 1 个）
        ├── index.md                 ★ 补充 Android 触发条件
        ├── code-reuse-thinking-guide.md      （保留）
        ├── cross-layer-thinking-guide.md     （保留）
        └── android-review-guide.md  ★ Android 特有的 code review 检查点

.claude/skills/
└── android-conventions/            ★ 项目自有 skill（不撞 bundled 名）
    └── SKILL.md
```

> 说明：现有的 `backend/` 和 `frontend/` 是 Trellis 默认占位（全是 "To fill"）。方案是**用 `android/ presentation/ domain/ data/` 取代它们**。可以删掉旧的两层，也可以先留着不管——AI 只读被 JSONL 引用到的 spec。

---

## 2. 实施步骤（按顺序执行）

### Step 1 — 初始化开发者身份（一次性）

```bash
py -3 ./.trellis/scripts/init_developer.py <你的名字>
```

生成 `.trellis/.developer`（gitignore）和 `.trellis/workspace/<你的名字>/`。之后任务流、session 记录才能挂到你名下。

### Step 2 — 声明多模块 packages

编辑 `.trellis/config.yaml`，按你实际的 Gradle 模块填 `packages`（见 §3.1）。填完验证：

```bash
py -3 ./.trellis/scripts/get_context.py --mode packages
```

确认输出里能看到你的模块和 spec 分层。

### Step 3 — 写 Android spec 分层（主要工作量）

按 §3.2 的清单，逐个创建 `.trellis/spec/android|presentation|domain|data/` 下的文件。
每个 `index.md` 必须包含三块：**这层适用什么代码 · Pre-Development Checklist · Quality Check + 指向具体规则文件的链接**。

> 写规则的黄金法则（来自 spec 模板）：**写你项目「实际的」约定，不是理想约定**；带上你代码库里的真实例子；列出「禁止的写法」和原因。

### Step 4 — 建项目自有 skill `android-conventions`

按 §3.3 创建 `.claude/skills/android-conventions/SKILL.md`。它负责在写 Android 代码时提醒 AI「先读哪层 spec、跑什么 gradle 校验」。多平台的话，同步复制到 `.agents/skills/`（Codex/Gemini 共享层）和 `.pi/skills/`。

### Step 5 — （可选）清理默认占位层

如果确定不用 backend/frontend：删掉 `.trellis/spec/backend/` 和 `.trellis/spec/frontend/`。

### Step 6 — 跑起来：创建第一个任务验证

```bash
py -3 ./.trellis/scripts/task.py create "接入示例：登录页" --slug login
# 规划阶段写 prd.md（复杂任务补 design.md + implement.md）
# 把相关 spec 挂进任务上下文：
py -3 ./.trellis/scripts/task.py add-context login implement ".trellis/spec/presentation/index.md" "MVVM UI 规则"
py -3 ./.trellis/scripts/task.py add-context login implement ".trellis/spec/data/index.md" "Repository 规则"
py -3 ./.trellis/scripts/task.py start login     # status → in_progress
```

> ⚠️ 重点：**新建 spec 不会自动被任务读取**。必须用 `add-context` 把它挂进当前任务的 `implement.jsonl` / `check.jsonl`，AI 才会在实现/检查时读到。

---

## 3. 完整文件清单 + 内容概览

### 3.1 `.trellis/config.yaml`（改）

在文件的 packages 段落，把注释示例替换为你的真实模块。多模块 MVVM 典型形态：

```yaml
packages:
  app:
    path: app                    # 壳工程 / 组装层
  core:
    path: core                   # 通用工具、网络、DI 基础
  domain:
    path: domain                 # 纯 Kotlin/Java 业务层（无 Android 依赖）
  data:
    path: data                   # Repository 实现 + 数据源
  feature-login:
    path: feature/login          # 按 feature 拆的模块，按需增减
  feature-home:
    path: feature/home

default_package: app
```

> 你的实际模块名/路径以 `settings.gradle(.kts)` 里的 `include(...)` 为准，照着填即可。

### 3.2 spec 文件清单（新建）

#### `android/`（跨模块平台约定）

| 文件 | 内容概览 |
|---|---|
| `index.md` | 适用范围=所有 Android 模块；Pre-Dev Checklist（是否触碰生命周期？是否跨 Kotlin/Java 边界？是否新增后台任务？）；Quality Check（`./gradlew ktlintCheck detekt lint` 通过）；链接下面 4 个文件 |
| `kotlin-java-interop.md` | **你的重点**：`@JvmStatic/@JvmField/@JvmOverloads` 何时加；`@Nullable/@NonNull` 标注 Java API 给 Kotlin 用；平台类型 `T!` 的空安全处理；Java 调 Kotlin 的 `suspend`/`Flow` 桥接（回调 or `future`）；package-private vs internal 的可见性坑；禁止在 Java 侧直接消费 Kotlin `data class` 的 `copy()` |
| `lifecycle-guidelines.md` | Activity/Fragment 生命周期规则；`viewLifecycleOwner` vs `this`；Fragment 里访问 view 的时机；避免 Context/View 泄漏（静态引用、内部类、未取消的回调）；`ViewBinding` 在 `onDestroyView` 置空 |
| `concurrency.md` | Kotlin 侧：`viewModelScope`/`lifecycleScope`、Dispatcher 选择、Flow 冷热流、结构化并发；Java 侧：Executor/线程池约定、如何与 Kotlin 协程交互；**禁止**在主线程做 IO、禁止裸 `Thread` |
| `quality-guidelines.md` | 禁用模式清单：`!!` 非空断言（除非有注释证明）、`GlobalScope`、`runBlocking` 在主线程、硬编码字符串（用 string res）、`findViewById`（用 ViewBinding）；命名规范；lint baseline 策略 |

#### `presentation/`（MVVM 的 View + ViewModel）

| 文件 | 内容概览 |
|---|---|
| `index.md` | 适用=`feature-*` 和 `app` 的 UI 代码；Pre-Dev Checklist（状态放 ViewModel 而非 View？单向数据流？）；Quality Check；链接 3 个文件 |
| `viewmodel-guidelines.md` | ViewModel 不持有 View/Context（要 Context 用 AndroidViewModel 或注入 ApplicationContext）；通过构造注入 UseCase；用 `viewModelScope`；对外暴露只读 `StateFlow`/`LiveData`；事件用 `Channel`/`SharedFlow`（一次性）而非 State |
| `ui-state.md` | 单一 `UiState` data class（`Loading/Success/Error` 密封类）；单向数据流：View → intent/方法 → ViewModel → State → View 渲染；`StateFlow` 优先，遗留代码 `LiveData` 兼容规则 |
| `view-guidelines.md` | Activity/Fragment 只做渲染和转发；`repeatOnLifecycle` 收集 Flow；ViewBinding 用法；（若引入 Compose：Composable 无副作用、state hoisting、`collectAsStateWithLifecycle`） |

#### `domain/`（业务层）

| 文件 | 内容概览 |
|---|---|
| `index.md` | 适用=`domain` 模块（**纯 Kotlin/Java，禁止 Android 依赖**）；Pre-Dev Checklist；Quality Check（无 `android.*` import）；链接 2 个文件 |
| `usecase-guidelines.md` | 一个 UseCase 一件事，`operator fun invoke()` 约定；只依赖 Repository 接口（在 domain 定义、data 实现）；无状态；返回 domain model 或 `Result` |
| `model-guidelines.md` | domain model 与 data DTO / UI model 分离；不可变 data class；映射放 mapper，不散落各处 |

#### `data/`（数据层）

| 文件 | 内容概览 |
|---|---|
| `index.md` | 适用=`data` 模块；Pre-Dev Checklist（Repository 接口在 domain 定义？DTO 不外泄？）；Quality Check；链接 3 个文件 |
| `repository-guidelines.md` | 实现 domain 定义的接口；协调 remote/local 数据源；DTO→domain model 映射在此完成；缓存/单一数据源策略 |
| `datasource-guidelines.md` | Retrofit/Room 约定；网络错误 → domain 错误类型的转换；DTO 只在 data 层内部可见 |
| `di-guidelines.md` | Hilt/Dagger：Module 放哪、`@Binds` vs `@Provides`、Scope（`@Singleton`/`@ViewModelScoped`）约定；接口绑定实现的位置 |

#### `guides/`（补充）

| 文件 | 内容概览 |
|---|---|
| `index.md`（改） | 在现有触发条件里补 Android 项：「碰生命周期/Context 时 → 想内存泄漏」「跨 Kotlin/Java 边界 → 想空安全和互操作注解」 |
| `android-review-guide.md`（新） | Android 特有 review 检查点：泄漏、主线程 IO、`!!`、Fragment view 生命周期、Kotlin/Java 边界空安全、DI scope 误用；每条给「怎么快速验证」 |

### 3.3 项目自有 skill：`android-conventions`（新建）

路径：`.claude/skills/android-conventions/SKILL.md`（多平台再复制到 `.agents/skills/android-conventions/SKILL.md`、`.pi/skills/android-conventions/SKILL.md`）

内容概览（SKILL.md 要短，只做触发和路由）：

```markdown
---
name: android-conventions
description: Use when writing or reviewing Android code in this project
  (Kotlin/Java mixed, MVVM, multi-module). Routes to the right spec layer
  and Gradle checks before implementing.
---

# Android Conventions Router

写 Android 代码前，按改动落在哪层先读对应 spec：

- UI / ViewModel（feature-*, app）→ `.trellis/spec/presentation/index.md`
- 业务逻辑（domain 模块）→ `.trellis/spec/domain/index.md`
- 数据 / 网络 / DB / DI（data 模块）→ `.trellis/spec/data/index.md`
- 生命周期 / 混合语言 / 并发 / 质量 → `.trellis/spec/android/index.md`

跨 Kotlin/Java 边界时**必读** `.trellis/spec/android/kotlin-java-interop.md`。

## 提交前校验
    ./gradlew ktlintCheck detekt lint
    ./gradlew :<module>:testDebugUnitTest

## 硬规则（top）
- ViewModel 不持有 View/Context
- 禁止主线程 IO、禁止 GlobalScope、禁止无理由的 `!!`
- Repository 接口定义在 domain、实现在 data
```

> 为什么单独建而不改 bundled：`trellis-brainstorm`/`trellis-check` 是 bundled，改了会被 `trellis update` 覆盖。`android-conventions` 是你自己的名字，永久保留。

---

## 4. 命令速查

```bash
# 身份
py -3 ./.trellis/scripts/init_developer.py <name>

# 查看可见的 packages / spec 分层（改完 config 后验证）
py -3 ./.trellis/scripts/get_context.py --mode packages

# 任务生命周期
py -3 ./.trellis/scripts/task.py create "<标题>" --slug <name>
py -3 ./.trellis/scripts/task.py add-context <name> implement "<spec路径>" "<原因>"
py -3 ./.trellis/scripts/task.py add-context <name> check "<spec路径>" "<原因>"
py -3 ./.trellis/scripts/task.py start <name>       # → in_progress
py -3 ./.trellis/scripts/task.py current --source
py -3 ./.trellis/scripts/task.py finish
py -3 ./.trellis/scripts/task.py archive <name>

# 记录 session（收尾）
py -3 ./.trellis/scripts/add_session.py --title "..." --commit "<hash>" --summary "..."
```

---

## 5. 常见坑（别踩）

1. **改了 spec 但 AI 没读** → 忘了 `task.py add-context` 挂进 JSONL。spec 不会自动全量注入。
2. **改 bundled skill 结果被还原** → 那是 `trellis update` 干的。定制一律走 spec 或 `android-conventions`。
3. **domain 层混进 Android 依赖** → MVVM/Clean 的地基就塌了。domain 保持纯 Kotlin/Java，用 `index.md` 的 Quality Check 卡住。
4. **多平台只改了 `.claude/` 就说全平台支持** → 要同步 `.agents/`（Codex/Gemini）和 `.pi/`。
5. **规则写成理想而非现实** → spec 要反映你代码库真实约定，否则 AI 会按不存在的规范生成代码。

---

## 6. 落地检查清单

- [ ] `init_developer.py` 跑过
- [ ] `config.yaml` 的 `packages` 对上 `settings.gradle` 的模块
- [ ] `get_context.py --mode packages` 能看到全部模块
- [ ] `android/ presentation/ domain/ data/` 四层 `index.md` 都有 Pre-Dev Checklist + Quality Check
- [ ] `kotlin-java-interop.md` 写了你项目真实的互操作约定
- [ ] `android-conventions` skill 建好，多平台已同步
- [ ] 用一个真实任务跑通 create → add-context → start 流程
- [ ] （可选）删除 `backend/ frontend/` 占位层
