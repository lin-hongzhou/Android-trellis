# 开发工作流

---

## 核心原则

1. **Plan before code** - 开始写代码前，先弄清楚要做什么
2. **Specs injected, not remembered** - 项目规范通过 hook/skill 注入，而不是依赖 AI 记忆
3. **Persist everything** - research、decision、lesson 都要写入文件；对话会被压缩，文件不会
4. **Incremental development** - 一次只推进一个 task
5. **Capture learnings** - 每个 task 结束后，复盘并把新的知识写回 spec

---

## Trellis System

### Developer Identity

首次使用时，初始化你的身份：

```bash
py -3 ./.trellis/scripts/init_developer.py <your-name>
```

这会创建 `.trellis/.developer`（gitignored）以及 `.trellis/workspace/<your-name>/`。

### Spec System

`.trellis/spec/` 保存按 package 和 layer 组织的 coding guidelines。

- `.trellis/spec/<package>/<layer>/index.md` - 入口文件，包含 **Pre-Development Checklist** 和 **Quality Check**。实际 guideline 内容在它指向的 `.md` 文件中。
- `.trellis/spec/guides/index.md` - 跨 package 的 thinking guides。

```bash
py -3 ./.trellis/scripts/get_context.py --mode packages   # list packages / layers
```

**什么时候更新 spec**：发现新的 pattern/convention、需要把 bug-fix prevention 固化下来、做出了新的 technical decision。

### Task System

每个 task 都有自己的目录，位于 `.trellis/tasks/{MM-DD-name}/`。目录中包含 `task.json`、`prd.md`、可选的 `design.md`、可选的 `implement.md`、可选的 `research/`，以及给支持 sub-agent 的平台使用的 context manifests（`implement.jsonl`、`check.jsonl`）。

```bash
# Task lifecycle
py -3 ./.trellis/scripts/task.py create "<title>" [--slug <name>] [--parent <dir>]
py -3 ./.trellis/scripts/task.py start <name>          # set active task (session-scoped when available)
py -3 ./.trellis/scripts/task.py current --source      # show active task and source
py -3 ./.trellis/scripts/task.py finish                # clear active task (triggers after_finish hooks)
py -3 ./.trellis/scripts/task.py archive <name>        # move to archive/{year-month}/
py -3 ./.trellis/scripts/task.py list [--mine] [--status <s>]
py -3 ./.trellis/scripts/task.py list-archive

# Code-spec context (injected into implement/check agents via JSONL).
# `implement.jsonl` / `check.jsonl` are seeded on `task create` for sub-agent-capable
# platforms; the AI curates real spec + research entries during planning when needed.
py -3 ./.trellis/scripts/task.py add-context <name> <action> <file> <reason>
py -3 ./.trellis/scripts/task.py list-context <name> [action]
py -3 ./.trellis/scripts/task.py validate <name>

# Task metadata
py -3 ./.trellis/scripts/task.py set-branch <name> <branch>
py -3 ./.trellis/scripts/task.py set-base-branch <name> <branch>    # PR target
py -3 ./.trellis/scripts/task.py set-scope <name> <scope>

# Hierarchy (parent/child)
py -3 ./.trellis/scripts/task.py add-subtask <parent> <child>
py -3 ./.trellis/scripts/task.py remove-subtask <parent> <child>

# PR creation
py -3 ./.trellis/scripts/task.py create-pr [name] [--dry-run]
```

> 运行 `py -3 ./.trellis/scripts/task.py --help` 查看权威且最新的命令列表。

**Current-task mechanism**：`task.py create` 会创建 task 目录，并且在存在 session identity 时，自动设置 per-session active-task pointer，使 planning breadcrumb 立即生效。`task.py start` 会写入同一个 pointer（如果已经设置则保持 idempotent），并把 `task.json.status` 从 `planning` 切换到 `in_progress`。状态存储在 `.trellis/.runtime/sessions/`。如果无法从 hook input、`TRELLIS_CONTEXT_ID` 或平台原生 session 环境变量中得到 context key，就没有 active task，`task.py start` 会失败并提示 session identity。`task.py finish` 会删除当前 session 文件（不改变 status）。`task.py archive <task>` 会写入 `status=completed`，把目录移动到 `archive/`，并删除仍然指向该 task 的 runtime session files。

### Workspace System

在 `.trellis/workspace/<developer>/` 下记录每次 AI session，用于跨 session 跟踪。

- `journal-N.md` - session log。**每个文件最多 2000 行**；超过后会自动创建新的 `journal-(N+1).md`。
- `index.md` - 个人索引（total sessions、last active）。

