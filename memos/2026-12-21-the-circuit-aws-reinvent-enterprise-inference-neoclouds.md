tags:: [[The Circuit]], [[Ben-Bajarin]], [[Jay-Goldberg]], [[podcast]], [[$AMZN]], [[AWS]], [[Bedrock]], [[enterprise-AI]], [[inference]], [[Trainium]], [[open-weights]], [[neoclouds]], [[$CRWV]], [[$NBIS]], [[$CRDO]], [[$MRVL]], [[$LITE]], [[interconnect]], [[ai-model:GPT-6.3 Astra]], [[ai-effort:high]]
file-created-at:: 2026-12-21
file-updated-at:: 2026-12-21

- ## Why AWS could win enterprise inference after lagging in training
	- **Source**: Ben Bajarin and Jay Goldberg, [The Circuit #196: AWS re:Invent, AI diffusion, and more AI compute and adoption trends](https://podcasts.apple.com/lc/podcast/aws-re-invent-ai-diffusion-and-more-ai-compute/id1661329711?i=1000806211406), December 7, 2026.
	- **Bajarin’s thesis**: Enterprises tend to run AI where their data already sits. As adoption spreads beyond the biggest AI buyers, he could see AWS handling **60–70% of enterprise inference workloads**. That’s his upside scenario, not measured market share.
- ## What developers and attendees told the hosts at re:Invent
	- **A chance conversation on a bench**: A site reliability engineer treated AI as one more software workload. His company mostly used Claude through Bedrock because its existing AWS service agreements and compliance controls already covered it. Asked whether he had enough GPUs, he replied, “So long as they have enough GPUs, I have enough GPUs.”
	- **Developers had a different verdict from analysts.** Some longtime AWS observers found the launches dull. Developers welcomed tools that helped them meet IT requirements for rolling out AI. Governance sessions were packed, and expo-floor conversations kept returning to monitoring, compliance and data security.
	- **Which clouds made the shortlist?** Some attendees would consider Azure or Google Cloud alongside AWS. Specialist GPU clouds were “not even on the radar.” The first question was where the company’s data already lived.
	- **CIOs wanted proof for auditors** that sensitive data stayed private. People in chip-design software raised a separate concern: sharing proprietary data with an AI lab that might later compete with them.
	- **Early Ergo users**: Developers testing Amazon’s open-weight model reported good initial results. The hosts heard similar praise from Amazon employees who used it in their own work.
- ## Amazon can change what runs underneath Bedrock
	- **Model choice**: The hosts said Claude Haiku could already undercut many open models on simple tasks. Customers still wanted open weights to limit dependence on one lab. [Amazon Ergo](https://aws.amazon.com/products/ergo/) gives AWS an alternative to Anthropic for routine work without having to beat the best model on every task.
	- **Custom chips**: The hosts estimated Graviton costs Amazon **20–30% less** than comparable third-party CPUs. They see a similar opportunity to lower customer prices while retaining more margin with Ergo on Trainium. [Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) pairs Trainium3 for processing prompts with an SRAM chip for generating tokens. The hosts singled out real-time threat detection and voice as uses for faster responses.
- ## Where that leaves infrastructure suppliers
	- **CoreWeave and Nebius**: The hosts saw them supplying extra capacity more readily than winning core enterprise workloads. Goldberg raised a possible **2027 GPU surplus** if new capacity gets power on time and model improvements let each GPU serve more users.
	- **Credo and Marvell**: Both hosts expect more connections per rack. For Credo, they expect short copper links to persist as fiber expands. For Marvell, the unresolved question was what owning Lumentum would deliver that a close optical partnership could not.
