---
name: agent-delegation
description: Use when delegating work to background subagents or parallel workers, selecting worker models across model families, or coordinating multi-branch worktree waves without shared-file conflicts.
---

# Agent Delegation

Keep the main thread responsive by handing independent work off to parallel background workers in isolated worktrees, match every worker to its parent's model family and provider, and reconcile shared index files centrally after each wave.

## Model-Family Worker Mapping

The parent session's model family determines every worker's model. **Never cross model families or providers** when spawning a worker.

| Family | Plan | Build | Workers |
|---|---|---|---|
| Google / Gemini | carbon | neon | hydrogen |
| Anthropic | Opus | Opus | Sonnet |
| DeepSeek | parent's DeepSeek model | same | same |
| GPT | Sol | Terra | Luna |

### Selection Rules

- **Identify family from the model ID/name, not the provider alone** — multi-family providers (e.g. `github-copilot`, `commandcode-plan`) serve models from multiple families.
- **One worker model per family:** Every worker in a family uses that family's single worker tier (no separate "mechanical-work" model like Haiku).
- **Set the worker model explicitly on every subagent call** rather than letting a worker inherit an Opus/Plan/Build model by default.
- **Do not pin a static model on a worker agent definition** — resolve the worker model at call time against the parent's exact provider.
- **If the parent's provider does not offer that family's worker:** never switch providers or families. Either omit the override so the child inherits the exact parent model, or report the worker unavailable.
- **If the harness has no per-call model selector:** state that limitation plainly and rely on exact-parent inheritance rather than implying a family-specific worker was selected.

## Parallel Worktree Waves

In build mode, hand off edits, tests, investigations, and branch/PR work to background workers. Keep the main thread for quick lookups (a handful of reads/greps), reviewing worker diffs, and reconciling shared files. (Plan mode stays read-only.)

1. **Dispatch independent items together as one wave** of parallel background workers, not one at a time.
2. **Isolate each worker in its own worktree and branch** — never let two workers share a working tree or touch the main checkout.
3. **Pass full context and safety rules** (or instruct the worker to read `AGENTS.md` first).
4. **Keep shared index files off-limits to workers:** instruct workers not to edit `AGENTS.md`, `plan/0-backlog`, or other shared index files. Workers return proposed index entries in their report; the main thread applies them in one consolidated PR after the wave completes so parallel workers never conflict.
5. **Verify every report before passing it on:** review the diff and check results yourself — a worker's "verified" is a claim, not a check.

## Background Status Discipline

- After launching background work, state clearly what is in progress.
- If the user sends another message while background work is still running, promptly report what is still in flight and the next step.
- **Never imply background work is complete** until its completion notification has actually arrived.
- If background subagents fail because an environment flag is missing, report the failure and ask before falling back to a blocking main-thread run.

## Quick Reference

| Situation | Required behavior |
|---|---|
| Spawning a worker | Match parent's family + provider from the Workers column; never cross families or providers |
| Multi-family provider | Determine family from model ID/name, not provider name |
| Worker tier unavailable on provider | Inherit exact parent model or report unavailable; never switch provider/family |
| Multiple independent tasks | Launch together in one parallel wave, each in its own worktree and branch |
| Shared files (`AGENTS.md`, `plan/0-backlog`) | Workers leave untouched; main thread reconciles in one PR after the wave |
| Worker reports "verified" | Review diff and checks yourself before reporting success |
| User messages while workers run | State what is still running; never imply completion early |

## Red Flags — STOP

- Letting a worker inherit Opus/Plan/Build when a family worker model is available.
- Picking a worker from a different family (e.g. a GPT or Claude worker for a DeepSeek parent) because the same provider lists it.
- Pinning a hardcoded model in a static worker agent definition.
- Letting parallel workers edit `plan/0-backlog` or `AGENTS.md` simultaneously.
- Forwarding a worker's "all tests pass" claim without checking the diff and output.
- Implying background tasks finished before their completion notifications arrive.
