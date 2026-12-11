tags:: [[$DDOG]], [[Datadog]], [[coding-agents]], [[harness-engineering]], [[verification]], [[formal-methods]], [[deterministic-simulation-testing]], [[TLA-plus]], [[Kani]], [[property-based-testing]], [[observability]], [[Claude-Code]], [[Codex]], [[Redis]], [[Kafka]], [[Antithesis]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- # Datadog's Harness-First Engineering: Verifying Agent-Built Distributed Systems Without Line-by-Line Review
- **Source**: Alp Keles (research scientist), Jai Menon (staff research engineer), Sesh Nalla and Vyom Shah, "Closing the verification loop: Observability-driven harnesses for building with agents," Datadog blog (AI Harness Engineering), March 9, 2026. The user supplied a 10-page PDF. It is Part 1 of a series.
- **One-liner**: agents now write code faster than any team can review it, so "the bottleneck has moved from writing code to trusting what was written." Datadog's answer is **harness-first engineering**: invest in automated checks (simulation, specs, proofs, telemetry) that decide correctness in seconds. With a strong enough harness, Datadog had coding agents build a Redis clone and a Kafka-compatible streaming engine that reached staging, with the harness rather than code review as "the primary source of correctness."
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
	- **The verification frontier**: wherever a property can be verified automatically (tests, proofs, simulations, measurements), responsibility can move to the agent. Wherever it can't, the human stays in the loop. Even the largest experiments, some reaching **300,000 lines of code**, kept a human in the loop. Part 2 (Unicron × BitsEvolve) describes a system where "the human steps out of the loop entirely."
	- **How much to invest**: "invest in the harness in proportion to the cost of failure."

- ## Verification methods and technologies
	- | Method | Technology | What it checks | Speed and confidence (per the post; — if not stated) | Used in |
	  | --- | --- | --- | --- | --- |
	  | **Shadow-state oracle** | A simple HashMap running alongside the real executor | Compares responses after every operation; catches basic semantic bugs, but not timing-dependent paths | — | redis-rust (first layer) |
	  | **Deterministic simulation testing (DST)** with fault injection | FoundationDB / TigerBeetle-style simulator; **BUGGIFY** to widen windows for concurrent interference | Real production code under randomized scenarios, with synthetic network, disk and node faults; physical time is abstracted | **~5 s per run**; high. The **primary layer ("the workhorse")** | Both. Helix: 500 seeds per component, then **10M seeds** across components |
	  | **Formal specification** | **TLA+**, generated from architecture decision records (ADRs) | State variables, actions and invariants of replication, gossip and Raft; catches ambiguities early | ~2 min to read; gives "understanding" (symbolic layer) | redis-rust (replication, gossip); Helix (Raft) |
	  | **Exhaustive model checking** | **Stateright** (Rust) | All reachable states of a model | 30–60 s; proof | Helix |
	  | **Bounded verification** | **Kani** (Rust verifier) | Mathematical guarantees such as CRDT merge properties | ~60 s; bounded proof | Both |
	  | **Linearizability testing** | **Maelstrom** with the **Knossos** checker, at 1, 3 and 5 nodes | System-level correctness (linearizability) | — | redis-rust |
	  | **Compatibility suite** | Official **Redis Tcl** test suite | Behavior of the implemented Redis commands | — | redis-rust |
	  | **Property-based testing** | Metamorphic properties, round-trip properties (e.g., `decompress(compress(bytes)) == bytes`), differential testing | Classes of inputs instead of examples. These techniques found hundreds of bugs in GCC and were used to verify AWS Cedar | — | Helix |
	  | **System-level semantic invariants** | Kafka semantics checked in DST | Every acknowledged message is consumable, consumer offsets rise monotonically, leadership changes lose no writes | Inside DST runs | Helix |
	  | **Shadow traffic** | A redis-rust shadow cluster beside Redis 8.4 in **Ephemera**, Datadog's internal caching system | The same real workload sent to both | — | redis-rust |
	  | **Telemetry and benchmarks** | Datadog metrics read by the agent through **pup** (a Datadog interface), CPU profiles, **fio** for disk throughput | Latency, memory, network and throughput in staging | Seconds to minutes; **ground truth** (empirical layer) | Both |
	  | **Production observability feedback** | Metrics, logs, traces and agent trajectories | Mismatches between the modeled behavior and real execution; used to fix the harness itself | Continuous | The direction for future work |
	  | Unit tests | Standard | Baseline only. The agent's first code "compiled and passed unit tests but lacked rigor" | Insufficient alone | Both |
	  | Code review | Human | A fast gate ("bloom filter"), not the source of correctness | Doesn't scale with agent output | Both |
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

- ## Read-through for \$DDOG (my framing, not Datadog's)
	- **Datadog's pitch**: "When the harness depends on observability to close the loop, the observability platform becomes the **control layer for agent-built software**." If agent-written code needs telemetry to be trusted, more agent-written code means more observability demand. This is the same argument as [[2026-11-09-ben-congdon-agentic-monitoring-observability]].
	- **Agents as the consumer of telemetry**: here the agent reads Datadog metrics through pup to verify its own changes, as OpenAI's Codex queries Datadog in [[2026-12-07-openai-internal-observability-codex-datadog-dashboards-to-skills]].
	- **The build-vs-buy edge cuts both ways**: Datadog used agents to build a Kafka replacement with about 5× lower p50 produce latency on one staging workload (*my math*: 116 / 22.2 ≈ 5.2). The same methods lower the cost for customers to build their own infrastructure, including observability back ends.
	- **Caveats**: both systems were in staging, not production, at the time of the post. The post is Datadog marketing its own approach, and the results are self-reported.
	- Related: [[2026-11-datadog-husky-architecture-and-consistency]], [[2026-12-multi-agent-orchestrator-architecture]] and [[2026-09-13-pragmatic-engineer-codex-harness-shrinks-cloud-execution]].
