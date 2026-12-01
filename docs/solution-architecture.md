# Thaniverse Harness: Solution Architecture

Status: draft v0.1. Derived from `docs/custom-harness-proposal.md`. That document says *why*; this one says *what is built and how the parts connect*.

## 1. Goals and constraints

| # | Goal | Consequence for the design |
|---|---|---|
| G1 | Coding agent first, reusable core for other work agents | Core never imports from a bundle; bundles are the only place domain knowledge lives |
| G2 | Multiple providers incl. local Ollama | Provider seam with per-model capabilities; no global model constants |
| G3 | CLI now; server, then web/desktop | Kernel is headless: events out, commands in |
| G4 | Replay, resume, fork, audit | Append-only log is the single source of truth |
| G5 | Self-improvement later | Harness is a hashed directory; every run log is a complete rollout |
| G6 | Safe by default | Fail-closed approval, layered guard + sandbox, documented limits |
| G7 | Small | Kernel ≲ 1k lines; no DI framework; Python only |

Environment: **latest stable Python** (currently pinned `>=3.15` in `pyproject.toml`; bump the pin when a newer release is stable, and keep CI on latest only), uv workspace, **pydantic v2** at all boundaries, Windows and POSIX hosts, and local, container and remote workspaces.

Decisions recorded: Python latest (no backward-compat shims); pydantic v2 for events, tool args and config; remote and containerised workspaces are first-class and scheduled (section 5.2, phase 5c).

## 2. System context

```mermaid
flowchart LR
  user([User])
  subgraph FE[Front ends]
    cli[CLI]
    srv[Server: SSE/WS + JSON-RPC]
    web[Web UI / Desktop shell]
  end
  subgraph RT[Runtime]
    runner[Runner]
    kernel[Kernel]
    plugins[Plugins and Bundle]
    seams[Seams: llm fs shell sandbox approval]
  end
  llm[(LLM providers: hosted / Ollama)]
  os[(Workspace, processes, network)]
  store[(Session store: JSONL)]
  user --> cli --> runner
  user --> web --> srv --> runner
  runner --> kernel
  kernel --- plugins
  kernel --> seams
  seams --> llm
  seams --> os
  kernel --> store
```

Front ends talk only to the **Runner**, via commands and an event stream. The kernel does not know which front end exists.

## 3. Layering and dependency rules

```
L5  apps/factory (CLI)   apps/server            apps/improver (phase 6)
L4  bundles/coding       bundles/<future>
L3  plugins/*            (generic: todo, skills, history, compaction, guards, subagent, goal)
L2  seams/*              (llm, fs, shell, sandbox, approval: Definition + Providers)
L1  kernel               (events, log, projection, bus, registry, loop, runner)
L0  harness_spec         (load / validate / diff / hash harness directory)
```

Rules (enforced by an import-linter test in CI):

1. A layer may import only from layers below it. Exception: L5 may import L4.
2. `kernel` imports nothing outside stdlib and `harness_spec`.
3. Seam *Definitions* (interfaces) live in L2; *Providers* are separate modules and are only imported by composition code (bundle or app), never by plugins.
4. Plugins talk to each other through registered services and hooks, never by direct import.
5. No module-level mutable state anywhere. State is per-`Session` or per-service-instance.

### Workspace layout

```
packages/
  harness_spec/        L0
  kernel/              L1   events.py log.py projection.py bus.py registry.py loop.py runner.py
  seams/               L2   llm/ workspace/ approval/   (each: definition.py + providers/; workspace = fs + shell + sandbox)
  plugins/             L3   todo/ skills/ history/ compaction/ runtime_context/ guards/ subagent/ goal/
bundles/
  coding/              L4   tools/ policy/ harness/ bundle.py
apps/
  factory/             L5   CLI
  server/              L5   API
  improver/            L5   phase 6
```

Migration of existing `py_core` files is in section 12.

## 4. Kernel

### 4.1 Event log

An event is an immutable, JSON-serialisable record:

```python
@dataclass(frozen=True)
class Event:
    seq: int                 # dense, per session, assigned by the log
    id: EventId              # branded str, unique
    ts: float                # wall clock, informational only
    type: str                # e.g. "user/message"
    turn: TurnId | None
    step: StepId | None
    data: Mapping[str, Any]  # schema per type, validated on append
```