```bash
py -3 ./.trellis/scripts/add_session.py --title "Title" --commit "hash" --summary "Summary"
```

### Context Script

```bash
py -3 ./.trellis/scripts/get_context.py                            # full session runtime
py -3 ./.trellis/scripts/get_context.py --mode packages            # available packages + spec layers
py -3 ./.trellis/scripts/get_context.py --mode phase --step <X.Y>  # detailed guide for a workflow step
```

---

<!--
  WORKFLOW-STATE BREADCRUMB CONTRACT（编辑下面的 tag blocks 前先读这里）

  ## Phase Index 里的 [workflow-state:STATUS] blocks 是 per-turn
  `<workflow-state>` breadcrumb 的唯一事实来源。所有支持的 AI platform 的
  UserPromptSubmit hook 都会读取它们。inject-workflow-state.py（Python platforms）
  和 inject-workflow-state.js（OpenCode plugin）只负责解析这些 block；
  v0.5.0-rc.0 之后，脚本里没有内置 fallback dict。

  STATUS charset: [A-Za-z0-9_-]+。当 hook 找不到对应 tag 时，会降级为通用的
  "Refer to workflow.md for current step." 提示。这个提示会故意显现出来，
  方便用户发现并修复损坏的 workflow.md。

  INVARIANT (test/regression.test.ts):
    每个标记为 `[required - once]` 的 workflow walkthrough step，都必须在它所属
    phase 的 [workflow-state:*] block 中有对应的 enforcement line。breadcrumb 是唯一
    的 per-turn channel；如果 mandatory step 没有在这里提到，AI 会悄悄跳过它
    （Phase 1 planning gate skip 和 Phase 3.4 commit skip 都曾由这个缺口触发）。

  TAG -> PHASE scoping:
    [workflow-state:no_task]      -> no active task; before Phase 1
    [workflow-state:planning]     -> all of Phase 1 (status='planning')
    [workflow-state:planning-inline] -> Codex inline variant of Phase 1
    [workflow-state:in_progress]  -> Phase 2 + Phase 3.1-3.4
                                    (status 从 task.py start 到 task.py archive
                                    期间保持 'in_progress')
    [workflow-state:in_progress-inline] -> Codex inline variant of Phase 2/3
    [workflow-state:completed]    -> currently DEAD: cmd_archive 在同一次调用中
                                    修改 status 并移动目录，所以 resolver 会失去 pointer
                                    （保留该 block 是为了未来显式的
                                    in_progress->completed transition）

  Editing checklist:
    - 修改 [workflow-state:STATUS] block 时，也要检查对应 phase 的 `[required - once]`
      walkthrough steps 是否同步
    - 编辑后运行 `trellis update`，把新的 block bodies 推送到 downstream user projects
      （block-level managed replacement）
    - 完整 runtime contract:
      .trellis/spec/cli/backend/workflow-state-contract.md
-->

## Phase Index

```text
Phase 1: Plan    -> classify, get task-creation consent, then write planning artifacts
Phase 2: Execute -> implement only after task status is in_progress
Phase 3: Finish  -> verify, update spec, commit, and wrap up
```

### Request Triage

- Simple conversation 或 small task：只询问本轮是否需要创建 Trellis task。如果用户说不需要，本 session 跳过 Trellis。
- Complex task：询问用户是否允许创建 Trellis task 并进入 planning。如果用户说不允许，不要做大范围 inline implementation；改为解释、澄清 scope，或建议拆成更小的任务。
- 用户同意创建 task，并不等于同意开始 implementation。仍然必须先完成 planning。

### Planning Artifacts

- `prd.md` - requirements、constraints 和 acceptance criteria。不要把 technical design 或 execution checklist 放在这里。
- `design.md` - complex tasks 的 technical design：boundaries、contracts、data flow、tradeoffs、compatibility、rollout / rollback shape。
- `implement.md` - complex tasks 的 execution plan：有序 checklist、validation commands、review gates 和 rollback points。
- `implement.jsonl` / `check.jsonl` - sub-agent context 使用的 spec 和 research manifests。它们不能替代 `implement.md`。
- Lightweight tasks 可以只有 PRD。Complex tasks 在 `task.py start` 前必须有 `prd.md`、`design.md` 和 `implement.md`。

### Parent / Child Task Trees

当一个用户请求包含多个可独立验证的 deliverables 时，使用 parent task。parent task 负责 source requirement set、task map、cross-child acceptance criteria 和 final integration review；除非它本身也有直接实现工作，否则通常不应该作为 implementation target。

