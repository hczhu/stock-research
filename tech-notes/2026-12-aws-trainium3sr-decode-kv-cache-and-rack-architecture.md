tags:: [[$AMZN]], [[AWS]], [[Trainium]], [[Trainium3]], [[Trainium3SR]], [[Trainium4]], [[inference]], [[decode]], [[KV-cache]], [[SRAM]], [[DRAM]], [[HBM]], [[semiconductor]], [[SemiAnalysis]], [[ai-model:GPT-6.3 Astra]], [[ai-effort:high]]
file-created-at:: 2026-12-23
file-updated-at:: 2026-12-23

- ## AWS Trainium3SR: what moves when the model generates a token?
	- **One-liner**: Each decode stage keeps the keys and values (KVs) for its own layers. As the model generates a token, stages pass **activations** to one another. They don't pass the user's entire KV cache along with every token.
	- **Source**: Myron Xie, Afzal Ahmad, Wega Chu et al., [The Everything Store Now Sells Annapurna Silicon](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna), SemiAnalysis, December 2026. PDF pp. 3-19 cover Ergo and Trainium3SR; pp. 21-32 cover Trainium4.
- ## Follow one request from prompt to tool call and back
	- This example follows **UltraSpeed**, where Trainium3SR handles all decode layers. The cache holds the attention keys and values computed for earlier tokens so that later tokens can use that history without processing the whole prompt again.
	- **1. Prefill on Trainium3.** A worker processes the input in parallel using high-bandwidth memory (HBM). It knows which decode sled owns each layer, so it splits the resulting cache by layer rather than sending every sled a full copy.
	- **2. Push over the network.** The prefill worker sends each shard over AWS's Elastic Fabric Adapter (EFA). The receiving Nitro v7 network card writes it directly into that sled's DDR5 pool. A semaphore signals the decode chip that the write is complete.
	- **3. Pull locally when ready.** Once the signal arrives and the chip has a free slot, it copies the shard from DDR5 into on-chip SRAM. The decoder can finish the current microbatch (a small group of requests processed together) without reserving scarce SRAM while it waits for network traffic.
	- **4. Generate successive tokens.** Each stage uses its resident weights and cached KVs, adds the new token's KVs for its attention layers, and forwards the intermediate representation (activation) to the next stage. The final stage produces scores for the next token. Generation repeats with the selected token.
	- **5. Pause at a tool call.** While user A waits for a tool, the decoder saves A's updated KV shards back to the local DDR5 pools and loads user B's shards. SemiAnalysis puts a local context swap at roughly **1 ms or less**. The full cache need not travel back to the prefill server.
	- **6. Resume user A.** If the prefix is still cached, the decoder can reload it locally. The model must process the new tool result, but it need not recompute the entire conversation.
	- **Why push and then pull?** Prefill workers handle routing across the network, so the decoder does not have to coordinate remote reads from hundreds or thousands of workers. The decoder controls the much shorter local transfer because it knows when SRAM is available.
- ## The DDR5 pool is distributed across sleds
	- The air-cooled rack reuses Trainium3's backplane, power delivery, management nodes and four NeuronLink switch trays. The new compute sled puts a large pool of ordinary server memory close to the decode chips.
	- | Hardware unit | Compute and SRAM | DDR5 and connectivity |
	  | --- | --- | --- |
	  | Trainium3SR package | Four TSMC N5 dies, 4 GB SRAM, ~1 PFLOP/s FP4 | No HBM or CoWoS; estimated SRAM bandwidth above 400 TB/s |
	  | One slice | Two packages, 8 GB SRAM | One PCIe 6 switch connects both chips to a CXL-controlled DDR5 module and 400 Gb/s of EFA |
	  | One 2U sled | Four slices, eight packages in a mesh, 32 GB SRAM | Four DDR5 modules totaling an estimated 2-4 TB; one 1.6 Tb/s Nitro v7 card |
	  | Full rack | 16 sleds, 128 packages, 512 GB SRAM | Estimated 32-64 TB DDR5 across the sleds; 25.6 Tb/s aggregate EFA |
	- **Capacity versus bandwidth**: DDR5 holds queued and paused sessions. SRAM holds weights and active KVs. The quoted SRAM bandwidth is internal to the chip, not the speed at which DDR5 can refill it.
	- **Why a model can need two racks despite all that DDR5**: SemiAnalysis estimates ~530 GB for a trillion-parameter model's FP4 weights, already more than one rack's SRAM before any active KVs. The DDR5 pool does not expand the SRAM available to execute a layer.
- ## Two decode modes: where does attention run?
	- | Work during decode | UltraSpeed | UltraEfficient |
	  | --- | --- | --- |
	  | Mixture-of-experts feed-forward computation | Trainium3SR | Trainium3SR |
	  | Sliding-window attention | Trainium3SR | Trainium3SR; the window bounds how much KV history is needed |
	  | Global attention | Trainium3SR | Trainium3; HBM holds the long-context KVs |
	- **Why the split works for Amazon Ergo**: Its attention pattern is three windowed layers for every global layer. In UltraEfficient mode, only about one attention layer in four needs the HBM system. That ratio depends on model architecture.
	- **Performance context**: Amazon demonstrated 2,200 output tokens/s per user on Ergo 1.0 (1.1T total parameters, 55B active), roughly 5× Trainium3 alone. The demonstration did not specify context length or turn count, so it does not establish sustained speed in a multi-turn agent loop.
