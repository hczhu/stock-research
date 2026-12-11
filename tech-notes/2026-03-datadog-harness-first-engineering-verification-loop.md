tags:: [[$DDOG]], [[Datadog]], [[coding-agents]], [[harness-engineering]], [[verification]], [[formal-methods]], [[deterministic-simulation-testing]], [[TLA-plus]], [[Kani]], [[property-based-testing]], [[observability]], [[Claude-Code]], [[Codex]], [[Redis]], [[Kafka]], [[Antithesis]], [[Verus]], [[WebAssembly]], [[BitsEvolve]], [[Unicron]], [[self-optimizing-code]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- # Datadog's Harness-First Engineering: Verifying Agent-Built Distributed Systems Without Line-by-Line Review
- **Sources**:
	- **Part 1**: Alp Keles (research scientist), Jai Menon (staff research engineer), Sesh Nalla and Vyom Shah, "Closing the verification loop: Observability-driven harnesses for building with agents," Datadog blog (AI Harness Engineering), March 9, 2026. The user supplied a 10-page PDF.
	- **Part 2**: Ming Chen and Sesh Nalla, "Closing the verification loop, Part 2: Fully autonomous optimization," Datadog blog (AI Harness Engineering), March 9, 2026. The user supplied a 7-page PDF.
- **One-liner**: agents now write code faster than any team can review it, so "the bottleneck has moved from writing code to trusting what was written." Datadog's answer is **harness-first engineering**: invest in automated checks (simulation, specs, proofs, telemetry) that decide correctness in seconds. With a strong enough harness, Datadog had coding agents build a Redis clone and a Kafka-compatible streaming engine that reached staging, with the harness rather than code review as "the primary source of correctness." In Part 2, for a narrow aggregation function, Datadog removed the human entirely: an LLM evolves the code, and formal proofs, shadow evaluation on production traffic and a WASM sandbox gate a live hot-swap, for a **270–541%** throughput gain.
- **The loop**: the agent generates code → the harness verifies it → production telemetry validates it → if something is wrong, the feedback updates the harness → the agent tries again.

- ## What humans do in this paradigm
	- **The human role is "narrow but consequential"**. In both projects the humans did four things:
		- | Human does | Agent does |
		  | --- | --- |
		  | **Define the system idea and invariants**, up front, as contracts | Draft designs for each subsystem against those contracts |
		  | **Review and strengthen the harness** (especially deterministic simulation) | Implement components, and write TLA+ specs, simulation harnesses and Kani proofs |
		  | **Set measurable targets** (latency, memory, throughput) | Fix simulation failures and hill-climb on performance |
		  | **Approve architectural changes** | Propose optimizations and architectures |
	- **Contracts before code**: humans state the semantics the agent "is not allowed to invent." Examples: what is durable vs. acknowledged, what is committed vs. visible, and what happens on a crash at each boundary. For Helix, the core invariants were the replicated log on object storage, the partition model, failure boundaries and Kafka compatibility. They drew on Datadog's decade of running Kafka.
	- **The cost**: writing explicit specs and invariants takes roughly **2–3× the effort of writing the code itself**. The authors say it "pays back immediately," because every agent iteration becomes an objective pass/fail instead of a judgment call.
	- **Architecture is still a human call**: in Helix, the agent proposed Raft pipelining, a buffered WAL and eventually an actor-based design. **The move to actors was a human decision.** In redis-rust, humans spent a few hours going back and forth with the agent on architecture (actor-per-shard, CRDTs) and later simplified the agent's over-engineered abstractions.
	- **Review changes form**: code review becomes a **bloom filter**, a fast gate rather than the source of correctness. The reviewer reads the **harness output, not the diff**: which invariants passed, which seeds were tested, and what telemetry confirmed. "Less like reading code, more like reading EXPLAIN ANALYZE."
	- **Where the time goes**: time that would have gone into reviewing agent diffs was "better spent strengthening the harness": tightening invariants, expanding simulation coverage and connecting telemetry feedback loops.
	- **Expertise moves from checking output to designing checks**. The analogy: bridge builders stopped inspecting every rivet once they had load testing, and metallurgists stopped eyeballing batches once they had spectrometers.
	- **The verification frontier**: wherever a property can be verified automatically (tests, proofs, simulations, measurements), responsibility can move to the agent. Wherever it can't, the human stays in the loop. Even the largest experiments, some reaching **300,000 lines of code**, kept a human in the loop. Part 2 (Unicron × BitsEvolve) shows a case where "the human steps out of the loop entirely" (see below).
	- **How much to invest**: "invest in the harness in proportion to the cost of failure."

- ## Verification methods and technologies
	- | Method | Technology | What it checks | Speed and confidence (per the post; — if not stated) | Used in |
	  | --- | --- | --- | --- | --- |
	  | **Shadow-state oracle** | A simple HashMap running alongside the real executor | Compares responses after every operation; catches basic semantic bugs, but not timing-dependent paths | — | redis-rust (first layer) |
	  | **Deterministic simulation testing (DST)** with fault injection | FoundationDB / TigerBeetle-style simulator; **BUGGIFY** to widen windows for concurrent interference | Real production code under randomized scenarios, with synthetic network, disk and node faults; physical time is abstracted | **~5 s per run**; high. The **primary layer ("the workhorse")** | redis-rust and Helix. Helix: 500 seeds per component, then **10M seeds** across components |
	  | **Formal specification** | **TLA+**, generated from architecture decision records (ADRs) | State variables, actions and invariants of replication, gossip and Raft; catches ambiguities early | ~2 min to read; gives "understanding" (symbolic layer) | redis-rust (replication, gossip); Helix (Raft) |
	  | **Exhaustive model checking** | **Stateright** (Rust) | All reachable states of a model | 30–60 s; proof | Helix |
	  | **Bounded verification** | **Kani** (Rust verifier) | Mathematical guarantees such as CRDT merge properties | ~60 s; bounded proof | redis-rust and Helix |
	  | **Linearizability testing** | **Maelstrom** with the **Knossos** checker, at 1, 3 and 5 nodes | System-level correctness (linearizability) | — | redis-rust |
	  | **Compatibility suite** | Official **Redis Tcl** test suite | Behavior of the implemented Redis commands | — | redis-rust |
	  | **Property-based testing** | Metamorphic properties, round-trip properties (e.g., `decompress(compress(bytes)) == bytes`), differential testing | Classes of inputs instead of examples. These techniques found hundreds of bugs in GCC and were used to verify AWS Cedar | — | Helix |
	  | **System-level semantic invariants** | Kafka semantics checked in DST | Every acknowledged message is consumable, consumer offsets rise monotonically, leadership changes lose no writes | Inside DST runs | Helix |
	  | **Shadow traffic** | A redis-rust shadow cluster beside Redis 8.4 in **Ephemera**, Datadog's internal caching system | The same real workload sent to both | — | redis-rust |
	  | **Telemetry and benchmarks** | Datadog metrics read by the agent through **pup** (a Datadog interface), CPU profiles, **fio** for disk throughput | Latency, memory, network and throughput in staging | Seconds to minutes; **ground truth** (empirical layer) | redis-rust and Helix |
	  | **Production observability feedback** | Metrics, logs, traces and agent trajectories | Mismatches between the modeled behavior and real execution; used to fix the harness itself | Continuous | The direction for future work |
	  | **Formal verification of called libraries** | **Verus** (Rust), with proofs in the same source files as the code | Safety of the codec libraries evolved code calls: no overflow in varint decoding, bounded iteration, valid memory access, correct StreamVByte parsing | Build time; proof. The build fails on a violation | Unicron (Part 2) |
	  | **Shadow evaluation on held-back traffic** | Production messages split into a training set for the evolver and a held-back validation set; output hash compared with the baseline's | Identical results to production code on unseen traffic; also stops the evolver from hard-coding expected outputs | Any mismatch rejects the candidate | Unicron (Part 2) |
	  | **Sandbox and module integrity** | **WebAssembly** (Wasmtime, WIT), **wasmparser** validation, **Ed25519** signatures | Evolved code can't touch host memory or syscalls unless allowed; modules are authentic | — | Unicron (Part 2) |
	  | Unit tests | Standard | Baseline only. The agent's first code "compiled and passed unit tests but lacked rigor" | Insufficient alone | redis-rust and Helix |
	  | Code review | Human | A fast gate ("bloom filter"), not the source of correctness | Doesn't scale with agent output | redis-rust and Helix |
	- **One set of invariants feeds every layer**: ADRs generate TLA+ specs, and the invariants they define are reused in Stateright, DST, Kani and staging telemetry, so the layers stay aligned.
	- **Escalation rule**: "The lightest mechanism that can falsify a hypothesis is used first." Model checking and Kani come in only when stronger guarantees are needed.
	- **The layers were added in response to misses**: in redis-rust, "each layer was motivated by something that slipped through the layer below it": oracle → DST → TLA+ → Kani → Maelstrom/Knossos → Redis suite → shadow traffic.
	- **Antithesis and AWS** call this "semi-formal methods": specs and invariants explicit enough to check and cheap enough to run continuously.

- ## The two systems and their results
	- | | redis-rust | Helix |
	  | --- | --- | --- |
	  | What it is | A Redis-compatible server in Rust | A Kafka-compatible streaming engine on object storage |
	  | Agents | One: **Claude Code with Opus 4.5** | Several, mainly **Claude Code and Codex** |
	  | How it was built | Methodology learned by trial and error | Constraint-first, with a verification pyramid |
	  | Correctness | Checked with Maelstrom/Knossos and the Redis Tcl suite for implemented commands | **Millions of DST runs**, with Kafka semantics intact |
	  | Performance | Latency comparable to Redis 8.4 in staging. Memory was initially **8×** Redis's, partly from pre-allocating 512 × 8 KB buffers (4 MB) tuned to a micro-benchmark. The agent found three fixes **within minutes**, cutting memory **87%** | About **93% of peak disk throughput** (fio), a day after the human-approved actor redesign |
	  | Staging deployment | Shadow cluster on Ephemera | Behind Datadog's streaming control plane, needing only minor config changes. One 3-node Raft cluster served the **APM profiling stream** (~10,000 messages/s) |
	  | Headline | — | p50 produce latency **22.2 ms vs. 116 ms** for the baseline Kafka cluster |
	- **BitsEvolve** (the earlier, function-level work): Datadog's LLM-guided evolutionary optimizer, verified against live traffic. It delivered **10×** speedups on key ingestion functions, **1.53×** on a DeBERTa encoder for sensitive-data scanning and **1.57×** on **Toto**, Datadog's time-series forecasting model.

- ## Other insights
	- **Why automation needs verification**: early programmers distrusted compilers, often rightly. Compilers earned trust because their source languages have precise semantics. Agents are harder to trust: they take unrestricted natural language, sometimes from untrusted sources, and turn it into running code. "Automation has consistently won only when paired with verification."
	- **The harness matters more than the model**: "A weak harness cannot be compensated for by better models or more human review." With a tight harness, "the LLM can explore freely and the results hold."
	- **A capability jump in late 2025**: until then BitsEvolve worked at file and function level. After a sharp jump in model capabilities in late 2025, Datadog pushed the approach to full systems.
	- **The scalability inversion**: before agents, code review was the most scalable verification method and formal verification the least, reserved for safety-critical systems. Agents invert this. The LLM can write TLA+ specs, DST harnesses and Kani proofs inside its own loop, "turning what used to be multi-month investments into automated pipeline stages." Helix "could not have been built with code review as the primary verification method"; the agent produced too many iterations, too fast. Datadog adapted the scalability-vs.-rigor framing from Antithesis.
	- **The harness compounds; review doesn't**: every invariant catches a whole class of bugs in all future iterations, not just the diff at hand.
	- **Performance work becomes hill-climbing with a safety net**: the agent proposes an optimization, the full DST suite runs, and the change is kept if tests pass and throughput improves, otherwise reverted. In redis-rust, a profile-driven CPU optimization broke the single-node linearizability test and was caught.
	- **A bug review would likely miss**: in Helix's WAL, in-memory truncation happened before the on-disk sync. With an injected disk fault the segment was never retried, losing data. The fix was copy-on-write. "Obvious once the simulation points at it. Easy to miss in review." Such bugs appear only under specific fault timing, which unit tests don't reach.
	- **Deterministic seeds make failures replayable**: the agent replays the exact sequence and traces the invariant violation to the line that caused it.
	- **Agent failure modes seen**: error messages that drifted from Redis compatibility in ways "that seemed reasonable but were incorrect," over-engineered abstractions, and memory settings over-fitted to a micro-benchmark.
	- **When the harness itself is wrong**: incomplete invariants can produce "automated confidence in incorrect behavior." The answer is to feed production telemetry back into the verification pipeline. "Without observability, the loop is not closed."
	- **Formal methods as discipline, not tooling**: their value is "expressing constraints that are precise, machine-checkable, and unambiguous." Agent-written property tests, shadow evaluation on deploys and production telemetry are all invariant reasoning at different layers.

- ## Part 2: Fully autonomous optimization (Unicron × BitsEvolve)
	- **Thesis (Part 2)**: "What can be verified marks the boundary of what can be created, regardless of whether a human or an LLM wrote the code." For a narrow enough function, Datadog removed the human entirely. The system proposes optimizations with an LLM, formally verifies safety properties, shadow-evaluates candidates on real production traffic, and **hot-swaps the winner into the running service** with no human review and no restart. The goal is "optimal proof carrying code per workload, per tenant, in real time."
	- **Best of BitsEvolve and JIT**: a JIT compiler (e.g., PostgreSQL's LLVM JIT) optimizes online in milliseconds but only refines execution. BitsEvolve can discover new algorithms, but needed human review and a deployment, often taking hours. Part 2 combines the two: discover better algorithms and apply them almost immediately.
	- **The target: Unicron**, Datadog's time-series aggregation service. It maintains materialized views for dashboards: for every incoming message and every configured query, it decodes the payload, matches filter predicates and batches points for SUM, MAX or AVG.
		- **Scale**: one large customer with 10,000 hosts × 200 metrics × 50 tag combinations has 100M unique time series. Across all customers the total reaches hundreds of billions, sharded across hundreds of machines.
		- **Why the optimal code keeps changing**: aggregation configurations are auto-generated from dashboard query patterns and change daily, weekly and monthly. Traffic comes from tens of thousands of customers with very different cardinalities and filters. Load balancing keeps reassigning organizations across nodes. So the code must evolve **per workload, per tenant, online**.
		- **Why it suits full autonomy**: clear inputs, clear outputs and a clear correctness oracle: does the evolved version produce the same results as the baseline?
	- **Architecture**: two servers. The **aggregation server** processes payloads. The **evolution server** runs beside it, optimizes the aggregation code with an LLM-backed evolutionary agent, and produces verified **WebAssembly (WASM)** modules the aggregation server can hot-swap.
	- **The five-stage pipeline**: "each stage is a verification boundary."
		- | Stage | What happens | What it guarantees |
		  | --- | --- | --- |
		  | **1. Specialization** | The organization ID and aggregation spec are bound into the function body as compile-time constants. The compiler and LLM then remove dead code paths, precompute filter lookup tables and restructure around the known workload | Deterministic transformation |
		  | **2. LLM evolution** | Evolutionary search. A SQLite database tracks every candidate across generations. Parents are picked by power-law sampling, with inspiration drawn from a diverse archive of high performers. The LLM explores the Git repo with **RLM patterns** (remembering file structure and writing REPL scripts) instead of loading the whole codebase into context. Each generation is a Git commit | Candidates must compile |
		  | **3. Formal verification** | **Verus** proves safety properties of the codec libraries the evolved code calls: no overflow in varint decoding, bounded iteration, valid memory access, correct StreamVByte parsing. Proofs live in the same source files as the code | The build fails if code violates the spec; proofs can't drift out of sync |
		  | **4. Shadow evaluation** | Incoming messages are split into a training set (sent to the evolver) and a held-back validation set. Each candidate runs on the held-back messages and its output hash is compared with the baseline's | Any mismatch rejects the candidate, whatever its benchmark score |
		  | **5. Live hot-swap** | Verified modules are registered in an `RwLock<HashMap>` keyed by organization ID and aggregation config. In-flight batches finish on the old code; new batches use the new code. An `evolver_task` polls for improved candidates every 5 minutes | Zero downtime, no restarts |
	- **WASM as the security sandbox**: evolved code runs inside the aggregation server's process, so WASM is the isolation boundary. It can't touch host memory or system calls unless allowed. Modules are validated with **wasmparser** and their **Ed25519** signatures checked. For speed, the host-guest interface uses WebAssembly Interface Types (WIT) with step-wise decoding to avoid copying whole payloads, and Wasmtime's pooling allocator preallocates memory to avoid syscalls.
	- **Results**:
		- **Workload 1**: one organization monitoring CPU across 100 services, each query filtering on a different service name, SUM over 30-second intervals, on a deliberately scaled-down Unicron under load.
			- | Source | Gain | Mechanism |
			  | --- | --- | --- |
			  | Specialization | +44.5% | Dead-branch elimination, constant inlining, precomputed filter data |
			  | LLM evolution (3 generations, **Claude Opus 4.6**) | +155% | A HashMap-based O(1) filter lookup replacing O(N) iteration, loop restructuring, removing allocations |
			  | **Combined** | **+270%**: 7,106 → **26,263 msg/s** | Multiplicative: specialization simplifies the code that evolution then restructures (*my check*: 1.445 × 2.55 ≈ 3.69×, matching 26,263 / 7,106 ≈ 3.70×) |
		- **Workload 2**: 100 group-by tag combinations on the same metric: **+541%** over the production baseline.
		- The baseline is the current production generic aggregation function, which works for every organization and spec. The improved algorithm was verified and deployed autonomously **in minutes**.
	- **Insights from Part 2**:
		- **Specialize before you evolve**: the post says specialization was "consistently the single largest individual contributor across runs," and that binding hot-path parameters before evolutionary search "made the biggest difference." In the run shown, though, the multi-generation evolution step contributed more (+155% vs. +44.5%).
		- **What LLMs add over compilers**: the O(N)-to-O(1) HashMap change is a structural algorithm change that profile-guided optimization or JIT compilation "would not easily produce." The LLM found it because the loop let it explore freely while verification rejected any wrong variant.
		- **Evolution moves in jumps**: like ShinkaEvolve, most generations improve incrementally, and occasional mutations find qualitatively different algorithms.
		- **Held-back data blocks reward hacking**: without it, a perfect score is trivial: just output the expected hash.
		- **Keep target files under ~16 KB**: above that, LLM-generated code often has unclosed delimiters or truncated functions. In one early run, **all 30** optimization attempts failed to compile until test functions were moved to separate files.
		- **Project context matters**: WASM guests run in `no_std`, so the standard `HashMap` is unavailable. The LLM has to inspect `Cargo.toml` and find `hashbrown::HashMap`. Without full project context it can't.
		- **Why full autonomy worked here**: every stage is a verifiable abstraction (deterministic specialization, compilation and Verus checks, shadow evaluation on unseen traffic, a WASM sandbox, signatures), and the function is "constrained enough that every property we care about is machine-checkable."
		- **Where it goes next**: as scope grows, so does the cost of being wrong, and the harness must grow with it. The authors expect programming models to move toward designs that are easier to verify: actor-oriented architectures, strongly typed languages and effect systems. Observability platforms track empirical properties in real time, and techniques like **temporal shrinking** can pinpoint the exact moment something went wrong.
- ## Read-through for \$DDOG (my framing, not Datadog's)
	- **Datadog's pitch**: "When the harness depends on observability to close the loop, the observability platform becomes the **control layer for agent-built software**." If agent-written code needs telemetry to be trusted, more agent-written code means more observability demand. This is the same argument as [[2026-11-09-ben-congdon-agentic-monitoring-observability]].
	- **Agents as the consumer of telemetry**: here the agent reads Datadog metrics through pup to verify its own changes, as OpenAI's Codex queries Datadog in [[2026-12-07-openai-internal-observability-codex-datadog-dashboards-to-skills]].
	- **The build-vs-buy edge cuts both ways**: Datadog used agents to build a Kafka replacement with about 5× lower p50 produce latency on one staging workload (*my math*: 116 / 22.2 ≈ 5.2). The same methods lower the cost for customers to build their own infrastructure, including observability back ends.
	- **Cheaper aggregation on Datadog's own hot path**: Part 2's 3.7–6.4× throughput on per-tenant aggregation (*my math* from +270% and +541%) would lower compute cost per metric if it generalizes across tenants (*my inference*). The post doesn't say how widely it runs in production or what it saves.
	- **Caveats**: Part 1's two systems were in staging, not production, at the time of the post. The post is Datadog marketing its own approach, and the results are self-reported.
	- Related: [[2026-11-datadog-husky-architecture-and-consistency]], [[2026-12-multi-agent-orchestrator-architecture]] and [[2026-09-13-pragmatic-engineer-codex-harness-shrinks-cloud-execution]].