child tasks 用于那些可以独立 planning、implementation、checking 和 archive 的 deliverables。Parent/child structure 不是 dependency system：如果某个 child 必须等待另一个 child，应该把顺序写进该 child 的 `prd.md` / `implement.md`，并保持每个 child 的 acceptance criteria 可测试。

用 `task.py create "<title>" --slug <name> --parent <parent-dir>` 创建新的 children。用 `task.py add-subtask <parent> <child>` 关联已有 task，用 `task.py remove-subtask <parent> <child>` 解除错误关联。

<!-- Per-turn breadcrumb: shown when there is no active task (before Phase 1) -->

[workflow-state:no_task]
No active task。先分类当前这轮请求，并在创建任何 Trellis task 前询问 task-creation consent。
Simple conversation / small task：只询问本轮是否应该创建 Trellis task。如果用户说不需要，本 session 跳过 Trellis。
Complex task：询问用户是否可以创建 Trellis task 并进入 planning phase。如果用户说不可以，就解释、澄清 scope，或建议拆成更小的任务。
[/workflow-state:no_task]

### Phase 1: Plan
- 1.0 Create task `[required - once]`（只在获得 task-creation consent 后执行）
- 1.1 Requirement exploration `[required - repeatable]`（`prd.md`；complex tasks 还需要 `design.md` + `implement.md`）
- 1.2 Research `[optional - repeatable]`
- 1.3 Configure context `[conditional - once]` - Claude Code, Cursor, OpenCode, Codex, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi
- 1.4 Activate task `[required - once]`（review gate，然后 `task.py start`；status -> in_progress）
- 1.5 Completion criteria

<!-- Per-turn breadcrumb: shown throughout Phase 1 (status='planning') -->

[workflow-state:planning]
Load `trellis-brainstorm`；停留在 planning。
Lightweight：`prd.md` 可以足够。Complex：完成 `prd.md`、`design.md` 和 `implement.md`；在 `task.py start` 前请求 review。
Multi-deliverable scope：考虑 parent task 加多个可独立验证的 child tasks；dependencies 必须写入 child artifacts，不能由 tree position 暗示。
Sub-agent mode：start 前整理 `implement.jsonl` 和 `check.jsonl`，作为 spec/research manifests。
[/workflow-state:planning]

<!-- Per-turn breadcrumb: shown throughout Phase 1 when codex.dispatch_mode=inline.
     Codex-only opt-in alternate to [workflow-state:planning]. The main agent
     edits code directly in Phase 2, so jsonl curation is skipped;
     the inline workflow loads `trellis-before-dev` instead of injecting JSONL
     into a sub-agent. -->

[workflow-state:planning-inline]
Load `trellis-brainstorm`；停留在 planning。
Lightweight：`prd.md` 可以足够。Complex：完成 `prd.md`、`design.md` 和 `implement.md`；在 `task.py start` 前请求 review。
Multi-deliverable scope：考虑 parent task 加多个可独立验证的 child tasks；dependencies 必须写入 child artifacts，不能由 tree position 暗示。
Inline mode：跳过 jsonl curation；Phase 2 通过 `trellis-before-dev` 读取 artifacts/specs。
[/workflow-state:planning-inline]

### Phase 2: Execute
- 2.1 Implement `[required - repeatable]`
- 2.2 Quality check `[required - repeatable]`
- 2.3 Rollback `[on demand]`

<!-- Per-turn breadcrumb: shown while status='in_progress'.
     Scope: all of Phase 2 + Phase 3.1-3.4 (status stays 'in_progress' from
     task.py start until task.py archive; only archive flips it). The body
     therefore must cover every required step from implementation through
     commit, including Phase 3.3 spec update and Phase 3.4 commit. -->

Sub-agent dispatch protocol 适用于所有 platforms 和所有 sub-agents，包括 class-2 Codex/Copilot/Gemini/Qoder 以及 `trellis-research`：每个 dispatch prompt 都必须在角色专属 instructions 前，以 `Active task: <task path from task.py current>` 开头。

[workflow-state:in_progress]
Tools：`trellis-implement` / `trellis-research` 只是 sub-agent types（Task/Agent tool，不是 Skill；不存在同名 skill）。`trellis-update-spec` 是 skill。`trellis-check` 两种形式都存在；代码修改后的 verification 优先使用 Agent 形式。
Flow：`trellis-implement` -> `trellis-check` -> `trellis-update-spec` -> commit (Phase 3.4) -> `/trellis:finish-work`。
Main-session default：dispatch implement/check sub-agents。Sub-agent self-exemption：如果已经在 `trellis-implement` 中运行，不要再 spawn 另一个 `trellis-implement` 或 `trellis-check`；如果已经在 `trellis-check` 中运行，不要再 spawn 另一个 `trellis-check` 或 `trellis-implement`。Dispatch 只由 main session 执行。
Dispatch prompt 以 `Active task: <task path from task.py current>` 开头。Read context：jsonl entries -> `prd.md` -> `design.md if present` -> `implement.md if present`。
[/workflow-state:in_progress]

