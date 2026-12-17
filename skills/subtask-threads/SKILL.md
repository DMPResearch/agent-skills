---
name: subtask-threads
description: Orchestrate subtasks in T3 Code as top-level root threads so the owner can track them easily on mobile, and automatically settle every subtask thread as soon as it finishes. Use whenever spawning subtasks, delegated workers, code reviewers, or multi-model visual critics in T3 Code.
---

# Subtask threads (root tracking + auto-settle)

When running subtasks, parallel workers, code reviews, or visual UI checks in
T3 Code, keep the owner's thread list **transparent while running and clean
once done**:

1. **Launch subtasks as top-level root threads** (not buried nested subthreads)
   so the owner can see and open every active subtask directly from the main T3
   Code list on mobile.
2. **Automatically settle every subtask thread as soon as it finishes** so the
   root list never fills up with stale completed or failed helper threads.

## 1. Launching a subtask thread

Use `t3_thread_launch` (not hidden background loops):

- **Title**: short, scannable, and named with the model/role when helpful
  (e.g. `Visual UI check (Claude Opus): Ereno staging`, `Fix Explore stat tile clipping`).
- **Model selection**: pick the right provider/model for the job (for example,
  Claude Opus `claudeAgent / claude-opus-5-5` for focused UI/code subtasks or
  reviews, and cross-family models for `cross-review` / `visual-ui-check`).
  Call `orchestrator_capabilities` once per thread before choosing a provider.
- **Completion notification**: pass `notifyOnCompletion: true` whenever this
  parent thread will read and act on the result.
- **Workspace strategy**:
  - **Read-only critics / researchers / coordinated single-owner edits**:
    `workspaceStrategy: { type: "existing_worktree", worktreePath: "<current worktree>" }`.
  - **Independent parallel code edits**:
    `workspaceStrategy: { type: "worktree", baseRef: "<base>", startFromOrigin: <bool> }`
    so two agents never edit the same file at the same time.
- **In your reply to the owner**: always cite each launched thread using its
  exact verbatim `link` returned by `t3_thread_launch` (never a bare title or
  raw thread id).

## 2. Waiting & reading results

- Do **not** poll in a tight loop (`sleep`, repeated status checks). Wait for
  the completion notification or continue independent work in parallel.
- Once a subtask finishes, call `t3_thread_read` (`view: "messages"`,
  `maxCharsPerItem: 20000`) to read its full output (and `view: "activity"` if
  it failed so you see the exact error).

## 3. Auto-settle on completion (mandatory)

As soon as a subtask thread's run reaches a terminal state (`completed` or
`failed`) and you have read its result:

1. Call `t3_thread_organize({ threadId, action: "settle" })` immediately.
2. Do this for **every** subtask thread you spawned — including failed,
   rate-limited, or replaced critic runs — before replying to the owner.
3. Never settle a thread that is still actively running, and never settle the
   parent conversation unless the owner explicitly asked to settle it.

## 4. Reporting to the owner

- Summarize what each subtask returned (or fixed), linking each settled thread
  by its verbatim `link`.
- If a provider hit a usage limit or failed, settle the failed thread, note
  why in one line, and launch a replacement from an available model family when
  needed (for example in `cross-review` or `visual-ui-check`).
