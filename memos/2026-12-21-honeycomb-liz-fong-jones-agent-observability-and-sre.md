tags:: [[Honeycomb]], [[observability]], [[agentic-monitoring]], [[SRE]], [[OpenTelemetry]], [[agents]], [[AI]], [[SaaS]], [[ai-model:GPT-6.2 Sol]], [[ai-effort:medium]]
file-created-at:: 2026-12-21
file-updated-at:: 2026-12-21

- ## Honeycomb’s case for measuring reliability by the failures teams prevent
	- **Source**: Supplied transcript of Informa TechTarget’s *ITOps Query* interview with Liz Fong-Jones, Honeycomb technical fellow and longtime site reliability engineer (SRE), late 2026.
	- The [Apple Podcasts link supplied with the transcript](https://podcasts.apple.com/us/podcast/the-twenty-minute-vc-20vc-venture-capital-startup/id958230465?i=1000806126614) opens a separate *20VC* interview with Steve Jurvetson. The comments below come from the transcript.
	- **Thesis**: Fong-Jones sees two distinct jobs for observability vendors. Agents can extend scarce reliability expertise to more engineering teams. Those agents also create a monitoring problem of their own because a long sequence of successful calls can consume money without completing the task.
- ## Why “100 outages resolved” can reward the wrong behavior
	- The host asked whether infrastructure teams are adopting agents as quickly as coding teams. Fong-Jones pointed out that vendors such as BigPanda were automating alert response years before coding agents took off. The harder question is what changes after an incident.
	- **“How do we make sure that we are not just paying the vendor to resolve the same incident five or ten times over?”** A vendor can claim credit for 100 recoveries even if the same fault keeps recurring. Engineering teams create a similar incentive when they promote the people who repeatedly rescue a service while giving little credit for removing the underlying bug.
	- Honeycomb’s Goal Agents start with a product decision. Engineers identify a critical customer journey, set a service-level objective (SLO) and specify how much failure they can tolerate. The agent then inspects failed events, traces and source code for patterns that threaten that error budget.
	- An emerging capacity shortage or a bug affecting a small fraction of requests can warrant investigation before anyone gets paged. Humans decide which findings merit a fix and verify the agent’s explanation. The interview gives no measured reduction in repeat incidents.
- ## Which SRE decisions can move to software?
	- **“Our goal is to automate toil.”** Fong-Jones defines toil as repetitive work that yields little learning or business value. Renovate and Dependabot already handle routine dependency upgrades. She sees failed deployments and feature flags as candidates for the same treatment.
	- **“Why can’t the robots revert first, ask questions later?”** When a release clearly degrades service and rollback is safe, automation can restore the prior state. Engineers then decide how to proceed, what reliability guarantees to make and which technical debt to retire.
	- **“The spectrum of what is automatable has increased.”** She sees jobs built around repeating the same process as particularly exposed. Her own assessment changed quickly. In late 2025 she resisted coding agents, by February 2026 she rated their output at Honeycomb’s junior developer level, and by July she judged it better than her own. These are personal assessments.
	- She estimates that **one SRE may support 20 teams**. Encoding that engineer’s guidance lets lower-priority teams get routine production checks that previously required personal attention they rarely received.
- ## AI for observability versus observability of AI
	- | Task | How it works | What the team learns |
	  | --- | --- | --- |
	  | Instrument new code | Coding agents can turn existing log statements into OpenTelemetry traces and add instrumentation alongside tests. | Teams can inspect behavior that engineers previously lacked time to instrument. |
	  | Verify a release | Honeycomb includes an observability plan in each pull request. A Goal Agent or coding agent with MCP access can compare the plan and code with production telemetry after merge. | Did the change have its intended effect? A human previously had to remember to open the graphs. |
	  | Explore production | Honeycomb gives engineers an hour each morning to examine production. Fong-Jones described asking an agent to scan thousands of traces for changes in how requests flow through the system. | A daily review can surface patterns nobody anticipated when defining alerts. |
	  | Observe an agent | Group individual calls into actions, then reconstruct the whole session with commands, responses, user input and token costs. | Which actions advanced the task, and which consumed money while repeating earlier work? |
	- **The front-end analogy.** Fong-Jones illustrated the problem with a **three-hour session spanning 200 actions**. The same interface that lets an engineer follow a mobile user’s journey and drill into one swipe’s network trace could let them inspect one command in an agent’s history.
	- **The additional cost dimension.** A swipe usually costs little. Each agent step can incur input and output token charges and command execution costs. Attributing those costs to actions within the session helps explain how an apparently healthy system ran up a bill.
	- The host cited a November Honeycomb survey in which **76%** of engineering teams said AI-generated code outpaced their ability to review and monitor it, and **65%** reported production incidents involving runaway agent loops or token spending spikes. The transcript gives no sample size or methodology.
- ## What makes automated releases practical
	- Fong-Jones cited one organization automatically approving and merging **over 40% of pull requests**. Its review agent, Shrek, rejects changes over **350 lines excluding tests** and asks for smaller submissions. People still decide what to build.
	- At **20–30 pull requests an hour**, she argued, a team needs to be able to disable a flag, ship a fix or restore an earlier build within **10–15 minutes**. A day’s delay can leave more than 100 changes to investigate. Slow build pipelines also discourage the small changes that automated reviewers can assess confidently.
	- For infrastructure, she favors version-controlled proposals with tests, explicit constraints, independent review and limited permissions. An agent asked only to minimize cloud spending could satisfy that objective by deleting the resources the business needs.
	- Honeycomb also generates pull-request explanations and quizzes. Fong-Jones wants junior engineers to learn to spot needless complexity and long-term maintenance problems even when the generated code passes its tests.
	- Related memo — [[2026-11-09-ben-congdon-agentic-monitoring-observability]]