Storage: one JSONL file per session, `sessions/<project>/<session_id>/session.v1.jsonl`. Appends are `write + flush + fsync` per event batch; the first line is a header (`format_version`, `harness_hash`, `bundle`, `created`, `parent` for forks). Readers refuse unknown future versions. No migrations in v1; the version field exists so we can add them later without guessing.

Event types (v1):

| Group | Types | Model-visible |
|---|---|---|
| session | `session/start` `session/model` `session/policy` `session/end` | no (state) |
| turn/step | `turn/start` `turn/end` `step/start` `step/end` | no |
| messages | `system/message` `user/message` `assistant/message` `assistant/attempt` | yes (except attempt) |
| tools | `tool/call` `tool/result` | yes |
| approval | `approval/asked` `approval/decided` | no (audit) |
| context | `context/snapshot` `todo/write` `fs/observed` | snapshot yes |
| compaction | `compaction/start` `compaction/summary` `compaction/end` | summary yes |
| history | `history/trim` (spill pointer, strip, drop) | changes projection |
| subagent | `subagent/spawn` `subagent/result` | result yes |
| error | `error/provider` `error/tool` `error/cancelled` | no |

`assistant/attempt` keeps failed or cancelled attempts for audit without entering model history.

### 4.2 Projection

```python
def project(log: Sequence[Event], *, projections: Sequence[Projection]) -> list[Message]: ...
```

