# Context Window and Tokenomics
- Large Language Models do not read words, track dollars, or process a prompt in a single uniform pass.
- Every API call is governed by three physical and mathematical realities.
	- How text is compressed into tokens.
	- How GPU hardware separates reading from writing.
	- Attention degrades as context grows.

## How Tokenizers Work and Token-to-Cost Conversion Math
### Why Subword Tokenization Exists
- Before an LLM can process text, a tokenizer converts raw strings into a sequence of integer IDs, where each ID maps to an entry in the model's fixed vocabulary ($V$).
- Character-level tokenization keeps the vocabulary tiny (~256 UTF-8 bytes), but turns a single paragraph into hundreds of tokens, dramatically increasing sequence length and quadratic attention cost.
- Word-level tokenization keeps sequences short, but explodes the vocabulary size and fails on unseen words.
- Modern LLMs solve this trade-off with subword tokenization, most commonly Byte Pair Encoding (BPE).
- Common words become single tokens, while rare words, compound terms, and code symbols split into reusable pieces.

### How Byte Pair Encoding (BPE) Works
- BPE is a deterministic compression algorithm trained on a representative corpus before model training begins.
- Initialize with Base Bytes:
	- Start with a base vocabulary of all 256 single-byte UTF-8 characters.
	- Any Unicode text, including emojis, non-Latin scripts, and binary symbols, can be represented without unknown-token errors.
- Count Adjacent Pairs:
	- Scan the training corpus and count the frequency of every adjacent pair of tokens.
- Merge the Most Frequent Pair:
	- Combine the highest-frequency pair into a new single token and add it to the vocabulary.
- Repeat Until Target Vocabulary Size:
	- Repeat steps 2–3 until the vocabulary reaches its target size $V$ (typically 32,000 to 256,000 tokens, plus reserved special tokens like `<|endoftext|>`, `<|im_start|>`, and tool-call delimiters).
- At inference time, the tokenizer splits input text using regex pre-tokenization rules (separating punctuation, whitespace, and numbers) and applies the learned merge rules in exact priority order.

### Tokenization Quirks
- Because BPE merges are learned statistically from training data, tokenization has non-obvious edge cases that directly impact accuracy and cost.

| Text Pattern | How BPE Tokenizes It | Engineering Impact |
|---|---|---|
| Leading spaces | `"hello"` and `" hello"` are different token IDs (spaces attach to the front of words, often shown as `Ġhello`). | Trailing whitespace in prompts can break prefix merges and degrade completion quality. |
| Numbers | Frontier tokenizers usually group digits into 1–3 digit chunks (e.g., `12345` $\rightarrow$ `123` + `45`). | Models do not see place value natively; multi-digit arithmetic without tool use is error-prone. |
| Non-English scripts | English averages ~4 characters per token. Languages with fewer training bytes or multi-byte UTF-8 characters (e.g., Bengali, Hindi, Japanese, Arabic) often require $1.5\times$ to $3\times$ more tokens for the same semantic meaning. | Multilingual apps face higher latency, smaller effective context windows, and higher per-user API spend. |
| JSON & whitespace | Pretty-printed JSON with 4-space indentation burns tokens on newlines and repeated spaces; verbose keys repeat across array items. | Compact JSON or tabular formats can cut structured payload token counts by 20–40%. |

### Token-to-Cost Conversion
- For standard English, use the baseline estimation heuristic:

	$$1\text{ token} \approx 0.75\text{ English words} \approx 4\text{ characters} \\
	1,000\text{ tokens} \approx 750\text{ words} \quad \vert{} \quad 1,000,000\text{ tokens} \approx 750,000\text{ words}$$

- LLM APIs price usage per 1 million tokens ($1\text{M}$ tokens), split into input rate ($P_{\text{in}}$) and output rate ($P_{\text{out}}$).
- For a single request with $T_{\text{in}}$ input tokens and $T_{\text{out}}$ output tokens:

	$$\text{Cost}_{\text{request}} = \left(\frac{T_{\text{in}}}{1{,}000{,}000} \times P_{\text{in}}\right) + \left(\frac{T_{\text{out}}}{1{,}000{,}000} \times P_{\text{out}}\right)$$

- In multi-turn conversations where previous outputs are re-sent as inputs on subsequent turns, verbose outputs compound costs on every future turn.

## Prefill Phase vs. Decode Phase Pricing Mechanics
- Across nearly every LLM provider, output tokens cost $3\times$ to $5\times$ more than input tokens.
- This price gap is not arbitrary markup, rather a direct reflection of how Transformer neural networks execute on GPU hardware.
- An LLM inference request is split into two distinct computational phases.

### 1. The Prefill Phase (Input Processing)
- When user submits a prompt of $N$ input tokens, the model already possesses all $N$ tokens simultaneously.
- **Parallel Execution:** The GPU processes all $N$ tokens in parallel using large matrix-matrix multiplications (GEMM).
- **KV Cache Creation:** For every layer in the Transformer, the model computes each token's Key ($K$) and Value ($V$) projection vectors and stores them in GPU memory (the KV Cache) so they do not have to be recomputed later.
- **Hardware Bottleneck (Compute-Bound):** Because thousands of tokens are multiplied against the model weights at once, the GPU's Tensor Cores run near maximum FLOP utilization.
- **Latency Metric:** Prefill duration determines Time to First Token (TTFT) - how long the user waits before seeing the first word appear.

