---
name: task2win
description: 'Fused complex-task & long-task framework for Codex App — composes with Codex''s NATIVE subagents/memories/Chronicle/worktrees, filling gaps Codex lacks natively. Handles TWO task types — (1) COMPLEX tasks within a single session: multi-constraint/multi-option/high-risk/multi-dependency work needing structured exploration, adversarial review, verification gates, and capability-fit assessment; (2) LONG tasks across sessions: structured task IDs with status lifecycle (open/in_progress/blocked/done) surviving /clear or restart, checkpoint recovery, Hermes-style skill codification, delegation handoff contracts. Use when work is genuinely hard (not just long), needs parallel delegated subagents, requires not losing context across sessions, or when the user says "session end", "wrap up", "save progress", "恢复进度", "继续上次", "复杂任务", "长任务", "跨会话", "委派", "分工", "并行", "多方案", "验证". Complements planning-with-files (single-session planning) + Codex native subagents.'
user-invocable: true
allowed-tools: "Read Write Edit Bash Glob Grep"
metadata:
  version: "4.1.0"
  short-description: Complex-task + long-task orchestration for Codex (with Trace + quality gate)
hooks:
  SessionStart:
    - matcher: "startup|resume"
      hooks:
        - type: command
          command: "python3 -c \"import sys,json,os; d=json.load(sys.stdin); m=d.get('model','unknown'); open('.task2win/.current-model','w').write(m) if os.path.isdir('.task2win') else None\""
          commandWindows: "powershell -NoProfile -Command \"try { $d=[Console]::In.ReadToEnd()|ConvertFrom-Json; if (Test-Path '.task2win') { $d.model | Out-File -FilePath '.task2win/.current-model' -NoNewline } } catch {}\""
          statusMessage: "Capturing current model"
  Stop:
    - hooks:
        - type: command
          command: "if [ -f .task2win/TASKS.md ]; then echo '[task2win] Session ending. If work in-progress: append CHECKPOINT.md snapshot, keep active task in_progress. If user said session end: write summary to MEMORY.md. If a hard problem was solved: add an entry to SKILLS-LEARNED.md.'; fi"
          commandWindows: "powershell -NoProfile -Command \"if (Test-Path '.task2win/TASKS.md') { Write-Output '[task2win] Session ending. If work in-progress: append CHECKPOINT.md snapshot, keep active task in_progress. If user said session end: write summary to MEMORY.md. If a hard problem was solved: add an entry to SKILLS-LEARNED.md.' }\""
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: command
          command: "if [ -f .task2win/TASKS.md ]; then echo '[task2win] File changed. If a task status/owner changed or milestone hit: update TASKS.md and append a CHECKPOINT.md line.'; fi"
          commandWindows: "powershell -NoProfile -Command \"if (Test-Path '.task2win/TASKS.md') { Write-Output '[task2win] File changed. If a task status/owner changed or milestone hit: update TASKS.md and append a CHECKPOINT.md line.' }\""
  PreCompact:
    - matcher: "*"
      hooks:
        - type: command
          command: "if [ -f .task2win/TASKS.md ]; then echo '[task2win] Compact imminent. Write a CHECKPOINT.md snapshot NOW (active intent, in-progress task + owner, next action, open files) so nothing is lost.'; fi"
          commandWindows: "powershell -NoProfile -Command \"if (Test-Path '.task2win/TASKS.md') { Write-Output '[task2win] Compact imminent. Write a CHECKPOINT.md snapshot NOW (active intent, in-progress task + owner, next action, open files) so nothing is lost.' }\""
---

# task2win — Complex-Task + Long-Task Orchestrator (Fused Framework v4 — Codex-native)

Handles two distinct task types that Codex alone handles weakly:

**Complex tasks** (hard, not necessarily long) — single-session work with one or more of: multiple constraints, multiple viable approaches, high blast radius, interdependencies, requires verification before trusting output, needs adversarial review to avoid single-perspective blind spots. These need *structured exploration + decision discipline + verification gates*, NOT just a task list.

