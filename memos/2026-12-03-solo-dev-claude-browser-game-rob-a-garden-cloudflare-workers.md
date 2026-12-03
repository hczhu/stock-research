tags:: [[Anthropic]], [[$ANT]], [[Claude]], [[$NET]], [[Cloudflare]], [[Cloudflare-Workers]], [[$RBLX]], [[web-games]], [[AI-coding]], [[solo-developer]], [[ad-monetization]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-03
file-updated-at:: 2026-12-03

- ## A solo developer built a browser game with Claude in 4 days: ~744K plays, ~€120 a day, no server cost thanks to Cloudflare Workers
	- **Source**: X thread by Thomas Tschinkel (@Tschinkel_), December 2, 2026, 73K views, 1.3K bookmarks, plus his reply to a follower's question (user-provided screenshots). Metrics come from a screenshot of his game dashboard; the hosting platform isn't named in the screenshots.
	- **Thesis (the developer's account)**: using **Claude**, he built the browser game **"Rob a Garden"** in **4 days**.
		- **Results**: about **750K plays**, making about **€120 a day**. His first two games made **€100 combined**.
		- **Multiplayer**: runs on **Cloudflare Workers' free plan** plus **peer-to-peer** connections between players' devices. "**I have no server cost.**"

- ## The data (dashboard screenshot)
	- | Metric | Value |
	  | --- | --- |
	  | Total plays | **743,935** |
	  | Total players | **417,508** |
	  | Impressions (times the game was shown) | **37M** |
	  | Click-through rate | **2.0%** |
	  | Total revenue | **€1,973.69** |
	  | Revenue per 1,000 plays | **€2.65** |
	  | Ad impressions | **1.6M** |
	  | Ad impressions per daily active user | **3.83** |
	- **Current run rate**: about **€120 a day** (the developer's figure).

- ## How he did it (the developer's account)
	- **Copy a proven concept**: "I didn't come up with a new idea." The game adapts **Steal Eggs**, a Roblox game where "you steal eggs, they hatch into animals that make money." The art also follows Roblox's look.
	- **Build with AI**: Claude wrote the game in four days.
	- **Multiplayer on a free tier**: asked how much the multiplayer backend costs:
		- **The "players" are bots**: the other players in the game "are actually **bots that simulate real players**."
		- **Real multiplayer is invite-only**: a mode for playing with friends through an **invite link**.
		- **The infrastructure**: Cloudflare Workers coordinate the server side (the **free plan, 100K requests per day**), and game traffic runs **peer-to-peer between devices**.

- ## Memo calculations
	- **The funnel**: 37M impressions × 2.0% click-through ≈ **740K plays**, matching the 743,935 reported.
	- **Per play and per player**:
		- **Plays per player**: about **1.8**.
		- **Revenue per player**: about **€0.005**, or half a euro cent.
	- **Ads**:
		- **Ad impressions per play**: about **2.2**.
		- **Revenue per 1,000 ad impressions**: about **€1.23** (€1,973.69 ÷ 1.6M × 1,000).
	- **Scale**:
		- **Daily users**: €120 a day at €1.23 per 1,000 ad impressions is about **97K ad impressions a day**. At 3.83 per daily user, that is about **25K daily active users**.
		- **Annualized**: if €120 a day held, about **€44K a year**. Total revenue so far equals about **16 days** at that rate, which fits a recent launch.
	- **Versus his earlier games**: this game has earned about **20×** his first two games combined, from the same four-day effort.

- ## Memo's reading
	- **AI collapses the cost of building, and distribution decides the outcome**:
		- **Same effort, different results**: three games with similar build effort earned very different amounts. Picking a proven concept (a copied Roblox mechanic) and the right distribution mattered more than the code.
		- **Implication**: as Claude makes building cheap, the value moves to **distribution, discovery and concept selection**. That is the same point made about solo AI game development in [[2026-11-11-solo-dev-ai-game-making-last-15-percent-ui-ux-door-problem]].
	- **Cloudflare's free tier as developer acquisition**:
		- **No server cost**: Workers' free 100K requests a day covers the server-side coordination (invite links and connecting players). Peer-to-peer connections carry the game traffic, so the developer pays nothing.
		- **A low barrier**: Cloudflare's developer platform lets AI-assisted builders ship real-time features without paying for servers.
		- **The upside for Cloudflare**: today the revenue is zero. It comes later, when a hit outgrows the free tier and needs paid Workers, Durable Objects or other services. This is the agent-built-apps funnel in [[2026-11-29-cloudflare-connect-2026-agentic-internet]] and [[2026-11-19-hhh-hypergrowth-cloudflare-agentic-flywheel-acts]].
	- **Roblox's mechanics leak to the open web**:
		- **Easy to clone**: a Roblox game's core loop can be cloned in days and published as a browser game. Roblox earns nothing from it, though the concept was proven on Roblox.
		- **Roblox's moat is elsewhere**: Roblox's advantage is its audience, social graph and payment system, not game mechanics ([[2026-11-12-stratechery-baszucki-roblox-aggregating-play-market]], [[2026-11-13-roblox-developer-economics-college-play-and-platform-friction]]).
		- **Cheap clones**: AI makes clones cheaper, which pressures Roblox developers more than the Roblox platform itself.
	- **Low revenue per user**: at about €1.23 per 1,000 ad impressions and half a cent per player, ad-funded web games pay little per user. That works only because AI and Cloudflare's free tier drive build and running costs to near zero.
	- **Disclosure**: the "other players" are bots, so the game looks more social than it is. That's common in casual games, but it is part of why the concept works.
	- **For Anthropic**: this is a consumer-scale example of Claude Code-style building by non-studio developers, part of the subscription and prosumer demand in [[2026-10-26-anthropic-s1-notes]].
	- **Limits**: one developer's self-reported results, a single dashboard screenshot, no costs other than server cost, and no data on retention or how long the €120 a day lasts.