### 2. The Decode Phase (Output Generation)
- Once the first token is generated, the model switches to autoregressive generation.
- It cannot predict token $t+1$ until token $t$ has been generated and appended to the sequence.
- **Sequential Execution:** The GPU processes one token at a time per sequence using matrix-vector multiplications (GEMV).
- **Memory Movement Bottleneck (Memory-Bandwidth-Bound):** To generate a single output token, the GPU must still read all model weights (tens or hundreds of gigabytes) plus the entire accumulated KV Cache from High Bandwidth Memory (HBM) into on-chip SRAM, only to perform a tiny amount of math on one vector.
- The Tensor Cores sit mostly idle waiting for memory transfers.
- **Latency Metric:** Decode speed determines Time Per Output Token (TPOT) (also called Inter-Token Latency), which governs streaming tokens-per-second.

### Side-by-Side Comparison

| Dimension | Prefill Phase (Input) | Decode Phase (Output) |
|---|---|---|
| Execution Pattern | Parallel across all prompt tokens | Sequential, one token at a time |
| Primary Operation | Matrix $\times$ Matrix (high arithmetic intensity) | Matrix $\times$ Vector (low arithmetic intensity) |
| GPU Bottleneck | Compute-bound (Tensor Core FLOPs) | Memory-bandwidth-bound (HBM data transfer) |
| KV Cache Role | Writes initial $K$ and $V$ tensors | Reads entire history + appends 1 new $K, V$ entry per step |
| User-Facing Metric | TTFT (Time to First Token) | TPOT (Time Per Output Token / streaming speed) |
| Relative Unit Cost | $1\times$ (baseline) | $3\times$ to $5\times$ (locks GPU memory capacity over time) |

### Why This Matters for System Design
- Long outputs tie up GPU memory.
	- A 1,000-token response requires 1,000 sequential forward passes, holding that user's KV cache in scarce GPU VRAM for seconds.
	- Providers price output tokens higher to compensate for lower hardware throughput and memory occupancy.
- Reasoning tokens are billed as output tokens.
	- Reasoning models generate hidden "thinking" tokens during decode before producing the final answer.
	- A 50-token final answer preceded by 2,000 hidden reasoning tokens incurs the expensive output rate for all 2,050 tokens.
- Engineering lever
	- Constrain output verbosity (e.g., concise schemas, max_tokens caps, enum classifications instead of prose explanations) whenever downstream code parses the result.

## Context Decay, Needle-in-a-Haystack Limits, and "Lost in the Middle" Syndrome
- A model's context window is the maximum number of tokens ($T_{\text{in}} + T_{\text{out}}$) it can attend to in a single forward pass.
- While modern frontier models advertise context windows of 128K, 200K, or 1M+ tokens, advertised capacity is not the same as effective reasoning capacity.

### Needle-in-a-Haystack (NIAH) Benchmarks
- This test evaluates long-context recall by embedding a specific, arbitrary fact (the "needle," e.g., "The secret passcode for the vault is 7492") at varying depths (0% to 100%) inside a large body of irrelevant filler text (the "haystack") and asking the model to retrieve it.
- **What NIAH proves:**
	- Modern models can achieve near-100% single-fact retrieval across 100K+ tokens when the needle is distinct from surrounding text.
- **What NIAH hides:**
	- Retrieving a single isolated fact is a surface-level lookup.
	- When benchmarks shift to multi-needle reasoning (synthesizing 4 scattered facts, resolving contradictions, or following complex constraints buried in long logs), accuracy drops sharply long before the hard token ceiling is reached.

### "Lost in the Middle" Syndrome

![The U-Shaped Attention Curve in LLMs.](https://substackcdn.com/image/fetch/$s_!NrJV!,w_848,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fad9e966a-1edf-4ddc-bf4b-14ab36e23b70_2910x1744.png)

- LLM retrieval and reasoning accuracy follows a pronounced U-shaped curve based on where relevant information sits inside the prompt.
- Models reliably use information at the very beginning (primacy bias) and very end (recency bias) of the context window, while performance degrades significantly when critical facts are buried in the middle.
- **Primacy Bias (Start of Context):** System prompts and initial instructions sit at token positions $0 \dots k$, receiving stable positional encodings and serving as "attention sinks" that anchor the Transformer's attention heads.
- **Recency Bias (End of Context):** The user's final question sits immediately before generation begins, giving nearby tokens strong local attention weights via Rotary Position Embeddings (RoPE), which naturally decay attention scores as relative token distance increases.
- **Attention Dilution in the Middle:** Because the Softmax function in self-attention must normalize attention weights across all $N$ tokens so they sum to $1.0$, adding tens of thousands of middle tokens spreads probability mass thin, causing subtle facts in the middle to be drowned out by noise.

### Context Decay (Context Rot)
- Even when facts are not strictly in the middle, stuffing a context window causes context decay (often called context rot).
- **Distractor Interference:** Semantically similar but outdated documents (e.g., 2023 and 2024 policy docs alongside 2026 docs) compete for attention and cause the model to blend facts or hallucinate.
- **Instruction Drift in Multi-Turn Chats:** As conversation history grows over 20+ turns, earlier system constraints lose influence relative to recent conversational patterns.
- **Cost & Latency Penalty:** Every extra 10,000 tokens of unpruned context increases TTFT and multiplies input token spend on every turn.

### Context Architecture Rules of Thumb
To counteract positional bias and context decay in production prompts:

- Put static instructions and role rules at the very top (tokens $0 \dots k$). This maximizes primacy attention and enables prompt caching.
- Place the highest-ranked retrieved documents at the edges (immediately after the system prompt or right before the user query), rather than sorting RAG chunks in ascending order where the best match lands in the middle.
- Repeat critical output constraints at the very bottom, directly beneath the retrieved context and user query, to leverage recency bias.
- Curate aggressively, treat context window space as scarce working memory, not cheap disk storage.
- Retrieve fewer, higher-precision chunks rather than dumping entire files.