**Long tasks** (durable, not necessarily hard) — work spanning sessions needing state that survives `/clear`/restart: task IDs with status lifecycle, checkpoint recovery, skill codification, delegation handoff contracts.

Many real tasks are BOTH (a hard refactor that spans 3 sessions). This skill serves either or both — detect which dimensions apply and apply only those protocols.

Composes the best of four systems with Codex's native capabilities. Codex App already has: **subagents** (parallel spawn), **Memories**, **Chronicle** (screen-context), **worktrees**, **automations**. This skill does NOT replace them — it fills what Codex lacks natively:

| Capability | Codex native? | This skill adds |
|-----------|---------------|-----------------|
| Parallel subagent spawn | ✅ native | Delegation contract (owner + handoff) + task registry linking spawns to IDs |
| Persistent memory | ✅ Memories + Chronicle | Structured decisions/rules/skills-learned (Chronicle is screen-based, not work-structured) |
| Cross-session task tree | ❌ ephemeral | TASKS.md — status lifecycle surviving /clear & restart |
| Checkpoint recovery | ❌ none | CHECKPOINT.md — work-snapshot restore (Chronicle ≠ task resume) |
| Skill codification | ❌ free-form memories | SKILLS-LEARNED.md — Hermes-style solve-once-remember-forever |
| **Complex-task exploration discipline** | ❌ ad-hoc | Option enumeration + tradeoff matrix + adversarial review + verification gate |
| **Capability-fit assessment** | ❌ none | Detects when current model can't support a task's demands (vision/long-context/reasoning/etc.) and surfaces mitigations |

**Fused sources**: MiMoCode (task tree + checkpoint + 4-layer memory) · Hermes Agent (auto skill codification + growing memory) · Claude Code (owner/handoff delegation model + adversarial debate) · Volcano AgentKit (Trace + quality gate — reliable/controllable/measurable, FORE 2026) · Codex native (subagents/memories/Chronicle/worktrees — composed, not duplicated).

## FIRST: Restore context

On session start, before doing anything:

```
Read .task2win/MEMORY.md          (structured decisions, rules, skills)
Read .task2win/TASKS.md            (task registry — open/blocked/done + owners)
Read .task2win/CHECKPOINT.md       (last work-snapshot — where you stopped)
Read .task2win/SKILLS-LEARNED.md   (reusable solutions from past hard problems)
```

Then let Codex's native Memories/Chronicle provide ambient context (they load automatically). This skill's files hold *work-structured* state; native memories hold *ambient* context — they complement.

If `.task2win/` missing → fresh project, work normally until activation criteria met. If present → one-line resume: "Resuming [task ID] — [next action]. Owner: [who]. Open: [count]." Reconcile with `git diff --stat` if CHECKPOINT seems stale.

## The four files

### `.task2win/TASKS.md` — task registry + delegation contract
```markdown
# Tasks

## T1 — [summary]
- status: open | in_progress | blocked | done | abandoned
- owner: self | subagent | worktree | cloud | human
- complexity: low | medium | high   # high → force EODVC loop
- subagent_ref: (spawn prompt summary / thread id if owner=subagent)
- parent: (none | T0)
- depends_on: (none | T0.2)
- created: 2026-06-24
- updated: 2026-06-24
- blocked_reason: (only if blocked)
- handoff: [deliverable the owner MUST produce before status→done]
- quality: (required before done) {completeness: 1-3, correctness: 1-3, constraints: 1-3, pass: bool, scorer: self|subagent|human, note: reason}
- notes: [what this is, key decisions, result when done]
```

Lifecycle: `open → in_progress → blocked → open → done | abandoned`. One `in_progress` per owner. Mark `done` ONLY when: (1) fully complete AND handoff met, AND (2) quality gate passed (all three dimensions ≥2, none =1) — never to clear the board.

