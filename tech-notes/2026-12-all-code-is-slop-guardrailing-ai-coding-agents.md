tags:: [[coding-agents]], [[agent-harness]], [[harness-engineering]], [[verification]], [[formal-methods]], [[TLA-plus]], [[Lean]], [[property-based-testing]], [[Antithesis]], [[Bombadil]], [[lint-rules]], [[static-analysis]], [[Cursor]], [[Grok]], [[xAI]], [[Electron]], [[React]], [[software-factory]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-17
file-updated-at:: 2026-12-17

- # Guardrailing AI Coding Agents: "All Code Is Slop (Except Mine)"
- **Source**: Lauren Tan (poteto), "All Code Is Slop (Except Mine)," talk on YouTube ([watch](https://www.youtube.com/watch?v=O_zcc6Xl12g)). The talk's date and venue weren't given. The investor supplied a summary with timestamps. Visual recap: [How One Team Makes AI Agents Trustworthy](https://m.youtube.com/watch?v=Npq5lwLyf8A).
- **One-liner**: SpaceXSI's Grok Bot team scaled coding agents to **11,000 pull requests in one month at a ~0.5% revert rate** by moving engineering effort from writing code to building deterministic guardrails and automated verification ([13:34](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=814)).
- **Results**: despite cutting releases daily and onboarding **227 contributors**, the Electron app got *faster* at startup, typing and chat switching ([13:50](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=830)).
- Related: [[2026-03-datadog-harness-first-engineering-verification-loop]] makes the same argument for distributed systems: the harness, not code review, decides correctness.

- ## The new paradigm
	- **Engineer for trust, not just speed**: agents turn any engineer into a high-volume "coding machine," so the core job becomes keeping or raising code quality while output scales ([01:04](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=64)). Tan spent about **six months** up front engineering a high-trust environment rather than trusting agents blindly ([01:32](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=92)).
	- **The inverse trust pyramid**: put the most effort into hard, deterministic constraints and the least into prose ([02:04](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=124)).
		- | Layer | Kind | What it covers |
		  | --- | --- | --- |
		  | **1. Codebase and architecture** | Deterministic | Clean APIs, structure, refactoring ([02:13](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=133)) |
		  | **2. Static analysis and tests** | Deterministic | Type systems, compilers, lint rules and test suites that put agents on the right path by default ([02:13](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=133)) |
		  | **3. Verification** | Runtime and formal | Checking system invariants, catching bugs, confirming the agent understood product intent ([02:36](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=156)) |
		  | **4. Prose** | Minimal | `AGENTS.md`, rules and skills, only for decisions that need judgment ([02:49](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=169)) |
	- **The codebase as a garden ("organic architecture")**: review volume went from about **3 PRs a day in 2024 to about 300**. Code now arrives as a continuous stream, and the codebase is the agent's largest input ([03:27](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=207)).
		- **Weeds**: workarounds, anti-patterns and tech debt get copied by future agents as established conventions ([04:25](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=265)).
		- **Gardeners**: engineers tend clean architectural "concrete foundations" so agent code grows cleanly around them ([04:03](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=243)).
	- **A golden age of verification**: formal verification and property-based testing aren't new, but they used to cost too much to write and maintain. Agents collapse that cost, making rigorous testing economical for everyday product engineering ([12:23](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=743)).

- ## The new workflows
	- **Turn corrections into deterministic checks**: when an agent makes a mistake, don't add another prose rule to `AGENTS.md` ([03:13](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=193)). Encode the fix as a lint rule, static check or cleaner API, so the whole class of bug disappears for good ([09:08](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=548)).
	- **Ban nuance-heavy APIs and comments**:
		- **`useEffect`**: APIs that need subtlety produce agent "slop," so the team banned React's `useEffect` in product code and confined it to internal framework APIs ([05:24](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=324)).
		- **Comments**: the team banned 99% of code comments, because agents used them as escape hatches to justify quick workarounds (such as imperative timers) instead of fixing root causes ([08:17](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=497)).
		- **Instructive lint errors**: error messages tell the agent to fix the underlying problem ([08:53](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=533)).
	- **Review verification artifacts, not lines of code**: as deterministic checks catch recurring defects, deep human review of product code fades and agents merge most of their own PRs ([16:44](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=1004)). Humans inspect videos, screenshots, state diagrams and formal proofs instead ([09:50](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=590)).
	- **Spend most tokens on verification**: about **70%** of daily token use now goes to verifying agent work, not generating code ([12:10](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=730)).
	- **Build foundations before the "software factory"**: automating a sloppy inner loop just multiplies slop and burns tokens ([15:30](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=930)). Once foundations are solid, add an automated outer loop: each time Grok Bot cuts a release, it launches a Cursor project that fuzzes the build like a real user, opens fix PRs for the bugs it finds and auto-merges them ([16:21](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=981)).

- ## The quality toolkit
	- | Tool | What it does |
	  | --- | --- |
	  | **Dune** | Internal client framework, like Next.js for Electron, built to embed desktop architecture guardrails and safe APIs ([04:58](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=298)) |
	  | **Dependency graph analyzer and custom lint rules** | Mechanically enforce boundaries, such as banning cross-imports between the `electron-renderer` and `electron-main` directories, so main-thread code can't cause UI jank ([06:15](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=375)) |
	  | **Chrome DevTools Protocol (CDP)** | Agents run and debug the app themselves ([10:06](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=606)) |
	  | **Feature Map** | A user-facing sitemap that gives humans and agents a shared vocabulary for UI elements ([10:19](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=619)) |
	  | **Custom CLIs and drivers in skills** | Reusable tooling that cuts token use and keeps tests reliable ([10:37](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=637)) |
	  | **Bombadil (Antithesis)** | Open-source, property-based UI testing. It explores the app's state space on its own to check correctness properties, and runs locally, in CI or inside Antithesis ([11:40](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=700)) |
	  | **TLA+** | Model-checks complex user flows, such as notifications across multiple devices and platforms ([10:52](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=652)) |
	  | **Lean** | Proves core algorithms correct, such as preventing flicker and jitter in the team's custom UI virtualization library ([11:05](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=665)) |
	  | **`pstack` and its `state-chart` skill** | Tan's Cursor plugin. The skill draws state machines from the user's point of view, so complex behavior can be reviewed alongside screenshots and videos ([12:59](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=779)) |
	  | **Cursor Cloud Agents and Projects** | Orchestrate hundreds to thousands of agents through connectors and routines for outer-loop fuzzing, bug fixing and auto-merging ([16:07](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=967)) |
