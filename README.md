# task2win

A fused **complex-task + long-task orchestration skill** for [Codex App](https://developers.openai.com/codex). Composes with Codex's native subagents / Memories / Chronicle / worktrees — fills the gaps Codex lacks natively.

## What it does

Codex App is strong at single-session coding and parallel subagent spawns, but weak at two things this skill fixes:

- **Complex tasks** (hard, not necessarily long) — multi-constraint / multi-option / high-blast-radius / output-untrustworthy work. Needs structured exploration, adversarial review, and verification gates, not just a task list.
- **Long tasks** (durable, not necessarily hard) — work spanning `/clear` or restarts. Needs task IDs with status lifecycle, checkpoint recovery, skill codification, delegation handoff contracts.

Many real tasks are **both** (a hard refactor spanning 3 sessions). task2win detects which dimensions apply and runs only those protocols.

## Fused sources

| Source | Borrowed |
|--------|----------|
| [MiMoCode](https://github.com/XiaomiMiMo) | Task tree with status lifecycle + checkpoint writer + 4-layer memory |
| [Hermes Agent](https://hermes-agent.org) (Nous Research) | Automatic skill codification — solve-once-remember-forever + growing persistent memory |
| [Claude Code](https://docs.claude.com/en/docs/claude-code) | Owner/handoff delegation model + adversarial debate (agent-teams) |
| [Volcano AgentKit](https://www.volcengine.com/product/agentkit) (FORE 2026) | Trace (process observability) + quality gate (measurable done) — inspired by its reliable/controllable/measurable framing |
| Codex native | subagents / Memories / Chronicle / worktrees — composed, not duplicated |

## What Codex already has (we don't replace)

- Parallel subagent spawn (manual trigger)
- Memories + Chronicle (ambient context)
- Worktrees, Codex Web (cloud), automations

## What this skill adds

| Capability | Codex native? | task2win adds |
|-----------|---------------|----------------|
| Cross-session task tree | ❌ ephemeral | `.task2win/TASKS.md` — status lifecycle surviving `/clear` & restart |
| Checkpoint recovery | ❌ none | `.task2win/CHECKPOINT.md` — work-snapshot restore |
| Skill codification | ❌ free-form memories | `.task2win/SKILLS-LEARNED.md` — Hermes-style solve-once-remember-forever |
| Complex-task discipline | ❌ ad-hoc | EODVC loop (Explore → Options → Decide → Verify → Codify) + adversarial review + verification gates |
| Capability-fit assessment | ❌ none | Detects when the current model can't support a task's demands (vision / long-context / reasoning / sandbox) and surfaces mitigations — without recommending a specific model |
| Delegation contracts | ❌ spawn-and-forget | Owner assignment (`self`/`subagent`/`worktree`/`cloud`/`human`) + handoff accountability |
| **Execution Trace** | ❌ black-box results | Every subagent result file ends with a `## Trace` section (tools, files, decisions, dead ends, cost) — process is auditable, not just outcome |
| **Quality gate** | ❌ binary done | 3-dimension scoring (completeness / correctness / constraint-adherence) before `done` — makes "done" measurable, not rubber-stamped |
| Multi-project coordination | ❌ | Global project registry + soft cross-project refs + global reusable knowledge |

## Install

Copy the `task2win/` folder into your Codex skills directory:

```bash
# macOS / Linux
cp -r task2win ~/.codex/skills/

# Windows PowerShell
Copy-Item -Recurse task2win $env:USERPROFILE\.codex\skills\
```

Codex discovers it automatically on next session. The skill is `user-invocable` and triggers on keywords like "复杂任务", "长任务", "跨会话", "委派", "session end", "恢复进度".

## The four files (per project)

```
.task2win/
├── TASKS.md           # task registry + delegation contracts (owner, handoff, status, complexity)
├── CHECKPOINT.md      # work-snapshots — the resume pointer Chronicle can't be
├── MEMORY.md          # structured decisions, rules, durable knowledge, session summaries
└── SKILLS-LEARNED.md  # Hermes-style codified hard-won solutions
```

Plus two global files (cross-project):
- `~/.codex/task2win-projects.md` — global project registry
- `~/.codex/task2win-global.md` — cross-project reusable knowledge

## The EODVC loop (complex-task protocol)

Triggered when a task hits complexity signals (multi-constraint / multi-option / high blast radius / output-untrustworthy / single-perspective-blindspot):

1. **Explore** — parallel subagents explore the problem space (not confirm the first guess)
2. **Options** — force-enumerate ≥2 approaches including "do nothing"
3. **Decide** — tradeoff matrix + rationale; high-risk decisions escalate to human
4. **Verify** — independent cross-verification (not self-review); verification gate must pass before `done`
5. **Codify** — if a non-obvious problem was solved, write to SKILLS-LEARNED.md

`complexity: medium` tasks run a lighter EODVC-lite (skip Codify, basic verify). Only `high` runs full five steps.

## Hooks (cross-platform)

SessionStart captures the current model into `.task2win/.current-model` (for capability-fit assessment). Stop / PostToolUse / PreCompact remind the agent to checkpoint. All hooks ship both `command` (bash) and `commandWindows` (PowerShell) variants.

## License

MIT — see [LICENSE](LICENSE).

## Acknowledgments

Built by fusing ideas from MiMoCode, Hermes Agent (Nous Research), and Claude Code, then composed with Codex's native capabilities.