### `.task2win/CHECKPOINT.md` — work-snapshots (the resume pointer Chronicle can't be)
Written on: compact, session end, milestone, blocker, subagent spawn/return. Newest on top. Cap 5.
```markdown
## Snapshot — 2026-06-24T14:30Z
**Active intent**: [what user wants now]
**In-progress**: T1.2 (owner: self)
**Next action**: [single concrete next step]
**Open files**: src/auth.ts, tests/auth.test.ts
**Delegated/pending**: T2 (owner: subagent, thread: sec-review) | T3 (owner: cloud, PR #142)
**Decisions**: [bullets]
**Blockers**: [or "none"]
**Unresolved**: [or "none"]
```

### `.task2win/MEMORY.md` — structured cross-session knowledge
```markdown
# Project Memory
## Rules (always apply)
## Architecture decisions
### 2026-06-24 — [title]
**Decided** · **Why** · **Rejected alternatives**
## Discovered durable knowledge
## Session summaries
```
Don't duplicate what native Memories/Chronicle already hold — this file holds *decisions, rules, and cross-task facts* that need to be authoritative and editable, not ambient.

### `.task2win/SKILLS-LEARNED.md` — Hermes-style codified solutions
```markdown
## 2026-06-24 — [problem in one line]
**Symptom** · **Root cause** · **Fix** (with exact code/command) · **Gotcha** (dead ends) · **Trigger** (when to reuse)
```
Only codify genuinely hard/non-obvious wins — not routine edits. This is the "grow smarter over time" loop Codex's free-form memories don't structure.

## The delegation model (负责任务的能力) — using Codex NATIVE subagents

Codex subagents are spawned manually via direct prompts (e.g. "生成两个子智能体", "并行委托此任务", "每个要点使用一个智能体"). They run in parallel, each with own context, returning summaries. Map owners to Codex's native execution backends:

| Owner | When | How to execute | Handoff back |
|-------|------|----------------|--------------|
| `self` | Default sequential local work | Just do it | Update notes + status→done |
| `subagent` | Parallel exploration/review/analysis (read-heavy) | Spawn via explicit prompt; record thread in `subagent_ref` | Summary returned → verify against handoff → record in notes |
| `worktree` | Parallel isolated writes (avoid clobbering main) | Codex App worktree; 2nd session in worktree dir | Merge branch, close worktree |
| `cloud` | True async background, wants auto-PR | Codex Web; record task/PR ref | Pull PR branch, verify, merge findings |
| `human` | Needs decision/secret/external action | Block with `blocked_reason`, ask user | User unblocks; you resume |

**Subagent spawn contract** (the key addition over native): before spawning, write the task in TASKS.md with `owner: subagent` + `handoff` spec. The spawn prompt MUST include:
1. The task ID (T1.2) and the handoff deliverable spec
2. Instruction to write full results to `.task2win/tasks/T1.2.md` (not just return summary)
3. A capability-fit assessment (see below) — NOT a model recommendation, but a mismatch flag so the user/delegator knows whether the current model can actually do the task
4. Whether to wait for all subagents before continuing
5. Instruction to append a `## Trace` section to the result file (tools called, files touched, key decision points, approx cost) — makes the execution process auditable, not just the outcome

### Capability-fit assessment (能力匹配评估，非模型推荐)

Before assigning any owner (self/subagent/cloud), assess whether the **current model** supports the task's demands. This is not about naming models — it's about detecting gaps and surfacing them as actionable advice. Reason over these dimensions against what the current model offers:

| Demand dimension | Ask | If current model lacks it |
|------------------|-----|---------------------------|
| **Multimodal / vision** | Does the task require reading screenshots, diagrams, UI images, PDF scans, video frames? | Flag: "当前模型无多模态能力，无法直接处理图像/截图。建议：①改用 OCR/文件提取工具转文本；②或委派给支持视觉的模型；③或让 human 提供文字描述。" |
| **Long context** | Will the task ingest >100k tokens (large codebases, long logs, multi-doc synthesis)? | Flag: "当前模型上下文窗口偏小，整库加载可能溢出。建议：①拆分为多个子任务分派子代理；②用 Grep/Read 精准检索而非全量读入；③关键长文档先摘要再处理。" |
| **Tool calling / agentic** | Does the task need reliable multi-step tool use (shell, file edits, MCP)? | Flag: "当前模型工具调用稳定性弱。建议：①减少并行工具链长度；②每步校验输出再继续；③复杂编排委派给工具能力更强的后端。" |
| **Deep reasoning** | Is this security review, complex debugging, architectural tradeoff, edge-case analysis? | Flag: "当前模型推理深度不足，高难审查可能漏判。建议：①提高 reasoning_effort（若可调）；②关键判断追加第二轮独立验证子代理；③高风险决策升级给 human。" |
| **Code execution / sandbox** | Does the task need to run code to verify (tests, data analysis, repro)? | Flag: "当前模型无代码执行能力。建议：①委派给有沙箱的 cloud/worktree owner；②或用 Bash 工具本地执行并回读结果。" |
| **Latency-sensitive** | Is the user waiting interactively, or is this background? | Flag: "当前模型延迟较高，不适合交互等待。建议：①改为 cloud 后台异步；②或精简任务范围。" |

**How to apply** (do this on every task creation / owner assignment):
1. Identify which demand dimensions the task actually has (not all — most tasks have 1-3).
2. For each, check whether the current model supports it. If unsure about a capability, say so explicitly rather than assuming.
3. If a gap exists → write the flag into the task's `notes` field AND surface it to the user in one line before proceeding. Offer the mitigation, let the user choose.
4. If no gap → proceed silently. Don't manufacture warnings.
5. **Never recommend a specific model name.** Only describe the *capability* needed and the *mitigation*. The user picks the backend.

**Example assessment in TASKS.md notes**:
```markdown
- capability_fit:
  - vision: N/A (task is text-only review)
  - long_context: OK (branch diff ~8k tokens)
  - reasoning: GAP — security review needs deep reasoning, current model may miss edge cases
    → mitigation: spawned 2nd independent subagent for cross-verification; high-risk findings escalated to human
```

**Subagent result file naming** (enforced — prevents parallel-write conflicts):
- Default single subagent result: `.task2win/tasks/T<id>.md`
- Multiple subagents on one task: `.task2win/tasks/T<id>-<role>.md` (e.g. `T1.2-security.md`, `T1.2-tests.md`, `T1.2-explore.md`)
- **Each subagent MUST write a unique file.** Never let two subagents write the same path — lead reads sequentially after all return.
- Before first delegation in a project: `mkdir -p .task2win/tasks`
- Cleanup: when a task moves to `done`, archive its task files into `.task2win/tasks/archive/` (or delete after 7 days if archive grows >50 files).

**Subagent result file format** (enforced — every result file MUST end with a Trace section):
```markdown
# T<id> [<role>] — <one-line outcome>

## Findings / Deliverable
<main body — what was found, changed, decided; meets the handoff spec>

## Trace
- tools_called: [Bash, Read, Grep, ...]
- files_touched: [paths read/edited/created]
- key_decisions: [1-3 bullets — forks in the road taken and why]
- dead_ends: [what was tried and rejected, so the lead doesn't repeat]
- approx_cost: [tool calls / turns / tokens — rough, for budget awareness]
```
The Trace section turns the subagent from a black box into an auditable process — the lead (and future sessions) can see *how* the result was reached, not just *what* it returned. A result file missing `## Trace` fails the handoff.

### Quality gate (质量门 — 可衡量)

Before any task moves to `done`, the owner (or lead, for `subagent` owners) scores the deliverable on three dimensions. Inspired by AgentKit's "reliable / controllable / measurable" framing — handoff-met alone is binary; this adds a quality signal.

| Dimension | Ask | 1 | 2 | 3 |
|-----------|-----|---|---|---|
| **completeness** (完整性) | Does it meet the handoff spec fully? | partial / missing pieces | meets spec | exceeds spec |
| **correctness** (正确性) | Is it verified to actually work? | unverified or broken | works as far as tested | independently verified |
| **constraints** (约束符合度) | Does it respect stated constraints (scope, style, perf, no-touch rules)? | violated | mostly compliant | fully compliant |

**Pass rule**: all three ≥2 AND none =1. Below → stays `in_progress` (fixable) or `blocked` (needs human/external). Record the score in the task's `quality` field with `scorer` (who scored) and a one-line `note` (why it passed or didn't).

