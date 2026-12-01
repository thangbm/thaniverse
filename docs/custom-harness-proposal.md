# Proposal: a custom harness for Thaniverse

Status: draft for review. Inputs: `sample-harnesses/deepseek-harness` (TypeScript, "dsh") and `sample-harnesses/harness2` (Python, "Harness²"), plus the current `packages/py_core` + `apps/factory` code.

## 1. What the two samples actually are

They solve different problems, which is why they are useful together.

| | deepseek-harness | harness2 |
|---|---|---|
| Question answered | How do you *build* a runtime that is safe, replayable and extensible? | How do you *improve* a harness automatically per task, without ground truth? |
| Shape | ~60 TS packages on Cordis (plugin/DI framework), Web/Desktop/ACP/SDK front ends | ~7k lines of Python orchestrating external agents (OpenCode, Codex) as a frozen "substrate" |
| Core idea | Everything is a plugin; an append-only event log is the single source of truth | The harness is *data* (8 editable components); improve it by Propose → Probe → Compose |
| Weak spot for us | Huge surface, Cordis dependency, UI/desktop/IM scope we don't need | No runtime of its own; Linux-only; 4k rollouts per task is expensive |

## 2. What to take from each

### From deepseek-harness (runtime design)

1. **Event-sourced session log.** `deriveMessages()` projects model history from an append-only log. Rule: *"model-visible means logged"* — every model input must be reconstructable from the log. Fork, resume, transcripts, telemetry all derive from it.
2. **Turn/step model with typed hooks.** `turn/start → step/start → request → stream → tool/call* → tool/result* → step/end`. Hooks come in three kinds: waterfall (can transform, must call `next()`), serial, notify.
3. **Tool pipeline as middleware.** `pre-execute` (permission, sandbox) → monotonic guards (deny-only, can't be reordered away) → `execute` (timeout/retry around dispatch) → `post-execute` (accept/block/replace/add context) → finalize. Failed steps still record a result for every tool call, so history never has orphaned calls.
4. **Fail-closed approval.** Outcome is closed: `allowed-once | rejected | cancelled | unavailable`; anything but `allowed-once` denies. Policy `ask | never` (never = headless/CI).
5. **Capability seams** = Definition + Provider + Consumer. fs, shell, subprocess, sandbox share one execution world, so swapping to a remote sandbox moves bash/LSP with it.
6. **Compaction as logged, locked operation.** `compaction/start → summary → end`; an orphaned `start` is detectable crash evidence. The summary is appended with a replace-range op, not by rewriting history.
7. **Cache-safe context.** Changing runtime facts (approval policy, cwd, todos) appends a new snapshot after retained history instead of rewriting the system prompt, preserving the prompt-cache prefix.
8. **Smaller wins:** spill (big tool output to disk with a pointer), repeat-tool-reminder guard, timeout policy, branded ids, goals with compare-and-set revisions, subagent depth/capacity limits, an `AGENTS.md` + postmortems + "defensive patterns" docs culture.

### From harness2 (improvement design)

1. **Harness-as-data.** Eight components: system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins. A `SurfaceSpec` declares which paths are editable; `is_allowed()` is a pure predicate; path escapes (`..`, absolute) are rejected.
2. **Omitted-is-inherited edit contract.** A proposal emits only what it changes; everything else carries over. Diffs stay small and auditable.
3. **Propose–Probe–Compose.** Propose edits (general + domain-specific), probe them by actually running the task, compose from *behavioural contrasts between runs* — no ground-truth feedback needed.
4. **Evidence as files, not prompt text.** The proposer gets a directory (`task.md`, full `rollouts/`, `deliverables/`, `harness/`, `library/`, `MISSION.md`) and a short pointer prompt, so nothing is truncated.
5. **Experience library.** Per-domain store of adopted harnesses + `EXPERIENCE.md` (cue / lesson / evidence). Retrieval is by construction (a domain only holds same-domain entries).
6. **Robustness habits.** Invalid proposals get one retry, then inherit the current harness (`fell_back`); anonymized, seeded-shuffle candidate ids for the selector; cost ledger; resumable runs keyed on saved config; prompts forbidden from mentioning "benchmark/rubric/score" (leak guard).
7. **Three independent axes:** method, substrate, benchmark. Each is a value/adapter, not a code path.

### What not to copy

Cordis/DI framework, 60-package split, Web/Desktop/IM/ACP front ends, i18n of every doc, JSONL+zstd versioned migration chain (premature), recursive improvement at 4k rollouts/task. Their value is the *invariants*, not the volume.

## 3. Where Thaniverse is today

`packages/py_core` already contains good seeds of dsh ideas, implemented as module-level globals:

| Existing | Seed of | Gap |
|---|---|---|
| `history.py` cap / strip / fit + `locked()` prefix | spill + cache-safe history | Mutates the message list in place; nothing logged; not replayable |
| `compact_agent.py` (`<summary>` handoff, `safe_boundary`) | compaction seam | No start/end lock; replaces messages destructively |
| `context.py` `reminder()` (env, todos, git changes) | runtime-context snapshots | Appended ad hoc each turn, not logged |
| `permissions.py` (allow/ask/deny globs) | approval policy | No fail-closed outcome type, no `never` mode, no audit event |
| `sandbox.py`, `win_sandbox.py` | sandbox seam | Called directly by tools, no provider interface |
| `todo.py`, `skills.py` | todo/skill plugins | Global state (`TODOS`, `SKILLS`, `SEEN`, `LAST_STATE`) |
| `apps/factory/cli/agent.py` | agent loop | One flat `while True`; no turn/step, no cancellation, no hooks, no tool-call recording on failure |

So the proposal is mostly **un-globalising and logging what already exists**, not a rewrite.

## 4. Proposed architecture

Small Python kernel, plugins above it, harness spec as data, improver on top.

```
apps/
  factory/            CLI front end (keeps working throughout)
  improver/           later: Propose–Probe–Compose driver
packages/
  kernel/             session log, projection, turn/step loop, hook bus, service registry
  llm/                provider seam + capabilities (openai_compat incl. Ollama first)
  tools/              tool registry + pipeline (pre / guards / around / post)
  seams/              fs, shell, sandbox, approval — Definition + Provider each
  plugins/            generic: todo, skills, history (cap/strip/fit), compaction, guards, subagent, goal
  harness_spec/       load/validate/diff harness directory (8 components)
bundles/
  coding/             coding tools, bash policy, git reminders, coding harness dir (first bundle)
apps/server/          later: event stream + command API for web/desktop
```

### 4.1 Kernel invariants (adopted from dsh, kept tiny)

- **I1 Append-only log.** `Session` = list of typed events (dataclasses → JSONL). No event is mutated or deleted.
- **I2 Model-visible means logged.** `project(log) -> messages` is a pure function. Anything the model sees (reminders, summaries, todos) is an event.
- **I3 Every tool call gets a result.** On crash/cancel/timeout the loop writes a synthetic error result.
- **I4 Fail closed.** Approval/guard errors or absence = deny.
- **I5 Cache-prefix stability.** System prompt + locked summary are append-only between compactions; runtime state changes append snapshots.
- **I6 Hooks, not forks.** Behaviour is added by registering a hook/service, never by editing the loop.

### 4.2 Hook bus (minimal)

Three primitives only: `waterfall(name, value)`, `serial(name, payload)`, `notify(name, payload)`. Registrations return a disposer; a plugin's registrations are unwound on unload (the one good idea of Cordis we can afford, ~100 lines, no framework).

Initial hook points: `pre_step`, `request`, `tools.pre_execute`, `tools.execute` (around), `tools.post_execute`, `turn_stopping`.

### 4.3 Harness spec (from harness2)

A harness is a directory, loaded at session start and recorded in the log header (so a run is reproducible from `log + harness hash`):

```
harness/
  system_prompt.md      c1
  guardrails.md         c2   always-on rules
  memory.md             c3   durable facts
  tool_guidance.md      c4
  subagents/<name>.md   c5
  skills/<name>/SKILL.md c6   (existing skills.py format)
  scripts/*.py          c7
  plugins/*.py          c8   hook registrations
  harness.yaml          manifest + SurfaceSpec (editable paths, size caps)
```

This gives a clean boundary: *kernel/seams are frozen infrastructure; the harness directory is the only thing an improver may edit.* Same stance as harness2's "OpenCode is frozen".

### 4.4 Improver (phase 4, optional)

Reuse harness2's loop shape on our own runtime, in a **cheap configuration first**:

1. Run task with base harness → log is the rollout (free, because of I1/I2).
2. Build evidence dir from logs (`task.md`, `rollouts/`, `harness/`, `library/`).
3. Proposer (LLM) emits omitted-is-inherited edits, validated by `harness_spec.is_allowed`.
4. Probe: rerun with candidate; compose or select (anonymized ids); fall back to base on invalid.
5. Reflection appends to a per-domain library.

Start with `k=1` sequential only. Parallel and library retrieval come after we have measurements.

## 5. Phased plan

| Phase | Deliverable | Exit criterion |
|---|---|---|
| **0 Baseline** | Fix the pending `llm.py` default; add pytest, ruff; a 10-task smoke eval run via current `agent.py` | Reproducible score + cost number to beat |
| **1 Kernel** | `Session` log + `project()`; turn/step loop replaces `while True`; tool-call-always-has-result; JSONL persistence; `--resume` | Replaying a log reproduces byte-identical requests (test) |
| **2 Pipeline + seams** | Tool pipeline hooks; approval outcome type + `ask/never`; permissions & sandbox behind seam interfaces; remove module globals | Headless run with `never` policy denies correctly; Windows + POSIX sandbox both pass the same seam tests |
| **2b Providers** | `llm` seam + `capabilities`; `openai_compat` provider verified against one hosted model and one Ollama model; `providers.yaml`; tool-call validation/repair step | Same smoke eval runs on both providers; compaction threshold derives from model capabilities |
| **3 Context plugins** | history cap/strip/fit, compaction (start/summary/end lock), runtime-context snapshots, todo, skills, repeat-tool guard — all as plugins | Long-session test stays under budget with unchanged cache-prefix hash between compactions |
| **4 Harness spec** | `harness_spec` loader, manifest, validator, diff; log header records harness hash | Swap harness dir without touching code; invalid/escaping paths rejected |
| **4b Bundles + server** | Split `bundles/coding` from core (import-boundary test); `apps/server` exposing event stream + commands; CLI and server share one runner | A scripted client drives a full coding task over the server API with remote approval; a second toy bundle boots on the same core |
| **5c Workspaces** | `Workspace` seam with `local`, `container` (Docker/Podman) and `ssh` providers; `WorkspacePath`; descriptor events; shared conformance suite | Same coding task passes on local, container and ssh workspaces from a Windows host; cancel kills the full process tree in each; secrets never appear in logs |
| **5 Subagents + goals** | Child sessions (depth/capacity limits), goal CAS revisions | Parent/child logs linked; limits enforced by tests |
| **6 Improver** | harness2-style `k=1` loop | Beats Phase 0 baseline on held-out tasks at acceptable cost, else stop |

Each phase ships behind the working CLI; no big-bang cutover.

## 6. Mapping current files

- `history.py` → `plugins/history` (same cap/strip/fit logic; decisions emitted as events)
- `compact_agent.py` → `plugins/compaction` (same prompt; add lock events, replace-range projection)
- `context.py` → `plugins/runtime_context` (`SEEN`, `LAST_STATE` become per-session state)
- `permissions.py` → `seams/approval` + `plugins/bash_policy`
- `sandbox.py`/`win_sandbox.py` → `seams/sandbox` providers
- `todo.py`, `skills.py` → plugins with per-session state
- `config.py` → settings object injected into the kernel (no import-time `os.environ[...]` crashes)

## 7. Risks

- **Over-engineering.** dsh's complexity is its cost. Mitigation: kernel capped at roughly 1k lines; every abstraction must be justified by a phase exit criterion.
- **Python: latest stable only (decided).** Keep `requires-python` on the newest stable minor; CI on that version alone. Accept the narrower contributor environment in exchange for no compatibility code.
- **Pydantic v2 (decided)** at event, tool-argument, config and API boundaries; plain dataclasses on hot paths.
- **Remote and container workspaces (decided, scheduled as Phase 5c).** Likeliest trouble: Windows host with Linux workspace, and cancel across process boundaries.
- **Improver cost/benefit unproven.** harness2 reports gains on GLM-5/Gemini Flash benchmarks, not on a DeepSeek-class coding agent. Gate Phase 6 on Phase 0 measurements.
- **Safety.** Both samples are explicit that sandboxing is not a guarantee. Keep denylist + sandbox + approval layered and document limits as dsh's `SAFETY.md` does.
- **Windows.** harness2 is POSIX-only; dsh has Windows ACL work worth reading (`packages/sandbox/sandbox-windows-acl`, postmortem 0004) before extending `win_sandbox.py`.

## 8. Decisions (resolved)

1. **Scope: coding agent first, built as a reusable core.** The kernel and seams know nothing about code. Everything coding-specific (bash/read/write/str_replace tools, git-change reminders, bash policy, coding system prompt) lives in a `coding` **bundle** (dsh's profile/bundle idea, without Cordis): a bundle = a list of plugins + a harness directory. A later "work agent" is a second bundle (office tools, different harness dir) over the same core. Rule: if a kernel/seam module imports from `bundles/coding`, it is a bug.
2. **Self-improvement stays in scope, last phase (6),** gated on the Phase 0 baseline. Phases 1–5 must keep its prerequisites true: logs are complete rollouts, harness is a hashed directory, runs are resumable.
3. **Multiple providers, including local Ollama.** See 8.1.
4. **Front ends: CLI first, then server, then desktop/web.** See 8.2.

### 8.1 Provider seam

`llm` is a Definition with a small interface: `stream(request) -> events` where events are `text_delta | reasoning_delta | tool_call | usage | end`, plus a `capabilities` record per model (context window, tool calling, parallel tool calls, reasoning effort, vision, cache reporting).

Providers, in order:
1. `openai_compat` (covers OpenAI, DeepSeek, OpenRouter, vLLM, LM Studio, and Ollama's `/v1` endpoint) — this is what `llm.py` already is.
2. `ollama` native (`/api/chat`) only if the compat endpoint proves lacking (tool-call quirks, `num_ctx`, keep-alive, model pull/list).
3. `anthropic` native later.

Design consequences taken from dsh's adapter-owned capabilities:
- The loop never assumes capabilities; it reads them. Compaction thresholds come from `capabilities.context_window` (replaces the global `CONTEXT_WINDOW`), so a small local model compacts earlier.
- Local models often emit malformed or no tool calls: add a tool-call repair/validation step in the tool pipeline (`pre_execute` argument validation, one corrective retry logged as an event) rather than provider-specific hacks.
- Usage/cache fields are optional; Ollama may not report cached tokens, so the cache-prefix test (Phase 3) must run against a provider that does.
- Model selection is a session event (`model/selected`), so resume and fork are faithful.
- Config: a `providers.yaml` (name, kind, base_url, key env var, models) replaces import-time `os.environ["BASE_URL"]`.

### 8.2 Front-end strategy

The kernel emits the session event stream and accepts commands (`send`, `cancel`, `approve`, `set_model`); it never prints or reads stdin. Front ends are adapters:

| Stage | Adapter | Notes |
|---|---|---|
| 1 | **CLI** (`apps/factory`) | In-process; renders events; approval prompt is an answerer plugin |
| 2 | **Server** (`apps/server`) | Same events over SSE/WebSocket + JSON-RPC commands; auth token, localhost bind by default; approval answerer is remote |
| 3 | **Web UI**, then **desktop** | Web client consumes the server API; desktop = thin shell launching the server (dsh does exactly this: Electron starts a host that runs the normal profile) |

Because approval is an answerer chain with fail-closed default, a front end that disconnects mid-ask yields `unavailable` → deny, never a hang or silent allow. Cancellation (`cancel` → abort in-flight stream and tools, still emit results per I3) is required in Phase 1, since a server cannot rely on Ctrl+C.

The server must exist as a Phase-2.5 milestone *before* any UI work, so the API is designed from the event model rather than from a UI.