- ## Calculating KV traffic: prefill HBM → EFA → sled DDR5 → chip SRAM
	- **Count each layer's retained tokens.** For equal-size keys and values, `KV bytes per layer = 2 × retained tokens × KV heads × head dimension × bytes per element`. The 2 counts K and V. Use KV heads, not query heads, and the cache precision, not the weight precision. Sum only the layers assigned to the destination. See [Hugging Face's KV sizing formula](https://huggingface.co/blog/kv-cache-quantization) and the transfer path on PDF pp. 12-15.
	- **Illustrative cold request, not an Ergo specification.** Assume 8,192 prompt tokens, 8 KV heads of dimension 128, BF16 (2 bytes), and no replication, padding or compression. Each retained token costs `2 × 8 × 128 × 2 = 4,096 bytes` per layer.
		- **16 global layers** retain every token: `16 × 8,192 × 4,096 = 512 MiB`.
		- **48 sliding-window layers** retain only the latest 1,024 tokens: `48 × min(8,192, 1,024) × 4,096 = 192 MiB`.
		- **UltraSpeed** sends both groups to Trainium3SR: **704 MiB**. **UltraEfficient** sends only **192 MiB** there if the global KVs stay on Trainium3. This excludes activation traffic between the two systems.
	- **Follow the 704 MiB in UltraSpeed.** Assume each of 16 sleds owns one global and three windowed layers, with an even split across its four slices and eight chips.
	- | Transfer or memory operation | Per request | How to count it |
	  | --- | ---: | --- |
	  | Prefill HBM read → EFA send | 704 MiB | One payload split across destinations, not 16 full copies |
	  | Nitro EFA receive → DDR5 write | 44 MiB per sled | 32 MiB global + 12 MiB windowed, or 11 MiB per slice. This is the receiving side of the same network transfer. |
	  | DDR5 read → SRAM fill | 5.5 MiB per chip | 44 MiB per sled again, now over local links. DDR5 handles 88 MiB per sled for the initial write and read combined. |
	  | SRAM → DDR5 on pause, then DDR5 → SRAM on resume | 712 MiB each way across all sleds if copied in full | After 128 more cached tokens, global KVs grow by 8 MiB and the full windows roll forward. A local restore adds no EFA traffic for that prefix. |
	- **Bandwidth**: Multiply payload by new requests per second. At 100 such prompts/s, aggregate EFA payload is **73.8 GB/s**, or **4.61 GB/s per sled**. Do not multiply the prompt handoff by output token count.
	- **Transfer time**: Divide bytes by effective bytes/s on each path. At the sled's 1.6 Tb/s line rate (200 GB/s), 44 MiB takes at least **0.23 ms**. If all shards share one equally fast sender, sending 704 MiB takes at least **3.69 ms** even with 16 parallel receivers. For the local fill, divide 44 MiB by measured DDR5-to-SRAM bandwidth, not EFA or on-chip SRAM bandwidth. These estimates exclude protocol overhead and queuing.
- ## How the decoder keeps multiple users moving
	- **Across stages: pipeline parallelism.** Amazon's example (PDF p. 17) uses ten stages: embeddings, eight stages of two transformer layers each, then the language-model head. A token crosses from rack 0 to rack 1 and returns to rack 0 for the head. Different stages work on different microbatches at the same time.
	- **Within a stage: tensor parallelism.** Four chips share the work in the example, with two stages per sled. AWS chooses the smallest group that can hold the stage's weights and KVs for all in-flight users while meeting the latency target. Smaller microbatches shorten each stage's execution time.
	- **Why not split by expert?** At small batch sizes, only some experts receive tokens. Routing tokens among expert owners adds communication latency, and the benefit of reusing weights across a larger batch matters less with high SRAM bandwidth.
	- **What a hop costs**: NeuronLink connects stages within a rack in under 1 µs. EFA carries activations across racks in ~3.6-10 µs per hop, depending on switch count. These are hop latencies, not times to copy a whole user's cache.
	- **When prefetch hides the copy**: While A generates, the decoder can load B's cache into spare SRAM. The copy finishes in time if `KV bytes to load ÷ effective local bandwidth ≤ remaining compute time before B starts`. Long coding or reasoning outputs give the copy more time. Frequent short tool calls can leave the chip waiting for DDR5 or keeping an inactive user in SRAM.
- ## Trainium4: extending NeuronLink across racks
	- Trainium4 is the next HBM-based accelerator, distinct from the SRAM decode chip. At publication it had not taped out. Amazon targeted 10× Trainium3's peak FP4 compute and 5× its memory bandwidth. SemiAnalysis modeled 288 GB of HBM4 at ~22.5 TB/s versus 144 GB of HBM3E at 4.9 TB/s on Trainium3, or **~4.6× bandwidth** at the assumed pin speed.
	- Unlike Trainium3SR's cross-rack EFA path, both proposed Trainium4 configurations extend the NeuronLink fabric beyond a single rack. SemiAnalysis projected the following designs:
	- | Trainium4 design | Packages per compute rack | Connected group | Cross-rack bandwidth per chip, each direction |
	  | --- | --- | --- | --- |
	  | Teton Big Max, active copper cables | 18 trays × 4 = 72 | 2 racks, 144 chips | ~2 Tb/s |
	  | Teton Big Max Plus, near-packaged optics | 36 trays × 2 = 72 | 16 compute racks, 1,152 chips | ~16 Tb/s |
	- **Related**: [Trainium3SR, Groq LPX and Cerebras CS-4 hardware comparison](../memos/2026-12-23-semianalysis-sram-decode-accelerators-trainium3sr-groq3-cerebras-cs4.md).