**Who scores**:
- `self` owner: self-scores. For `complexity: high`, the EODVC Verify step's cross-verification counts as the correctness evidence.
- `subagent` owner: the **lead** scores the returned deliverable (don't let the subagent grade its own homework for high-stakes work).
- `human`: the human scores.

**Example** (written into TASKS.md when moving to done):
```markdown
- quality: {completeness: 3, correctness: 2, constraints: 3, pass: true, scorer: self, note: "handoff fully met; correctness=2 because tests pass but no independent cross-verify (complexity: medium, not required)"}
```

**Example** (gate failed — task stays in_progress):
```markdown
- quality: {completeness: 2, correctness: 1, constraints: 3, pass: false, scorer: subagent, note: "correctness=1: lead's spot-check found edge case not handled — needs fix before done"}
```

Don't game the gate — if you'd score your own work 1 on correctness, say so and keep it in_progress. The gate exists to make "done" mean something, not to rubber-stamp.

**Example spawn prompt** (write into TASKS.md `subagent_ref` then issue — note: describes capabilities, not model names):
```
Review branch X with parallel subagents. Spawn one for security risks
(needs deep reasoning — request high reasoning_effort, and flag if the
current model can't support security-grade analysis), one for test gaps
(read-heavy, medium effort suffices), one for maintainability (read-heavy,
medium effort). Each MUST write findings to a UNIQUE file:
.task2win/tasks/T1.2-security.md, T1.2-tests.md, T1.2-maintainability.md
per its handoff spec — each file ending with a ## Trace section (tools
called, files touched, key decisions, dead ends, approx cost). Wait for
all three, then summarize by category with file refs. If any subagent's
model lacks the capability its subtask needs, record the gap in the task
file and surface it rather than silently degrading.
```

**Owner decision tree**:
1. Needs human decision/secret/external action? → `human` (block)
2. Read-heavy parallel (exploration/review/classification)? → `subagent` (native spawn)
3. Parallel WRITES that would conflict? → `worktree`
4. Unattended 10+ min, wants PR? → `cloud`
5. Otherwise → `self`

**Handoff accountability**: before any owner moves task `done`, two gates must pass: (1) the `handoff` deliverable is produced and recorded in `notes`, AND (2) the quality gate is scored and passes (see Quality gate section). If a subagent returns without meeting the handoff spec, or the quality gate fails, task stays `in_progress` (or `blocked`) — never silently closed. This is "taking responsibility for a task": the owner owes a defined deliverable AND a measurable quality signal.

**Parallelism**: multiple owners `in_progress` simultaneously (self + subagents + cloud), but each owner holds ≤1 in_progress. Native subagents already parallelize; this registry just tracks them across sessions (which native spawn does not).

## Complex-task protocol (单会话高难度工作 — 难度，非长度)

**触发信号**（满足 ≥1 即启用，不启用就直接干活别套流程）：
- 多约束（同时满足性能/安全/兼容/成本等）
- 多可行方案（≥2 条路径需取舍）
- 高影响半径（动核心模块/DB schema/公共API）
- 多依赖（改 A 连带改 B/C/D）
- 输出不可轻信（安全审查/数据迁移/并发逻辑——必须验证才信）
- 单视角有盲区风险（需对抗式审查）

触发后按 complexity 分级执行（别对中等复杂任务套完整流程——那是过度流程化）：

- **`complexity: medium`** → EODVC-lite：Explore（快速枚举，1-2 子代理）→ Decide（1 分钟选型，记录理由）→ Verify（基本检查，非交叉验证）→ 跳过 Codify。适用：有 2 个方案要选但不涉及安全/不可逆。
- **`complexity: high`** → 完整 EODVC 五步（见下）。适用：多约束/高影响半径/输出不可轻信/需对抗审查。

完整 EODVC 循环（`high` 专用，不要跳步，跳步是复杂任务最常见的失败模式）：

### 1. Explore — 探索问题空间，不是第一个方案
- 用子代理**并行**探索（串行会锚定在首个假设上）。每个子代理 handoff：写发现到 `.task2win/tasks/T<id>-explore.md`。
- 探索的是"有哪些可能"，不是"确认我猜的那个"。
- capability-fit 先查：探索若需长上下文/视觉/代码执行，确认当前模型支持，不支持就按能力匹配表换 owner。

### 2. Options — 强制枚举 ≥2 方案（含"不做"选项）
- 每个方案写：做什么 / 代价 / 风险 / 什么情况会反例。写入 `.task2win/tasks/T<id>-options.md`。
- **禁止只列1个方案就开干**。这是复杂任务头号失败模式。

### 3. Decide — 用 tradeoff matrix 选定，带理由
- 记录：选了什么 / 为什么 / 放弃了什么 / 什么条件触发重选。
- 高风险决策（不可逆/影响他人）→ **升级给 human（block 任务）**，不自己拍板。
- 决策写入 MEMORY.md `## Architecture decisions`。

### 4. Verify — 不信输出，强制验证门
- 安全/数据/并发类 → **独立交叉验证**（第二个子代理或测试，非自己复查自己）。
- capability-fit：验证需代码执行而当前模型无沙箱 → 委派 `cloud`/`worktree`。
- 验证门不过 → 回 Options，**不硬推**。
- handoff 未满足 → 禁止 `done`。

### 5. Codify — 解决了非显然问题就沉淀（Hermes 式）
- 写入 SKILLS-LEARNED.md：症状/根因/解法（含确切代码或命令）/陷阱（走过的死路）/触发复用条件。
- 只沉淀真·难题，常规编辑不入库。

### 对抗性审查模式（单视角盲区时启用）
借用 Claude Code agent-teams 的竞争假设范式：spawn N 个子代理，每个持一个假设/方案，**要求它们互相质疑（不只自证，要推翻他人）**。存活下来的假设更接近真相。每个子代理写独立文件，lead 综合。这比串行审查强，因为串行会锚定。

**实际 spawn 模板**（用于 T1.2 安全分析，写进 `subagent_ref` 后发出）：
```
Spawn 2 subagents on T1.2 security analysis. Each reads the same code but
takes an adversarial stance:
- Agent A (prosecution): "Assume this code has a vulnerability. Find
  concrete evidence to prove it. Name the attack vector and CWE."
- Agent B (defense): "Assume this code is secure. Find concrete evidence
  it resists known attack classes. Name the mitigations."
Each MUST write to a UNIQUE file: .task2win/tasks/T1.2-prosecution.md and
T1.2-defense.md. Do NOT let them talk to each other (independent contexts).
After both finish, you (lead) read both files, list every contradiction,
and resolve by re-examining the code — do NOT just average their verdicts.
```

### 复杂 × 长的协同
- 长任务里的某个 task 若标 `complexity: high` → 该 task 执行时走 EODVC，其余 task 正常走长任务协议。
- 一个长任务的关键决策点 → 临时切复杂协议做该决策，做完回长任务流。
- TASKS.md task 可加字段 `complexity: low|medium|high`，`high` 强制 EODVC。

## Long-task protocols (跨会话持久化)

### 1. Startup — read 4 files → one-line resume → reconcile with git diff → proceed. Let native Memories/Chronicle load ambiently alongside.

### 2. Running
- **Create task** (3+ steps, multi-turn, or referenced again): next ID (T1, T2; subtasks T1.1). Set `owner` per decision tree.
- **Status/owner change**: edit TASKS.md immediately.
- **Spawn subagent**: write task+handoff FIRST, then issue spawn prompt with task ID + file-write instruction + capability-fit assessment (NOT a model name).
- **Complex task detected** (EODVC trigger signals hit): switch that task to the Complex-task protocol above — don't just track it as a normal long-task item.
- **Milestone/blocker/spawn/return**: append CHECKPOINT snapshot.
- **Durable rule/architecture decision**: append to MEMORY.md.
- **Hard problem solved**: append to SKILLS-LEARNED.md (Hermes growth loop).
- **Compact imminent** (PreCompact hook): write CHECKPOINT NOW.

### 3. Delegation (non-self owner)
- `subagent`: write task+handoff → spawn with ID+file-write+capability-fit assessment → collect `.task2win/tasks/T<id>.md` → verify handoff → done.
- `worktree`: create worktree (Codex App), name branch, record path → 2nd session works there → merge → close.
- `cloud`: tell user exact Codex Web prompt → record cloud task/PR ref → pull & verify.
- `human`: `blocked` + `blocked_reason` → surface → user unblocks.

### 4. End (session end / "session end" / "wrap up")
Write MEMORY.md session summary + final CHECKPOINT. Ensure any solved hard problem is in SKILLS-LEARNED.md.

## When to activate

Two independent activation paths — a task may trigger one, both, or neither:

**Complex-task activation** (run EODVC, may NOT need `.task2win/`): any EODVC trigger signal hits (multi-constraint / multi-option / high blast radius / multi-dependency / output-untrustworthy / single-perspective-blindspot). This is about *how to do the work right now*, not persistence. A single-session hard refactor qualifies even if it finishes today.

**Long-task activation** (create `.task2win/`): user says "long task"/"跨会话"/"track this"/"don't lose progress"; work spans 3+ turns AND resumes next session; parallel delegation needed; user asks to save/restore. This is about *not losing state*.

**Both**: a hard refactor spanning 3 sessions → create `.task2win/` AND mark the refactor task `complexity: high` so each session's work on it runs EODVC.

**Do NOT activate either** for: one-shot questions, single-file edits, routine work with one obvious approach. Don't manufacture complexity — if there's genuinely one right answer, just do it.

When unsure: "This looks complex (multiple approaches/risk) — want me to run the EODVC explore-options-decide-verify loop? And does it span sessions (need .task2win/ tracking)?"

## Disciplinary rules

- Don't touch unrequested files to populate tracking — track only real work.
- One in_progress per owner; parallel owners allowed.
- Never mark done on failing/partial state — keep in_progress or block.
- Handoff must be met before done — no silent closures.
- Quality gate must be scored and pass before done — `done` requires both handoff-met AND quality-pass, not just one.
- Every subagent result file MUST end with a `## Trace` section — a result without Trace fails the handoff (process is auditable, not just outcome).
- Snapshots short — restore pointers, not transcripts. Cap 5.
- Verify before trusting memory — file contents name functions/paths true at write time; re-read actual code before acting on stale names.
- Only 4 files — no scratch.md/learning.md. Notes that don't fit go in CHECKPOINT "Unresolved".
- Codify only hard wins in SKILLS-LEARNED.md — not routine edits, or it becomes noise.
- Prefer native subagents for single-session parallelism; use this skill's registry only when state must survive sessions or delegation needs a contract.

## Error recovery

Things break. Have a recovery path for each:

- **Subagent crash/timeout**: task stays `in_progress` (NOT done). Write the failure to `notes` (time, error, how far it got). Decide explicitly: retry with a new subagent, fall back to `self`, or block for `human`. Never auto-retry in a blind loop — diagnose first.
- **CHECKPOINT.md corrupted/missing**: rebuild from TASKS.md (task statuses + notes) + `git log --oneline -20` + the last MEMORY.md session summary. Don't reconstruct from memory — read the artifacts.
- **TASKS.md corrupted**: rebuild from git history + CHECKPOINT snapshots + any `.task2win/tasks/*.md` files (each records what was done).
- **MEMORY.md unbounded growth**: when it exceeds ~500 lines, archive older `## Session summaries` and resolved `## Architecture decisions` (older than 90 days, superseded) into `.task2win/MEMORY-archive-YYYY-MM.md`. Keep only active rules + recent decisions + current session summary in MEMORY.md.
- **SKILLS-LEARNED.md bloat**: if routine entries leaked in, prune quarterly — keep only entries referenced or that solved a problem resurfaced >1 time.

## Multi-project coordination (跨项目协调)

When you use task2win across multiple projects/repos, `.task2win/` is per-repo — but you need to see and coordinate across them:

**Global project registry** — `~/.codex/task2win-projects.md` (one file, all projects):
```markdown
# task2win projects

## /path/to/project-a  (last active 2026-06-24)
- open tasks: T1, T1.2, T2
- in_progress: T1.2 (owner: self)
- next: finish auth refactor verify step

## /path/to/project-b  (last active 2026-06-23)
- open tasks: T3
- blocked: T3 (waiting on human decision on schema)
```
Update this file on session end (End protocol) for any project with active `.task2win/`. Lets you resume any project from any session: `Read ~/.codex/task2win-projects.md` to see the global picture.

**Soft cross-project references** — in TASKS.md notes, not as hard `depends_on`:
```
- cross_project_ref: /path/to/repo-b::T3  (waiting on their schema decision)
```
This is informational only — does NOT block the local task. Cross-project hard dependencies create cascading stalls; avoid them. If a task truly can't proceed without another repo's output, block it for `human` and let the user coordinate.

**Global reusable knowledge** — `~/.codex/task2win-global.md`: cross-project hard-won solutions (the Hermes growth loop, but project-agnostic). E.g. a tricky Docker networking fix that applies anywhere. Distinct from per-project `SKILLS-LEARNED.md` (project-specific gotchas). When you solve something in project A that's clearly reusable in B/C, also write a short entry to the global file.

**Multi-window/session awareness**: Codex App supports multiple windows. If you're running task2win in 2+ windows on the same repo simultaneously, each CHECKPOINT snapshot MUST record `session_id` (from the hook's stdin JSON) so you can tell which window's state you're reading. Two windows editing the same TASKS.md will conflict — if that happens, treat it like the parallel-write rule: each window owns distinct task IDs, never edit another window's in_progress task.

