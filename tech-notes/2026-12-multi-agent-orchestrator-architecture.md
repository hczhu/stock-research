tags:: [[agents]], [[multi-agent]], [[agent-orchestration]], [[agent-harness]], [[Claude-Code]], [[Codex]], [[T3-Code]], [[Orca]], [[MCP]], [[skills]], [[actor-model]], [[transactional-outbox]], [[fencing-tokens]], [[prompt-caching]], [[distributed-systems]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-01
file-updated-at:: 2026-12-01

- # How to Build a Multi-Agent Orchestrator from Scratch
- **Source**: "How to Build a Multi-Agent Orchestrator from Scratch," an article whose author, venue and date weren't given. The user supplied the text on Dec 1, 2026. The author built it by taking apart the architectures of T3 Code and Orca. It is the first part of a series.
- **One-liner**: once harnesses from different providers (Claude Code, Codex) work together, the hard problems stop being about prompts and become systems engineering. They fall into four layers: capability injection, inter-agent communication, state and fault tolerance, and context handoff. Each layer has a clear trade-off.

- ## Harness vs. orchestrator
	- **Agent harness** (Claude Code, Codex): the environment a model runs in, meaning its tools, prompt format and agent loop. A model usually works best in its own harness, because it was post-trained against that exact loop and tool format.
	- **Multi-model harness** (OpenCode, DeepSeek Harness): several providers' models in one harness, all sharing one set of tools. This is comparatively easy.
	- **Orchestration tool** (T3 Code, Orca): sits one layer up. It doesn't replace the native harnesses. It wraps several of them, which otherwise don't know about each other, and makes them work as a team. Its reason to exist is collaboration across harnesses.

- ## Layer 1: capability injection (telling the model it can summon other agents)
	- **MCP (T3 Code)**: the orchestrator runs an MCP server and registers actions such as `delegate_task` as tools. Their JSON schemas go into the model API's native `tools` parameter.
	- **CLI + Skill (Orca)**: the system prompt points the model to a Skill manual. When the model needs another agent, it reads the manual and runs the orchestrator's CLI in the terminal.
	- | Dimension | MCP (T3 Code) | CLI + Skill (Orca) | Why |
	  | --- | --- | --- | --- |
	  | Call reliability | High | Medium | MCP arguments use native tool calling with constrained decoding. With the CLI, the model writes shell strings by hand, so it can get flags or quoting wrong, or skip the manual and guess. |
	  | Workflow composition | Weak | Strong | The CLI composes in one Bash call: for example `git diff` piped to `jq`, then a `for` loop that fans out three subtasks. Each MCP call is a separate round trip. |
	  | Integration cost | Medium | Very low | Any agent with a terminal can use the CLI. Some agents need plugins or manual wiring for MCP. |
	  | Context overhead | Higher | Low | MCP loads every tool's schema up front, even on turns with no orchestration. A Skill loads only when needed. |

- ## Layer 2: inter-agent communication
	- Agents never talk to each other directly. The orchestrator is always in the middle. There are two designs.
	- **RPC execution tree (T3 Code)**: like an async function call. A coordinator delegates, spawns a worker, gets a thread handle and keeps working until the worker returns.
		- **Upside**: simple. The orchestrator holds little intermediate state.
		- **Breaks on real collaboration**: a worker that gets stuck mid-task (say, on an unknown API field) has to stop and return the question as a partial result. Even if the orchestrator can resume the same thread, every exchange is a new round trip through the coordinator.
		- **Bottleneck 1**: the coordinator becomes a message relay. Fragmented resume cycles bloat its context.
		- **Bottleneck 2**: workers can't talk to each other. Even a single field name from Worker B has to go through the coordinator, so the coordinator caps the whole team.
	- **Persistent mailbox queue (Orca)**: the Actor model. Each active agent is a long-lived entity with its own inbox address.
		- A blocked worker sends a message to the right teammate and suspends in place. The orchestrator checks the recipient. If the recipient is busy running tools, the message waits in the queue until that turn ends. When the reply arrives, the worker wakes up where it left off.
		- **Upside**: true two-way async messaging and direct worker-to-worker communication, without involving the coordinator.
		- **Cost**: the orchestrator now owns routing, queuing, suspension and wake-up.
	- **Native harnesses are moving to mailboxes too.** They differ in where the mailbox lives:
		- | Implementation | Mailbox storage |
		  | --- | --- |
		  | Claude Code Agent Teams | A local JSON inbox file per teammate |
		  | Codex Multi-Agent V2 | In-memory queues in the process |
		  | Orca | SQLite, for durability and dependency triggers |

- ## Layer 3: state persistence and fault tolerance
	- **Baseline**: every tool keeps runtime state in an external database, or in JSON files with locks. The difference is which point in the failure lifecycle each one protects.
	- | Pattern | Tool | Failure it prevents | Mechanism |
	  | --- | --- | --- | --- |
	  | **Transactional outbox** (before dispatch) | T3 Code | A **zombie task**: the app crashes after marking a task "running" in the database but before the agent process starts. | The state update and the pending dispatch command commit in one transaction. A background loop scans the outbox and runs pending commands. All connected clients stay in sync through disconnects and crashes. T3 Code is a control plane synced across multiple clients, so consistency comes first. |
	  | **Task / Dispatch split** (after dispatch) | Orca | A **stale write**: Worker A hangs, the task is reassigned to Worker B, then A wakes up and overwrites B's output. | A logical Task is kept separate from each concrete Dispatch attempt. Every reassignment gets a new Dispatch ID, and the orchestrator discards results that carry an expired ID. In distributed-systems terms, this is a fencing token. |
	- **The two patterns complement each other.** Outbox retries can themselves create duplicate dispatches, so Dispatch-ID fencing is the second line of defense. A production orchestrator usually needs both.

- ## Layer 4: context handoff when switching models (T3 Code)
	- **Workflow**: Codex builds the implementation on turns 1–3, Claude Code designs a refactor on turns 4–5, and Codex applies it on turn 6.
	- **The naive approach**: open a new Codex session and replay turns 1–5. This throws away Codex's prompt cache from turns 1–3, so you pay full token cost again. It also loses every file Codex read through tool calls, so Codex has to re-read the codebase.
	- **Two-layer threads**:
		- **AppThread**: the ledger the user sees, with the full conversation from turn 1 to turn 6.
		- **ProviderThread**: a table mapping each harness's native session ID to a cursor marking the last turn synced into that session.
	- **Delta sync**: on turn 6, the table shows Codex's session is synced through turn 3. The orchestrator reuses that session and appends only turns 4–5. The same happens for Claude Code on turn 7.
	- **Caveat**: the author notes that prompt caches expire, typically within a few minutes to an hour depending on the provider.

- ## Summary: the four-layer skeleton
	- | Layer | Option A | Option B |
	  | --- | --- | --- |
	  | Capability injection | MCP: strict tool compliance | CLI + Skill: composable pipelines, small context footprint |
	  | Communication | RPC execution tree: simple | Persistent mailbox: async, peer to peer |
	  | State and fault tolerance | Transactional outbox: survives crashes | Task/Dispatch split: fences off stale workers (production uses both) |
	  | Context handoff | Replay into a fresh session: simple, loses cache and tool memory | AppThread + ProviderThread with delta sync: keeps each harness's cache and tool memory |
	- **Next in the series** (per the author): how to drive a harness at the lowest level, how to avoid conflicts between agents working in parallel, and how to manage each agent's permissions.