Pure function. Base rule: model-visible events map to messages in `seq` order. Plugins register **pure message projections** (e.g. `history/trim` replaces a tool result's content; `compaction/summary` shadows a seq range). Order of projections is fixed by registration order and recorded in the header, so replay is deterministic.

**Invariant tests (kernel test suite):**
- I2: for every recorded `step/start`, re-projecting the log prefix reproduces the exact request messages that were sent (the request is hashed into `step/start.data.request_hash`).
- I3: every `tool/call` has exactly one `tool/result` before `step/end`.
- Orphan lock detection: `compaction/start` without `compaction/end` is reported on open.

### 4.3 Hook bus

```python
class Bus:
    def waterfall(self, name: str, fn: Callable[[T, Next[T]], Awaitable[T]], *, priority: int = 0) -> Disposer: ...
    def serial(self, name: str, fn: Callable[[P], Awaitable[None]]) -> Disposer: ...
    def notify(self, name: str, fn: Callable[[P], None]) -> Disposer: ...
    async def run_waterfall(self, name: str, value: T) -> T: ...
```

- **waterfall**: listeners form a chain; each calls `next(value)` or short-circuits. Used where a listener may transform or veto.
- **serial**: awaited in order, no `next`. Used for `turn_stopping`.
- **notify**: fire-and-forget, errors logged, never affects the loop.

Every registration returns a `Disposer`. A `PluginScope` collects disposers, so unloading a plugin (or ending a subagent) unwinds all of its hooks, services and tools.

Hook points:

| Name | Kind | Payload → result |
|---|---|---|
| `agent.pre_step` | waterfall | claimed inputs → `Enter(messages)` or `Reject(reason)` |
| `agent.request` | waterfall | `Request` → `Request` (tweak sampling, add stop) |
| `llm.stream` | waterfall | wraps provider stream (retry, logging, repair) |
| `tools.pre_execute` | waterfall | `ToolCall` → `Allow \| Deny \| Ask \| Rewrite` |
| `tools.execute` | waterfall (around) | dispatch wrapper (timeout, retry, metrics) |
| `tools.post_execute` | waterfall | `ToolResult` → accept / replace / add context |
| `agent.turn_stopping` | serial | may enqueue follow-up input (goals) |
| `session.event` | notify | every appended event (UI, telemetry) |

### 4.4 Service registry

```python
class Registry:
    def provide(self, key: type[T], impl: T, *, scope: PluginScope) -> Disposer: ...
    def require(self, key: type[T]) -> T: ...      # raises MissingService
    def optional(self, key: type[T]) -> T | None: ...
```

Keys are the Definition interfaces (`LLM`, `FileSystem`, `Shell`, `Sandbox`, `Approval`, `Compaction`, ...). One provider per key per session; a second `provide` raises unless the first is disposed. This is the seam mechanism: swapping a provider is a config change.

### 4.5 Agent loop

```mermaid
sequenceDiagram
  participant FE as Front end
  participant R as Runner
  participant L as Loop
  participant B as Bus
  participant P as LLM provider
  participant T as Tool pipeline
  FE->>R: send(text)
  R->>L: enqueue input
  L->>L: append turn/start
  loop until nothing owed
    L->>B: agent.pre_step (inputs)
    B-->>L: Enter(messages) / Reject
    L->>L: append step/start (request_hash)
    L->>B: agent.request
    L->>P: stream(request, cancel_token)
    P-->>L: deltas, tool_calls, usage
    L->>L: append assistant/message (or assistant/attempt on failure)
    alt tool calls present
      L->>T: execute(batch)
      T-->>L: results (always one per call)
      L->>L: append tool/call, tool/result
    end
    L->>L: append step/end
  end
  L->>B: agent.turn_stopping
  L->>L: append turn/end
  R-->>FE: events (stream)
```

Key behaviours:

- **Step** = one model request + the tool calls it makes. **Turn** = zero or more steps, closing when nothing is owed.
- **Retries** (transient provider errors, overflow) reuse the same assembled request; each failed try is an `assistant/attempt`. Context-overflow triggers compaction, then one retry.
- **Cancellation.** `CancelToken` is checked by the stream, every tool, and the pipeline. On cancel the loop emits `error/cancelled`, synthesises `tool/result` (isError) for any call without one (I3), closes the step and turn. It never leaves a dangling call.
- **Concurrency.** One loop per session; inputs arriving mid-turn are queued and coalesced into the next step. Tool calls in one batch run concurrently only if all tools declare `parallel_safe`; otherwise sequentially.
- **Crash recovery.** On open, an unsealed tail (`turn/start` without `turn/end`) is repaired by appending synthetic results and `turn/end(reason="interrupted")`.

### 4.6 Runner (the front-end contract)

```python
class Runner:
    @classmethod
    def open(cls, *, bundle: Bundle, providers: ProvidersConfig,
             session: SessionRef | None, policy: ApprovalPolicy) -> "Runner": ...
    async def send(self, text: str, *, attachments=()) -> None
    async def cancel(self) -> None
    async def answer(self, request_id: ApprovalId, outcome: ApprovalOutcome) -> None
    async def set_model(self, provider: str, model: str, effort: str | None = None) -> None
    async def compact(self) -> None
    def events(self, *, from_seq: int = 0) -> AsyncIterator[Event | StreamFrame]
    async def close(self) -> None
```

`StreamFrame` carries transient, non-durable deltas (`text_delta`, `reasoning_delta`, `tool_progress`) for live UIs. Only the settled `assistant/message` is durable. `events(from_seq=n)` lets a reconnecting client catch up from the log, then continue live.

## 5. Seams

Each seam is `definition.py` (a `Protocol` + vocabulary types) and `providers/`.

### 5.1 LLM seam

```python
@dataclass(frozen=True)
class Capabilities:
    context_window: int
    max_output: int | None
    tools: bool
    parallel_tools: bool
    reasoning_effort: tuple[str, ...]     # () if unsupported
    vision: bool
    reports_cache: bool

class LLM(Protocol):
    def capabilities(self, model: str) -> Capabilities: ...
    def stream(self, req: Request, cancel: CancelToken) -> AsyncIterator[StreamEvent]: ...
    async def list_models(self) -> list[str]: ...

StreamEvent = TextDelta | ReasoningDelta | ToolCallDelta | Usage | End
```

Providers: `openai_compat` (hosted, DeepSeek, OpenRouter, vLLM, LM Studio, Ollama `/v1`), later `ollama` native and `anthropic`. A `ProviderRouter` implements `LLM` over several configured providers; a model id is `provider/model`.

`providers.yaml`:

```yaml
providers:
  deepseek: {kind: openai_compat, base_url: https://api.deepseek.com/v1, key_env: DEEPSEEK_API_KEY}
  ollama:   {kind: openai_compat, base_url: http://localhost:11434/v1, key_env: null}
default: deepseek/deepseek-chat
overrides:                       # for models that do not self-report
  ollama/qwen3-coder: {context_window: 32768, tools: true}
```

Capabilities come from provider metadata when available, else from `overrides`, else a conservative default. Missing facts never silently enable features.

### 5.2 Workspace: filesystem, shell, sandbox (local, container, remote)

fs, shell and sandbox are three views of one **execution world**. To make local, containerised and remote workspaces interchangeable, they are provided together by a single `Workspace` provider rather than wired independently.

```python
class FileSystem(Protocol):
    async def read(self, path: str, *, offset=0, limit=None) -> FileContent
    async def write(self, path: str, data: str | bytes) -> None
    async def edit(self, path: str, old: str, new: str, *, replace_all=False) -> EditResult
    async def list(self, path: str) -> list[DirEntry]
    async def stat(self, path: str) -> StatResult | None       # mtime, size, hash on demand
    async def glob(self, pattern: str) -> list[str]

class Shell(Protocol):
    def run(self, command: str, *, cwd, env, timeout, cancel) -> AsyncIterator[ShellEvent]  # stdout/stderr chunks, then Exit

class Workspace(Protocol):
    descriptor: WorkspaceDescriptor           # serialisable; stored in the log
    fs: FileSystem
    shell: Shell
    os: Literal["posix", "windows"]           # drives path + shell dialect
    root: str                                 # workspace root, in the workspace's own path syntax
    capabilities: WorkspaceCaps               # network_control, pty, snapshots, persistent_fs
    async def open(self) -> None              # idempotent; create/start/connect
    async def close(self, *, keep: bool) -> None
    async def health(self) -> Health
```

`Sandbox.wrap(argv, write_roots, network)` remains the confinement primitive for the **local** provider only; container and remote providers get isolation from their boundary and do not stack a second sandbox unless configured.

#### Providers

| Provider | World | Mechanism | Isolation | Notes |
|---|---|---|---|---|
| `workspace.local` | host | subprocess through `Sandbox.wrap` (`none`, `win_acl` = existing `win_sandbox.py`, `posix` bubblewrap/landlock) | policy + OS sandbox | default for CLI |
| `workspace.container` | OCI container | Docker or Podman CLI/API: `create`, `exec`, `cp`/bind mount, `rm` | container boundary; no-new-privileges, dropped caps, resource limits, optional `--network none` | default for server and unattended runs |
| `workspace.ssh` | remote host | SSH exec + SFTP (asyncssh); optional remote tmux for long jobs | remote account permissions | for dev boxes, CI runners, cloud VMs |
| `workspace.remote_agent` (later) | anywhere | small `workspace-agent` binary over mTLS WebSocket | agent-enforced | for environments without SSH, or with brokered access |

#### Container provider design

- **Image:** configured per bundle (`coding` ships a Dockerfile with git, ripgrep, python, node, build tools). Pinned by digest in the harness manifest so runs are reproducible.
- **Source of files:** `mode: bind` (host dir mounted; edits visible on host, risk limited to the mounted path, read-only mounts supported for extra paths) or `mode: copy` (copy-in at start, `export` diff/patch out; host untouched until the user applies it).
- **Lifecycle:** one container per session by default; `open()` creates or reattaches by label `thaniverse.session=<id>`; `close(keep=True)` stops but keeps it for resume; orphan containers are reaped at startup by label and age.
- **Exec:** `docker exec` with `cwd`, env allowlist, timeout and cancel (kill the exec's process group, not just the client). Output streamed in chunks with the same cap/spill rules.
- **Limits and egress:** CPU, memory, pids, disk quota where supported; network `none | allowlist-proxy | open`, recorded in the descriptor and in the runtime-context snapshot so the model knows what it can reach.
- **Secrets:** never baked into the image or env by default; injected per command from an allowlist, and never logged.

#### SSH / remote provider design

- **Connection:** host key pinned in config (`known_hosts` strict); key or agent auth; no password auth by default. Connection is multiplexed; reconnect with backoff; commands in flight at disconnect become `isError` results (I3), not hangs.
- **Files:** SFTP for read/write/stat; `edit` is read-modify-write with an `if-unmodified-since` (mtime+size) check to prevent lost updates; large reads are ranged.
- **Shell:** `exec` per command (no persistent interactive shell, avoiding prompt/state parsing). Env and cwd passed explicitly. Long-running jobs use `jobs` (remote `nohup` + log file, polled), not an open channel.
- **Latency awareness:** `capabilities` flags the world as high-latency; the loop and tool descriptions favour batched operations (`glob`/`grep` run remotely, not by listing and reading over SFTP).
- **Trust:** the remote account is the security boundary. The bash policy and approval still apply; the descriptor marks the workspace `trust: remote`, which defaults approval policy to `ask` for writes.

#### Cross-provider rules

- **Paths** are workspace-relative or absolute *in the workspace's syntax*. The kernel never joins host `Path` objects with workspace paths; a `WorkspacePath` helper (`posix` / `windows` flavour) is the only way to build them. Windows host + Linux container is the normal case and must work.
- **Descriptor in the log.** `workspace/attached {kind, image_digest|host, root, os, mode, network, mounts}` is appended at session start and on re-attach, so resume reconnects to the same world, and a changed world is visible in the log and the runtime-context snapshot.
- **Hooks live above providers.** `fs/intent` (waterfall before write/edit) and `fs/observed` events are emitted by a thin `FileSystem` wrapper around any provider, so read-before-edit and audit work identically everywhere. `SEEN` mtimes become per-session state recorded as `fs/observed`.
- **Git and project context** (branch, changed files) run *through the workspace shell*, not on the host, so they describe the world the agent actually edits.
- **Conformance suite.** One parametrised test suite (read/write/edit conflicts, unicode and CRLF, large files, symlinks, timeouts, cancel kills the process tree, concurrent exec, path escape rejection) runs against every provider. CI runs `local` always, `container` where Docker is available, and `ssh` against a throwaway container running sshd.

Capability differences are handled by tools declaring what they need (`requires: {"pty"}`); the pipeline hides tools a workspace cannot support instead of failing at call time.

### 5.3 Approval

```python
Outcome = Literal["allowed_once", "rejected", "cancelled", "unavailable"]
Policy  = Literal["ask", "never"]

class Approval(Protocol):
    async def request(self, req: ApprovalRequest) -> Outcome
    def effective_policy(self) -> Policy
```

Chain: `policy == never → rejected` (no prompt). Otherwise answerers run in order (CLI prompt, remote client). No answerer, answerer throws, or non-conforming value → `unavailable`. **Callers proceed only on `allowed_once`.** Every request logs `approval/asked` and `approval/decided`. Policy changes are `session/policy` events, so replay reconstructs them.

## 6. Tool pipeline

```mermaid
flowchart TD
  call[tool_call from assistant] --> log1[append tool/call]
  log1 --> validate[validate args against schema]
  validate -->|invalid| repair[one corrective retry, logged] --> validate
  validate -->|ok| pre[tools.pre_execute waterfall<br/>bash policy, sandbox choice]
  pre -->|deny| denied
  pre -->|ask| appr[Approval.request]
  appr -->|not allowed_once| denied
  appr -->|allowed_once| guards
  pre -->|allow| guards[monotonic guards<br/>deny or abstain only]
  guards -->|deny| denied
  guards --> around[tools.execute around<br/>timeout, metrics]
  around --> body[tool body]
  body --> proj[projectContent + spill cap]
  denied --> proj
  proj --> post[tools.post_execute waterfall]
  post --> fin[finalize: errors become isError results]
  fin --> log2[append tool/result]
```

Rules:
- A tool is `ToolDef(name, schema, execute, parallel_safe, mutates, describe(args))`. Schemas are JSON Schema; args are validated before anything else runs (this also covers weak local models).
- **Guards are monotonic**: they can only deny or abstain, never allow, and registration identity is protected so a plugin cannot reorder or replace another's guard.
- Any exception anywhere in the pipeline becomes an `isError` `tool/result`; the loop never sees an exception from a tool.
- Output over the cap (default 10k chars, existing `CAP`) is written to a spill file and the model receives head + path + size. Spill files belong to the session directory, with a startup cleanup of orphans (replaces the current turn-scoped temp files).

## 7. Context management (plugins)

| Plugin | Mechanism | Log events |
|---|---|---|
| `history` | cap on creation; strip stale tool results to stubs at turn end (tail only); drop oldest as last resort | `history/trim {seq, kind, bytes_saved}` + projection rewrites content |
| `compaction` | at `used > context_window × 0.85` (from capabilities) summarise to ~0.35; handoff note via the existing summary prompt; lock events bracket the operation | `compaction/start`, `/summary`, `/end` |
| `runtime_context` | produces env snapshot (time, branch, cwd, approval policy, model, todos, changed files); appends only if changed | `context/snapshot` (model-visible) |
| `todo` | `write_todos` tool; state derived from `todo/write` events | `todo/write` |
| `skills` | scan `harness/skills` + user dir; index in system prompt; `read_skill` tool | none (index is in the system message) |
| `guards.repeat_tool` | detect same call repeated N times, add reminder | `context/snapshot` |
| `guards.timeout` | default per-tool timeout via `tools.execute` | `error/tool` |

**Cache-prefix rule (I5).** The system message and the locked summary are never rewritten between compactions. The prefix hash is stored on each `step/start`; a test asserts the hash is unchanged across steps that did not follow a compaction. `strip`/`drop` only touch messages after the locked prefix.

Compaction in detail:
1. Acquire lock (`compaction/start`). A live unmatched start blocks every entry point.
2. Choose cut with `safe_boundary` (never orphans a tool call), tail budget from capabilities.
3. Summarise via the `LLM` seam using a configured summariser model (may be cheaper/local).
4. Append `compaction/summary` (range, shadowed seqs, usage) and a `user/message` with `surfaceOp: replace(range)`; projection hides the shadowed range.
5. Release lock (`compaction/end`, with `error` if failed). Failure leaves history intact.

## 8. Harness spec and bundles

### 8.1 Harness directory (L0)

```
harness/
  harness.yaml            manifest: components, editable surface, size caps
  system_prompt.md
  guardrails.md
  memory.md
  tool_guidance.md
  subagents/<name>.md
  skills/<name>/SKILL.md
  scripts/<name>.py
  plugins/<name>.py       register hooks via the public plugin API only
```

`harness_spec` provides: `load(dir) -> Harness`, `validate`, `is_allowed(rel_path)` (pure predicate, rejects absolute and `..` paths), `diff(a, b)`, `hash(h)` (sha256 over sorted `(path, bytes)`), and `apply_edits(base, edits)` with **omitted-is-inherited** semantics. The session header stores the harness hash plus a content-addressed copy under `harnesses/<hash>/`, so any run can be re-created.

Prompt assembly order is fixed: `system_prompt` → `guardrails` → `memory` → `tool_guidance` → skill index → runtime context (as messages, not system text).

Harness `plugins/*.py` are **trusted code** for the owner of the harness. In phase 6, improver-proposed plugin edits are off the editable surface by default (prompt-level components only) until a sandboxed probe path exists.

### 8.2 Bundle

```python
@dataclass(frozen=True)
class Bundle:
    name: str
    harness_dir: Path
    plugins: Sequence[PluginFactory]        # ordered
    seams: Mapping[type, ProviderFactory]   # default providers
    config_defaults: Mapping[str, Any]
```

Composition (`Runner.open`): load providers config → build registry → mount seam providers → mount plugins in bundle order → apply user patch file (YAML override of plugin config rows) → load harness → start session. `dsh --dump-config` is the inspiration for `factory --dump-config`, which prints the resolved plugin list and config.

`bundles/coding` supplies: tools `bash read_file write_file str_replace glob grep`, bash policy (the existing allow/ask/deny rules, with command-separator parsing), git-aware runtime context (branch, changed files), the coding harness directory, and default seam providers (local fs/shell, platform sandbox).

## 9. Front ends

### 9.1 CLI (`apps/factory`)
In-process Runner. Renders `session/event` and `StreamFrame`s; registers a terminal approval answerer; `Ctrl+C` → `runner.cancel()`; slash commands (`/compact`, `/model`, `/policy`, `/resume`, `/dump-config`) are commands handled without a model turn.

### 9.2 Server (`apps/server`)

```
POST /sessions                    create/open (bundle, model, policy)
GET  /sessions/{id}/events?from=  SSE stream (durable events + frames)
POST /sessions/{id}/commands      {type: send|cancel|answer|set_model|compact, ...}
GET  /sessions                    list (header-only scan)
GET  /providers                   configured providers + models + capabilities
```

- Binds `127.0.0.1` by default; bearer token generated per launch and required on every call; CORS locked to the web client origin.
- One Runner per active session; idle sessions are closed and reopened from the log.
- Disconnect of the only approval answerer → pending asks resolve `unavailable` (deny).
- The API is a thin projection of Runner methods; no logic lives in the server.

### 9.3 Web / desktop
Web client consumes the server API and renders events by type through a registry of node renderers (extension point for new bundles). Desktop is a shell that starts the server on an OS-assigned port and loads the web client; it adds no runtime logic.

## 10. Subagents and goals (phase 5)

- **Subagent** = child session with its own log (`parent` in header, `subagent/spawn` and `subagent/result` events in the parent). Spawned with a harness preset (a subagent `.md`), a tool subset, a depth limit (default 2) and a concurrency cap (default 4). Child hooks are registered in a child `PluginScope` and unwound on completion. Results return to the parent as the tool result of `spawn_agent`.
- **Goal** = a durable objective with compare-and-set `revision`. `agent.turn_stopping` consults the goal plugin, which may enqueue a continuation while the goal is `active`; phases `active | paused | blocked | complete`. Prevents runaway loops via a round limit and the repeat-tool guard.

## 11. Improver (phase 6)

Runs on top of existing artefacts; adds no kernel changes.

```mermaid
flowchart LR
  task[Task] --> base[Run base harness] --> log1[(Log = rollout)]
  log1 --> ev[Build evidence dir:<br/>task.md, rollouts/, harness/, library/, MISSION.md]
  ev --> prop[Proposer LLM:<br/>edits, omitted-is-inherited]
  prop --> val{harness_spec.validate<br/>+ is_allowed}
  val -->|invalid, 1 retry| prop
  val -->|invalid again| keep[inherit base]
  val -->|ok| probe[Run candidate] --> log2[(Log)]
  log1 --> sel[Select or compose,<br/>anonymised seeded ids]
  log2 --> sel
  sel --> adopt[Adopted harness]
  adopt --> refl[Reflect: cue / lesson / evidence] --> lib[(Per-domain library)]
```

Start: `k=1`, sequential, prompt-level components only, with a cost ledger and resume keyed on saved config. Proposer and selector prompts describe the *work*, not the measurement (leak guard lifted from harness2). Adoption is a no-op unless the probe beats base on the task's own pass criteria (tests, lint, a checker) since there is no ground truth in general.

## 12. Mapping from current code

| Current | Becomes | Change |
|---|---|---|
| `packages/py_core/llm.py` | `seams/llm/providers/openai_compat.py` | Class with config in, streaming out, capabilities; no import-time client |
| `config.py` | `kernel` settings + `providers.yaml` loader | No `os.environ[...]` at import |
| `tools.py` | `bundles/coding/tools/*` + `kernel` ToolDef | Schemas generated from type hints/pydantic; stateless |
| `permissions.py` | `bundles/coding/policy/bash.py` + `seams/approval` | Same rules; result is `Allow/Ask/Deny`; separators parsed |
| `sandbox.py`, `win_sandbox.py` | `seams/workspace/providers/local` (uses `Sandbox.wrap`) | Part of the `Workspace` provider; shared conformance tests; container and ssh providers added beside it |
| `history.py` | `plugins/history` | Same cap/strip/fit; emits `history/trim`; no module `SPILLS` |
| `factory/cli/compact_agent.py` | `plugins/compaction` | Same prompt; lock events; threshold from capabilities |
| `context.py` | `plugins/runtime_context` (+ coding git provider) | `SEEN`, `LAST_STATE` per session; snapshot event |
| `todo.py` | `plugins/todo` | State derived from `todo/write` events |
| `factory/cli/skills.py` | `plugins/skills` | Search harness `skills/` first, then user dir |
| `factory/cli/agent.py` | `apps/factory` over Runner | Loop moves to kernel |

## 13. Cross-cutting concerns

**Security.** Layers, none sufficient alone: (1) bash policy/globs, (2) approval, (3) sandbox write roots + network flag, (4) fs path checks against workspace root, (5) default `never` for unattended/server-without-UI. Secrets: only referenced by env var name in config; redacted from logs by key-pattern filter; `.env` never read by plugins. Server: loopback + token. A `SAFETY.md` states that none of this is a guarantee (modelled on dsh).

**Observability.** The log is the trace. A `telemetry` notify-plugin derives per-step latency, tokens, cached tokens, cost (from a model price table in providers config), and tool timings; a `thaniverse stats <session>` command prints them.

**Errors.** Provider errors classified: `retryable` (429/5xx/timeouts, backoff with jitter, max 3), `overflow` (compact once, retry), `fatal` (surface to user, close step). Tool errors never propagate as exceptions. Plugin exceptions in `notify` are logged and isolated; in waterfalls they fail the single operation, not the session.

**Concurrency.** `asyncio` throughout the kernel; blocking work (subprocess, file I/O) in threads/executors behind the seam. One writer per log; a lockfile prevents two Runners opening one session for writing.

**Testing.**
| Level | Content |
|---|---|
| Unit | projection purity, bus semantics, harness_spec predicates (escape cases), bash policy table |
| Kernel invariants | I2 replay equality, I3 result-per-call (incl. cancel mid-tool), orphan lock detection, I5 prefix hash |
| Seam conformance | one suite run against every provider of fs, shell, sandbox, llm (record/replay cassettes for llm) |
| Scripted-model e2e | fake `LLM` provider driving full coding tasks deterministically in a temp repo |
| Smoke eval | the Phase 0 10-task set, run against a hosted and an Ollama model; tracks score, steps, tokens, cost |
| Architecture | import-linter contracts from section 3 |

**Documentation.** `AGENTS.md` (invariants I1–I6, layering rules, how to add a tool/provider/plugin), `SAFETY.md`, and a `postmortems/` folder started on the first incident.

## 14. Technology decisions

**Python: latest stable only.** Pin `requires-python` to the newest stable minor (currently `>=3.15`) and run CI on that version alone; no `from __future__` or compatibility shims. Upgrading is a routine bump when the next minor is stable and dependencies support it. Consequence: container images and remote workspaces that run *tools* may have older Pythons, which is fine because only the host runtime is Python-latest; the optional `workspace-agent` must be a self-contained binary or zipapp.

**Pydantic v2 at every boundary.**
- Events: one `BaseModel` per event type, discriminated union on `type`, `model_config = ConfigDict(frozen=True, extra="forbid")`. Validated on append and on read; unknown types from a *newer* format version are rejected, unknown fields inside a known version are errors.
- Tool arguments: schemas generated from `BaseModel` (`model_json_schema()`) so the schema sent to the model and the validator are the same object; validation errors feed the corrective-retry step in the tool pipeline.
- Config: `providers.yaml`, bundle config, `harness.yaml`, `WorkspaceDescriptor` as models, loaded with `pydantic-settings` only for environment overlay; secrets as `SecretStr`.
- Server API: request/response models reused from the same definitions; OpenAPI is generated, not hand-written.
- Internals stay plain dataclasses/protocols on hot paths (stream deltas, bus payloads) to avoid validation cost per token.
- JSONL encoding via `model_dump_json`; `harness_hash` and `request_hash` computed over canonical JSON (sorted keys) so hashes are stable.

**Other assumptions**
- Token counting for non-reporting providers: start with the existing `len/4` estimate; add per-provider tokenizers only if compaction timing proves wrong.
- Ollama tool-calling reliability varies by model; Phase 2b measures it before committing to the compat-only path.
- Container runtime: Docker first (Podman via the same CLI surface); no Kubernetes provider scheduled.
- SSH library: asyncssh. The `remote_agent` provider is deferred until SSH proves insufficient.

## 15. Open risks specific to remote and container workspaces

- **Windows host + Linux workspace** path and line-ending handling is the likeliest source of bugs; covered by the conformance suite and a `WorkspacePath` type from day one.
- **Cancel semantics across a network or container boundary** (killing the whole process tree, not the client) must be proven by test before the server ships.
- **State drift on reattach** (container stopped, files changed externally): reattach re-validates the descriptor and emits a `context/snapshot` noting changes; edits are guarded by mtime+size checks.
- **Credential exposure** in remote and container exec environments: env allowlist plus log redaction; reviewed in the security pass of Phase 5c.