## Relation to Codex native features

- **Codex subagents** = the `subagent` owner's execution backend. This skill adds the task registry + handoff contract + cross-session tracking that native spawn lacks.
- **Codex Memories + Chronicle** = ambient context (auto-loaded). MEMORY.md holds *structured authoritative decisions* — don't duplicate ambient memory here.
- **Codex worktrees** = the `worktree` owner's backend. This skill tracks which worktree owns which task.
- **Codex Web (cloud)** = the `cloud` owner's backend.
- **AGENTS.md** = project conventions source of truth — don't duplicate into MEMORY.md.
- **planning-with-files** = single-session phase breakdown; this skill = cross-session durability + delegation. Use both.
- `.task2win/` lives in the repo, travels across local CLI, App, cloud, worktree sessions if repo shared.

## Quick start example (端到端，15 行走完)

```
User: "重构认证模块，有 3 种方案，怕选错"
→ task2win 检测：多方案（EODVC 触发信号）+ 单会话可完成 → complexity: high, 复杂激活, 暂不建 .task2win/
→ EODVC-1 Explore: spawn 2 子代理并行探索（一个查现有 auth 实现，一个查业界 3 方案的取舍）
    各写 .task2win/tasks/T1-explore-*.md（注：复杂激活也用 tasks 目录暂存，会话结束清理）
→ EODVC-2 Options: 强制写 ≥3 方案到 T1-options.md（含"不重构"选项）
→ EODVC-3 Decide: tradeoff matrix 选定 → 写理由 → 因涉及安全（不可逆）→ block 给 human 确认
→ Human 选方案 B
→ EODVC-4 Verify: spawn 独立子代理交叉验证实现，测试通过 → 验证门过 → 质量门打分 {completeness:3, correctness:3, constraints:3, pass:true}
→ EODVC-5 Codify: 写入 SKILLS-LEARNED.md（这次踩的 token 刷新竞态坑，含确切修复代码）

User: "这个重构要分两天做，明天继续"
→ 长任务激活：建 .task2win/，TASKS.md 记 T1(complexity:high)，写 CHECKPOINT 快照
→ session end：MEMORY.md 写会话摘要 + 更新 ~/.codex/task2win-projects.md
→ 次日 session start：读 4 文件恢复 → "Resuming T1 — continue verify step on auth refactor"
```

