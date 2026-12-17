tags:: [[Databricks]], [[agents]], [[multi-agent]], [[agent-orchestration]], [[coordination]], [[coding-agents]], [[org-design]], [[Slack]], [[$CRM]], [[token-demand]], [[Reynold-Xin]], [[X-post]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-17
file-updated-at:: 2026-12-17

- ## A Databricks engineer's company of AI agents reinvented corporate bureaucracy, and the fixes were org-chart fixes
	- **Source**: [X post](https://x.com/rxin/status/2133353244315578691) by Reynold Xin ([@rxin](https://x.com/rxin)), Databricks co-founder, December 16, 2026, about 26.2K views, plus Xin's follow-up post in the same thread. The investor supplied the text.
	- **The anecdote**: an engineer at Databricks built "an entire company of AI agents," hundreds of them, to ship a new product. Progress was painfully slow, so the engineer asked the "VP of Engineering" agent to debug why.
	- **Xin's punchline**: "We taught AI to write code and it reinvented corporate bureaucracy."
	- **Is it real?**: Xin says yes, in reply to people who asked. The engineer and the product aren't named.
	- Related:
		- [[2026-10-29-deepmind-economics-of-intelligence-competence-coordination-agi-regimes]]: DeepMind's argument that AI is strong on competence but weak on coordination, and that coordination is what changes the economy.
		- [[2026-12-multi-agent-orchestrator-architecture]]: how multi-agent orchestrators handle delegation and context handoff.
		- [[2026-12-all-code-is-slop-guardrailing-ai-coding-agents]]: another team's approach to scaling coding agents, through guardrails and verification.
- ## The Diagnosis (from the "VP of Engineering" agent)
	- **Too much talk**: the agents spent more time talking than writing code.
	- **No clear owner**: nobody knew who was responsible for decisions.
- ## The Fixes, and the New Problem
	- | Step | What the engineer did or found |
	  | --- | --- |
	  | **Fix 1: hierarchy** | Killed the #general Slack channel where hundreds of agents were debating what to do. Every project now has a **lead agent** that breaks down the work and delegates to **PM, Design and Tech Lead** agents. The Tech Lead delegates to individual **SWE** agents |
	  | **New problem: the game of telephone** | Agents came back with work that didn't match what the engineer originally asked for, "just like a CEO setting direction and getting the wrong product 6 months later" |
	  | **Fix 2: verbatim intent** | The engineer's original words are now copied **verbatim** into every ticket and tracking doc, all the way down the org |
	- **Xin's closing joke**: "Somewhere, a management consultant is about to realize their TAM just increased by 1000x."
- ## Read-Through (my framing)
	- **Coordination is the bottleneck, not coding ability**: the agents could write code. What failed was communication overhead and unclear ownership, the same failure modes as human organizations. That matches the DeepMind essay's split between competence and coordination.
	- **Old management answers worked**: a clear chain of command, small teams with defined roles, and the original intent carried unchanged to every level. The value in multi-agent systems may shift toward orchestration: who owns which decision, and how context survives each handoff (*my inference*).
	- **Token demand**: if agents talk more than they code, a large share of tokens goes to coordination rather than output. Inefficient agent organizations inflate token use in the short run; better orchestration would raise output per token (*my inference*).
	- **\$CRM (Slack)**: the agents coordinated in a Slack channel, and the first fix was to shut it down. Chat-style many-to-many channels may suit agents poorly compared with structured tickets and delegation (*my inference*).
	- **Caveats**: one anecdote, told secondhand by a Databricks co-founder, with no numbers on agent count, cost, speed or output quality before and after the fixes.