<!-- Per-turn breadcrumb: shown while status='in_progress' when
     codex.dispatch_mode=inline. Codex-only opt-in alternate to
     [workflow-state:in_progress]. The main session edits code directly
     instead of dispatching sub-agents. -->

[workflow-state:in_progress-inline]
Flow：`trellis-before-dev` -> edit -> `trellis-check` -> validation -> `trellis-update-spec` -> commit (Phase 3.4) -> `/trellis:finish-work`。
Inline mode 不要 dispatch implement/check sub-agents。
Read context：`prd.md` -> `design.md if present` -> `implement.md if present`，以及由 skills 加载的相关 spec/research。
[/workflow-state:in_progress-inline]

### Phase 3: Finish
- 3.1 Quality verification `[required - repeatable]`
- 3.2 Debug retrospective `[on demand]`
- 3.3 Spec update `[required - once]`
- 3.4 Commit changes `[required - once]`
- 3.5 Wrap-up reminder

<!-- Per-turn breadcrumb: shown while status='completed'.
     Currently DEAD in normal flow: cmd_archive writes status='completed' in
     the same call that moves the task dir to archive/, so the active-task
     resolver loses the pointer and the hook never fires on archived tasks.
     Block preserved for a future status-transition redesign (e.g. an
     explicit in_progress->completed command). Edit through the same spec
     channel as the live blocks. -->

[workflow-state:completed]
Code committed。运行 `/trellis:finish-work`；如果 working tree dirty，先回到 Phase 3.4。
[/workflow-state:completed]

### Rules

1. 先识别当前处在哪个 Phase，然后从该 Phase 的下一步继续
2. 每个 Phase 内按顺序执行 steps；`[required]` steps 不能跳过
3. Phases 可以回滚（例如 Execute 发现 prd defect -> 回到 Plan 修复，再重新进入 Execute）
4. 标记为 `[once]` 的 steps，如果 output 已经存在就跳过，不要重复执行
5. Artifact 是否存在会影响下一步；缺少 `design.md` / `implement.md` 对 lightweight tasks 是有效状态，但对 complex tasks 表示 planning 未完成

### Active Task Routing

当用户请求在 active task 内匹配以下 intent 时，先 routing，然后按需加载详细 phase step。

[Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

- Planning 或 requirements 不清晰 -> `trellis-brainstorm`。
- `in_progress` implementation/check -> dispatch `trellis-implement` / `trellis-check`。
- Repeated debugging -> `trellis-break-loop`；spec updates -> `trellis-update-spec`。

[/Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

[codex-inline, Kilo, Antigravity, Windsurf]

- Planning 或 requirements 不清晰 -> `trellis-brainstorm`。
- Before editing -> `trellis-before-dev`；after editing -> `trellis-check`。
- Repeated debugging -> `trellis-break-loop`；spec updates -> `trellis-update-spec`。

[/codex-inline, Kilo, Antigravity, Windsurf]

### Guardrails

- Task creation approval 不是 implementation approval；implementation 必须等 artifact review 后执行 `task.py start`。
- PRD-only 对 lightweight tasks 有效；complex tasks 需要 `design.md` + `implement.md`。
- Planning 必须持久化到 task artifacts；报告完成前必须运行 checks。

### Loading Step Detail

每一步运行下面命令获取详细 guidance：

```bash
py -3 ./.trellis/scripts/get_context.py --mode phase --step <step>
# e.g. py -3 ./.trellis/scripts/get_context.py --mode phase --step 1.1
```

---

## Phase 1: Plan

Goal：分类请求，在需要 task 时获取 task-creation consent，并产出 implementation 前所需的 planning artifacts。

#### 1.0 Create task `[required - once]`

只在获得 task-creation consent 后创建 task directory。该命令会把 status 设为 `planning`，写入 `task.json`，创建默认 `prd.md`，并在存在 session identity 时自动把新 task 设为当前目标：

```bash
py -3 ./.trellis/scripts/task.py create "<task title>" --slug <name>
```

`--slug` 只是 human-readable name。不要包含 `MM-DD-` 日期前缀；`task.py create` 会自动添加。

对于 task trees，先创建 parent task，再用 `--parent <parent-dir>` 创建每个 child。不要因为 children 存在就 start parent；应该 start 拥有下一个可独立验证 deliverable 的 child。

命令成功后，per-turn breadcrumb 会自动切换到 `[workflow-state:planning]`，提示 AI 停留在 planning。

这里只运行 `create`，不要同时运行 `start`。`start` 会把 status 切到 `in_progress`，这会在 planning artifacts 被 review 前就把 breadcrumb 切到 implementation phase。把 `start` 留到 step 1.4。

如果 `py -3 ./.trellis/scripts/task.py current --source` 已经指向某个 task，则跳过。

#### 1.1 Requirement exploration `[required - repeatable]`

加载 `trellis-brainstorm` skill，并按该 skill 的 guidance 与用户交互式探索 requirements。

brainstorm skill 会指导你：
- 一次只问一个问题
- 优先 research，而不是直接问用户
- 优先提供 options，而不是问开放式问题
- 在每次用户回答后立即更新 `prd.md`
- 当 deliverables 可以独立验证时，把大 scope 拆成 parent task 加 child tasks
- 保持 `prd.md` 聚焦 requirements 和 acceptance criteria
- 对 complex tasks，在 implementation 开始前产出 `design.md` 和 `implement.md`

考虑 parent/child split 时：
- 当一个请求包含多个可独立验证的 deliverables 时，使用 parent task。
- Parent tasks 负责 source requirements、child-task mapping、cross-child acceptance criteria 和 final integration review。
- Child tasks 负责可以独立 planning、implementation、checking 和 archive 的实际 deliverables。
- Parent/child structure 不是 dependency system。如果 child B 依赖 child A，把顺序写进 child B 的 `prd.md` / `implement.md`。
- Start 拥有下一个 deliverable 的 child task。除非 parent 本身有直接 implementation work，否则不要 start parent。

requirements 改变时，回到这一步并修订相关 artifact。

#### 1.2 Research `[optional - repeatable]`

Research 可以在 requirement exploration 期间任何时候发生。它不限于本地代码；你可以用任何可用工具（MCP servers、skills、web search 等）查找外部信息，包括第三方库文档、industry practices、API references 等。

[Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

Spawn research sub-agent：

- **Agent type**：`trellis-research`
- **Task description**：Research <specific question>
- **Key requirement**：Research output MUST be persisted to `{TASK_DIR}/research/`

[/Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

[codex-inline, Kilo, Antigravity, Windsurf]

在 main session 中直接做 research，并把 findings 写入 `{TASK_DIR}/research/`。（对 `codex-inline` 而言，这避免了 `fork_turns="none"` isolation 导致 `trellis-research` sub-agents 无法解析 active task path。）

[/codex-inline, Kilo, Antigravity, Windsurf]

**Research artifact conventions**：
- 每个 research topic 一个文件（例如 `research/auth-library-comparison.md`）
- 在文件中记录第三方库 usage examples、API references、version constraints
- 记录你发现的相关 spec file paths，方便后续引用

Brainstorm 和 research 可以自由交替：暂停去研究一个技术问题，然后回来继续和用户讨论。

**Key principle**：Research output 必须写入文件，不能只留在 chat 里。Conversations 会被 compacted；files 不会。

#### 1.3 Configure context `[required - once]`

[Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

整理 `implement.jsonl` 和 `check.jsonl`，让 Phase 2 sub-agents 获得正确的 spec/research context。这些文件在 `task create` 时已经用一条自描述 `_example` line 初始化；这里的工作是填入真实 entries。

**Location**：`{TASK_DIR}/implement.jsonl` 和 `{TASK_DIR}/check.jsonl`（已经存在）。

**Format**：每行一个 JSON object - `{"file": "<path>", "reason": "<why>"}`。Paths 使用 repo-root relative。

**What to put in**：
- **Spec files** - `.trellis/spec/<package>/<layer>/index.md`，以及与本 task 相关的具体 guideline files（`error-handling.md`、`conventions.md` 等）
- **Research files** - sub-agent 需要查阅的 `{TASK_DIR}/research/*.md`

**What NOT to put in**：
- Code files（`src/**`、`packages/**/*.ts` 等）- sub-agent 会在 implementation 过程中自行读取，不需要在这里预注册
- 你即将修改的 files - 原因同上

**Split between the two files**：
- `implement.jsonl` -> implement sub-agent 正确写代码所需的 specs + research
- `check.jsonl` -> check sub-agent 所需的 specs（quality guidelines、check conventions，必要时也包括同一份 research）

这些 manifests 不能替代 `implement.md`。`implement.md` 是 complex task 的 human-readable execution plan；jsonl files 只列出要 inject 或 load 的 context files。

**How to discover relevant specs**：

```bash
py -3 ./.trellis/scripts/get_context.py --mode packages
```

该命令会列出每个 package 及其 spec layers 和 paths。选择与本 task domain 匹配的 entries。

**How to append entries**：

可以直接在编辑器中修改 jsonl file，也可以使用：

```bash
py -3 ./.trellis/scripts/task.py add-context "$TASK_DIR" implement "<path>" "<reason>"
py -3 ./.trellis/scripts/task.py add-context "$TASK_DIR" check "<path>" "<reason>"
```

有真实 entries 后，可以删除 seed `_example` line（可选；consumers 会自动跳过它）。

Skip when：`implement.jsonl` 和 `check.jsonl` 已经有 agent-curated entries（只有 seed row 不算）。

[/Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

[codex-inline, Kilo, Antigravity, Windsurf]

跳过这一步。Phase 2 中由 `trellis-before-dev` skill 直接加载 context。

[/codex-inline, Kilo, Antigravity, Windsurf]

#### 1.4 Activate task `[required - once]`

Artifact review 后，把 task status 切换到 `in_progress`：

```bash
py -3 ./.trellis/scripts/task.py start <task-dir>
```

对 lightweight tasks，`prd.md` 可以足够。对 complex tasks，`prd.md`、`design.md` 和 `implement.md` 必须存在并且在 start 前经过 review。对支持 sub-agent 的平台，当需要额外 spec 或 research context 时，整理 jsonl manifests；只有 seed 的 manifests 也会被 consumers 容忍。

命令成功后，breadcrumb 会自动切换到 `[workflow-state:in_progress]`，接下来进入 Phase 2 / 3。

如果 `task.py start` 报 session-identity 错误（无法从 hook input、`TRELLIS_CONTEXT_ID` 或平台原生 session env 得到 context key），按错误提示设置 session identity，然后重试。

#### 1.5 Completion criteria

| Condition | Required |
|------|:---:|
| `prd.md` exists | yes |
| User confirms task should enter implementation | yes |
| `task.py start` has been run (status = in_progress) | yes |
| `research/` has artifacts (complex tasks) | recommended |
| `design.md` exists (complex tasks) | yes |
| `implement.md` exists (complex tasks) | yes |

[Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

| `implement.jsonl` / `check.jsonl` curated when extra spec or research context is needed | recommended |

[/Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

---

## Phase 2: Execute

Goal：把已经 review 的 planning artifacts 变成通过 quality checks 的代码。

#### 2.1 Implement `[required - repeatable]`

[Claude Code, Cursor, OpenCode, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

Spawn implement sub-agent：

- **Agent type**：`trellis-implement`
- **Task description**：Implement the reviewed task artifacts, consulting materials under `{TASK_DIR}/research/`; finish by running project lint and type-check
- **Dispatch prompt guard**：告诉被 spawn 的 agent 它已经是 `trellis-implement` sub-agent，必须直接 implement，不要再 spawn 另一个 `trellis-implement` / `trellis-check`。

platform hook/plugin 会自动处理：
- 读取 `implement.jsonl`，并把引用的 spec/research files 注入 agent prompt
- 注入 `prd.md`、存在时的 `design.md` 和存在时的 `implement.md`

[/Claude Code, Cursor, OpenCode, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

[codex-sub-agent]

Spawn implement sub-agent：

- **Agent type**：`trellis-implement`
- **Task description**：Implement the reviewed task artifacts, consulting materials under `{TASK_DIR}/research/`; finish by running project lint and type-check
- **Dispatch prompt guard**：prompt MUST start with `Active task: <task path>`，然后明确说明被 spawn 的 agent 已经是 `trellis-implement`，必须直接 implement，不要再 spawn 另一个 `trellis-implement` / `trellis-check`。

Codex sub-agent definition 会自动处理 context load requirement：
- 用 `task.py current --source` 解析 active task，然后读取 `prd.md`、存在时的 `design.md` 和存在时的 `implement.md`
- 读取 `implement.jsonl`，并要求 agent 在 coding 前加载每个引用的 spec/research file

[/codex-sub-agent]

[Kiro]

Spawn implement sub-agent：

- **Agent type**：`trellis-implement`
- **Task description**：Implement the reviewed task artifacts, consulting materials under `{TASK_DIR}/research/`; finish by running project lint and type-check
- **Dispatch prompt guard**：告诉被 spawn 的 agent 它已经是 `trellis-implement` sub-agent，必须直接 implement，不要再 spawn 另一个 `trellis-implement` / `trellis-check`。

platform prelude 会自动处理 context load requirement：
- 读取 `implement.jsonl`，并把引用的 spec/research files 注入 agent prompt
- 注入 `prd.md`、存在时的 `design.md` 和存在时的 `implement.md`

[/Kiro]

[codex-inline, Kilo, Antigravity, Windsurf]

1. 加载 `trellis-before-dev` skill 读取 project guidelines
2. 读取 `{TASK_DIR}/prd.md`，然后读取存在时的 `design.md`，再读取存在时的 `implement.md`
3. 查阅 `{TASK_DIR}/research/` 下的材料
4. 根据已 review 的 artifacts implement code
5. 运行 project lint 和 type-check

[/codex-inline, Kilo, Antigravity, Windsurf]

#### 2.2 Quality check `[required - repeatable]`

[Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

Spawn check sub-agent：

- **Agent type**：`trellis-check`
- **Task description**：Review all code changes against specs and task artifacts; fix any findings directly; ensure lint and type-check pass
- **Dispatch prompt guard**：告诉被 spawn 的 agent 它已经是 `trellis-check` sub-agent，必须直接 review/fix，不要再 spawn 另一个 `trellis-check` / `trellis-implement`。

check agent 的职责：
- 根据 specs review code changes
- 根据 `prd.md`、存在时的 `design.md` 和存在时的 `implement.md` review code changes
- 自动修复发现的问题
- 运行 lint 和 typecheck 验证

[/Claude Code, Cursor, OpenCode, codex-sub-agent, Kiro, Gemini, Qoder, CodeBuddy, Copilot, Droid, Pi]

[codex-inline, Kilo, Antigravity, Windsurf]

加载 `trellis-check` skill，并按其 guidance 验证代码：
- Spec compliance
- lint / type-check / tests
- Cross-layer consistency（当 changes 跨 layers 时）

如果发现 issues -> fix -> re-check，直到 green。

[/codex-inline, Kilo, Antigravity, Windsurf]

#### 2.3 Rollback `[on demand]`

- `check` 发现 prd defect -> 回到 Phase 1，修复 `prd.md`，然后重做 2.1
- Implementation 出错 -> revert code，重做 2.1
- 需要更多 research -> research（同 Phase 1.2），把 findings 写入 `research/`

---

## Phase 3: Finish

Goal：确保 code quality，沉淀 lessons，并记录本次工作。

#### 3.1 Quality verification `[required - repeatable]`

加载 `trellis-check` skill，做最终 verification：
- Spec compliance
- lint / type-check / tests
- Cross-layer consistency（当 changes 跨 layers 时）

如果发现 issues -> fix -> re-check，直到 green。

#### 3.2 Debug retrospective `[on demand]`

如果本 task 涉及 repeated debugging（同一个 issue 被多次修复），加载 `trellis-break-loop` skill：
- 分类 root cause
- 解释早期 fixes 为什么失败
- 提出 prevention

目标是沉淀 debugging lessons，避免同类问题再次发生。

#### 3.3 Spec update `[required - once]`

加载 `trellis-update-spec` skill，检查本 task 是否产生了值得记录的新知识：
- 新发现的 patterns 或 conventions
- 遇到的 pitfalls
- 新的 technical decisions

相应更新 `.trellis/spec/` 下的文档。即使结论是 “nothing to update”，也要走完判断过程。

#### 3.4 Commit changes `[required - once]`

AI 负责对本 task 的 code changes 做 batched commit，这样之后 `/finish-work` 可以干净运行。目标：先产出 work commits，再让 bookkeeping（archive + journal）commits 随后落地，二者不要交错。

**Step-by-step**：

1. **Inspect dirty state**：
   ```bash
   git status --porcelain
   ```
   快照每个 dirty path。如果 working tree 是 clean，跳到 3.5。

2. **Learn commit style** from recent history（让草拟的 messages 融入项目风格）：
   ```bash
   git log --oneline -5
   ```
   记录 prefix convention（`feat:` / `fix:` / `chore:` / `docs:` ...）、language（Chinese/English）和 length style。

3. **Classify dirty files into two groups**：
   - **AI-edited this session** - 本 session 中你通过 Edit/Write/Bash tool calls 写过或改过的 files。你知道改了什么以及为什么改。
   - **Unrecognized** - 本 session 中你没有碰过的 dirty files（可能是用户手动修改、上个 session 遗留 WIP、或无关工作）。不要悄悄包含这些文件。

4. **Draft a commit plan**。把 AI-edited files 按 logical commits 分组（每个 coherent change unit 一个 commit，不是每个 file 一个 commit）。每条 entry 包含：`<commit message>` + file list。底部单独列出 unrecognized files。

5. **Present the plan once, ask for one-shot confirmation**。格式：
   ```text
   Proposed commits (in order):
     1. <message>
        - <file>
        - <file>
     2. <message>
        - <file>

   Unrecognized dirty files (NOT in any commit - confirm include/exclude):
     - <file>
     - <file>

   Reply 'ok' / '行' to execute. Reply with edits, or '我自己来' / 'manual' to abort.
   ```

6. **On confirmation**：按顺序为每个 batch 运行 `git add <files>` + `git commit -m "<msg>"`。不要 amend。不要 push。

7. **On rejection**（用户回复 “不行” / “我自己来” / “manual” / 或对 plan 有任何 pushback）：停止。不要尝试第二版 plan。用户会手动 commit；等他们确认后再跳到 3.5。

**Rules**：
- 任何地方都不要用 `git commit --amend` - 三阶段三 commit flow（work commits -> archive commit -> journal commit）。
- 这一步绝不 push 到 remote。
- 如果用户想改 message wording 但接受 file grouping，可以修改 message 并重新确认一次；但如果用户拒绝 grouping，退出到 manual mode。
- batched plan 是一个 prompt；不要每个 commit 都问一次。

#### 3.5 Wrap-up reminder

完成上面步骤后，提醒用户可以运行 `/finish-work` 完成 wrap up（archive task，record session）。

---

## Customizing Trellis (for forks)

本节给想修改 Trellis workflow 本身的开发者。所有 customization 都通过编辑本文件完成；scripts 只是 parsers。

### Changing what a step means

编辑上面 Phase 1 / 2 / 3 sections 中对应 step 的 walkthrough body。关键 invariants：
- No active task 时必须先 triage，并在创建 Trellis task 前询问 task-creation consent。
- Planning 必须区分 lightweight PRD-only tasks 和 complex tasks；后者在 start 前需要 `prd.md`、`design.md` 和 `implement.md`。
- 每条 required execution path 都必须保证 Phase 3.4 commit reminder 在 `/trellis:finish-work` 前可达。

所有 tag blocks 都在上面的 `## Phase Index` section，紧跟在每个 phase summary 后：

| Scope | Corresponding tag |
|---|---|
| No active task (before Phase 1) | `[workflow-state:no_task]`（在 Phase Index ASCII art 后） |
| All of Phase 1 (task created -> ready for implementation) | `[workflow-state:planning]`（在 Phase 1 summary 后） |
| Codex inline Phase 1 | `[workflow-state:planning-inline]` |
| Phase 2 + Phase 3.1-3.4 (implementation + check + wrap-up) | `[workflow-state:in_progress]`（在 Phase 2 summary 后） |
| Codex inline Phase 2 + Phase 3.1-3.4 | `[workflow-state:in_progress-inline]` |
| After Phase 3.5 (archived) | `[workflow-state:completed]`（在 Phase 3 summary 后；**currently DEAD**） |

### Changing the per-turn prompt text

直接编辑对应 `[workflow-state:STATUS]` block 的正文。编辑后，如果你是 template maintainer，运行 `trellis update`；如果你是在 customization 自己的 project，重启 AI session。无需改 scripts。

### Adding a custom status

添加一个新 block：

```text
[workflow-state:my-status]
your per-turn prompt text
[/workflow-state:my-status]
```

Constraints：
- STATUS charset：`[A-Za-z0-9_-]+`（允许 underscores 和 hyphens，例如 `in-review`、`blocked-by-team`）
- lifecycle hook 必须把 `task.json.status` 写成你的 custom value，否则该 tag 永远不会被读取
- Lifecycle hooks 位于 `task.json.hooks.after_*`，并绑定到 `after_create / after_start / after_finish / after_archive` 之一

### Adding a lifecycle hook

在 `task.json` 中添加 `hooks` field：

```json
{
  "hooks": {
    "after_finish": [
      "your-script-or-command-here"
    ]
  }
}
```

Supported events：`after_create / after_start / after_finish / after_archive`。注意 `after_finish` 不是 status change（它只会清除 active-task pointer）；如果需要 “task is done” notification，请使用 `after_archive`。

### Full contract

关于 workflow state machine 的 runtime contract、所有 status writers 的位置、pseudo-statuses（`no_task` / `stale_<source_type>`）、hook reachability matrix 以及其他深入细节，请看：

- `.trellis/spec/cli/backend/workflow-state-contract.md` - runtime contract + writer table + test invariants
- `.trellis/scripts/inject-workflow-state.py` - actual parser（只读取 workflow.md，没有内置文本）
