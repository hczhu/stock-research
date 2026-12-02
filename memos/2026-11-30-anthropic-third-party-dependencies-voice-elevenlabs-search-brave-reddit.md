tags:: [[Anthropic]], [[$ANT]], [[OpenAI]], [[$GOOGL]], [[$RDDT]], [[ElevenLabs]], [[Brave]], [[web-search]], [[voice-AI]], [[vertical-integration]], [[data-licensing]], [[consumer-AI]], [[$GOOG]], [[Google]], [[Reddit]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-30
file-updated-at:: 2026-12-02

- ## Anthropic buys its voice and web-search layers from third parties; OpenAI and Google build theirs
	- **Source**: user-provided research notes (November 2026), checked against Anthropic's [subprocessor list](https://www.anthropic.com/subprocessors) (viewed 2026-11-30) and Reddit's public [robots.txt](https://www.reddit.com/robots.txt) (viewed 2026-11-30). The details of the voice architectures come from the notes and weren't independently verified.
	- **X posts**: my [X post](https://x.com/hzhu_/status/2127202401400819784) (2026-11-29) states the Brave and Reddit point quoted below. It quotes my earlier [post](https://x.com/hzhu_/status/2122769959537549795) (2026-11-17, tagged [[$GOOG]], [[$RDDT]]): Google's AI agent has an unfair advantage thanks to its gigantic search index. Claude and Muse can't scrape Reddit content on demand, while Gemini can look up Google's index at lightning speed, and Reddit happily allows Google's extensive crawling because it brings traffic and users.
	- **Thesis (the owner's view)**: Claude's consumer products rely more on outside vendors than Google's and OpenAI's do, in two layers:
		- **Voice**: Claude's voice output comes from **ElevenLabs** text-to-speech, while OpenAI runs its own native audio model (**GPT-Live**).
		- **Web search**: Claude searches the web through **Brave** (plus other vendors). Reddit **blocks outside crawlers**, while OpenAI and Google **pay Reddit** for access. "Without a comprehensive web index, the Claude chatbot is at a significant disadvantage when it comes to information gathering and analysis."

- ## What Anthropic's subprocessor list shows
	- | Subprocessor | Function | Products |
	  | --- | --- | --- |
	  | **Brave Search** | **Web search** | All products |
	  | **Parallel Web Systems** | **Web search** | All products except Claude for Government |
	  | **TurboPuffer** | **Web search** | All products except Claude for Government |
	  | **ElevenLabs** | **Text to speech** | Claude for Work |
	  | Google Cloud, AWS, Microsoft Azure | Cloud infrastructure | All products |
	  | Palantir Federal Cloud Service | FedRAMP cloud | Claude for Government |
	- **Search history**: Brave Search was added as a web-search subprocessor in **March 2025**, when Claude's web search launched. Testers at the time found Claude's results matched Brave's ([TechCrunch](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/), [Simon Willison](https://simonwillison.net/2025/Mar/21/anthropic-use-brave/)).
	- **More than one search vendor**: the list now names **three** web-search subprocessors, not just Brave. Parallel Web Systems sells a web-search API built for AI agents. TurboPuffer is a search and vector-database service. The list doesn't say how traffic is split among them.
	- **Speech-to-text vendor not disclosed**: none is listed, which fits the notes' point that Anthropic hasn't said which engine transcribes speech. It may run in-house or on the cloud providers' infrastructure.

- ## Voice: a pipeline of separate models vs. native audio
	- | | **Claude voice mode** | **ChatGPT Live Voice (GPT-Live)** | ChatGPT Advanced Voice (retiring) | ChatGPT Standard Voice (retiring) |
	  | --- | --- | --- | --- | --- |
	  | Architecture | **Three steps in turn**: speech-to-text, then a Claude text model, then **ElevenLabs** text-to-speech | **Native, two-way audio model** (GPT-Live-1 and GPT-Live-1 mini) that listens and speaks at the same time, with no separate speech-to-text or text-to-speech | One multimodal model (originally GPT-4o), audio in and out, but in discrete turns triggered by silence | Three-step pipeline: speech-to-text, text model, text-to-speech |
	  | Reasoning | Opus, Sonnet or Haiku on paid plans (fastest variant of the chosen model). Free plans are Haiku-only and Fable is excluded. **Haiku-only until July 2026** | Hands harder tasks (web search, tools, deep reasoning) to a **frontier text model in the background** while the conversation continues | Same model | Text model |
	  | Conversation | **Turn-based**: listens, pauses to think, responds | Handles interruptions, pauses and "mhmm"-style feedback | Turn-based | Turn-based |
	  | Status | Current | **Default since July 2026** | Retires **Dec 11, 2026**; still powers live video and screen sharing | Retires **Dec 11, 2026** |
	- **Anthropic's strengths here**: deeper reasoning and access to tools and connectors (Gmail, Calendar, Docs, Slack) rather than natural, overlapping conversation.
	- **Signs of an in-house voice model**: in **October 2026** Anthropic began asking consumer users to opt in to sharing voice recordings to improve how its models "understand and respond to speech." Nothing native has shipped.
	- **Google**: Gemini's voice runs on Google's own native audio models (Gemini Live), so it also owns this layer.

- ## Web search: the Reddit gap
	- **Reddit's robots.txt** (viewed 2026-11-30) says "User-agent: * / Disallow: /". It **blocks every crawler** by default and points to Reddit's Public Content Policy for access terms. A crawler-based index such as Brave's therefore can't legally crawl Reddit pages.
	- **Who pays for access**: Google (February 2024, reported at about \$60M a year) and OpenAI (May 2024) signed **data-licensing deals** with Reddit. These give structured access to posts and comments for search display and model training ([[2026-11-21-web-scraping-dmca-and-ai-data-licensing]]).
	- **Anthropic and Reddit**: Reddit **sued Anthropic in June 2025**, alleging it scraped Reddit content without a license. A possible Anthropic licensing deal was on the watch list in [[2026-07-21-reddit-q1-2026-hhhypergrowth-arpu-ads-ai-data]]. No deal is recorded in this repo.
	- **Why Reddit matters**: Reddit is one of the main sources of first-hand reviews, product comparisons and troubleshooting. Google has elevated it in search results, and it is heavily cited in AI answers ([[2026-11-15-google-referral-traffic-shift-reddit-people-booking-expedia-pinterest]]). An assistant that can't see fresh Reddit threads gives weaker answers to exactly these questions.

- ## How the three labs compare (memo's reading)
	- | Layer | Anthropic | OpenAI | Google |
	  | --- | --- | --- | --- |
	  | Frontier text model | Own (Claude) | Own | Own |
	  | Voice output | **ElevenLabs** (outside vendor) | Own native audio (GPT-Live) | Own native audio |
	  | Speech input | Not disclosed | Own (inside GPT-Live) | Own |
	  | Web index | **Bought from outside vendors** (Brave, Parallel, TurboPuffer) | Own crawler (OAI-SearchBot) and index, alongside a long Bing partnership, plus licensed content (Reddit and publishers) | **Own index**, the largest, plus a Reddit license |
	  | Compute | Rented and leased from Google, Amazon, Microsoft and others, plus Anthropic Direct ([[2026-10-26-anthropic-s1-notes]]) | Mostly rented (Microsoft, Oracle, CoreWeave and others) | Own TPUs and data centers |
	- **The pattern**: Anthropic has concentrated on the model, coding and enterprise, and buys the consumer layers around them. That fits a company where consumption-based revenue, mostly API, is about 79% of the total (9M 2026) and consumer voice and search are secondary. It is also why it has a consumer gap against two rivals that own those layers.
	- **What the dependence costs**:
		- **Quality and features**: Claude's voice is limited to turn-taking and an outside vendor's voice. Its search is limited to what its providers index, which excludes Reddit and likely other sites that block crawlers or license only to paying partners.
		- **Cost and margins**: each voice minute and search query pays a vendor's margin. This is small next to model compute, but it grows with consumer use.
		- **Supplier risk**: ElevenLabs and Brave sell to many AI companies, so Anthropic gets no exclusive advantage. Their pricing and terms can change.
	- **Why it may matter less**:
		- **Enterprise users rely on internal data**: business customers work mostly from their own systems through MCP connectors, not the open web. See "How Claude Creates Value for Customers" in [[2026-10-26-anthropic-s1-notes]].
		- **The gaps can be bought or built**: Anthropic is collecting voice data for in-house speech models, and a Reddit deal is a matter of money and settling the lawsuit. With \$146.6B of liquidity before the IPO, neither is a financial constraint.
	- **For Google and Reddit**: Google's owned index and Reddit license are an advantage that is hard for a model-only lab to copy. Reddit's blanket crawler block plus paid licenses turn its content into a gatekeeper asset, which supports its data-licensing revenue ([[2026-07-21-reddit-q1-2026-hhhypergrowth-arpu-ads-ai-data]]).
