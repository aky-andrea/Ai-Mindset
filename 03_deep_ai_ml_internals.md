# 03 — Deep AI & ML Internals

> **Scope:** How LLMs actually process tokens, store context memory, scale compute, sample outputs, and adapt via training or quantization. Load this file when designing prompts for long context, choosing models/hardware, or planning fine-tuning.

---

### 1. Tokenization & Byte-Pair Encoding (BPE)
- **Core Mechanism:** LLMs never read characters or words directly—they split text into integer IDs from a fixed vocabulary (~32k–128k tokens) built by **Byte-Pair Encoding (BPE)**, which iteratively merges frequent byte pairs (`"ing"`, `"tion"`, common whole words). Spaces often attach to the start of the next word (`" hello"` vs `"hello"`), and numbers split inconsistently (`1234` might be `12` + `34`).
- **How Engineers Actually Use It:** Engineers count tokens with the exact model tokenizer before sending requests, format structured data concisely (avoiding bloated whitespace or repeated XML/JSON noise), and watch out for languages/code where token count balloons 2–4x compared to English.
- **Common Failure Modes:** Asking an LLM to count letters in a word, reverse strings character-by-character, or align fixed-width columns—tasks where subword tokenization blinds the model to individual characters unless tools or character-split formatting are used.
- **Plain-English Prompt Hook:** *"Remember the model reads subword chunks rather than individual letters—if exact character counting, strict math, or fixed formatting matters, give it a code/calculator tool or verify outputs in code."*

### 2. Vector Embeddings & Cosine/Dot-Product Similarity
- **Core Mechanism:** An embedding model maps text (or images) into a fixed-length list of floating-point numbers (e.g., 768 or 1,536 dimensions) where semantically related concepts point in similar directions. **Cosine similarity** compares the angle between two vectors (ignoring length), while **dot product** scales with both angle and magnitude (identical to cosine when vectors are normalized to unit length).
- **How Engineers Actually Use It:** Engineers use embeddings for fast candidate retrieval (narrowing 1,000,000 docs down to top 50), clustering, and semantic deduplication—always pairing embeddings with keyword search and a cross-encoder reranker for final precision.
- **Common Failure Modes:** Treating embedding similarity as exact factual match (opposite sentences like *"Refunds are allowed"* and *"Refunds are not allowed"* score almost identically high because they share the same topic!), or mixing embeddings from two different models in the same index.
- **Plain-English Prompt Hook:** *"Use embeddings to find topically similar candidates quickly, not to judge exact truth or negation—always pair them with keyword matching for IDs and a second-pass check on the final top chunks."*

### 3. Self-Attention, Quadratic Context Cost & Lost-in-the-Middle
- **Core Mechanism:** In standard transformer **self-attention**, every token compares itself against every earlier token to gather context, meaning prefill compute scales roughly $O(N^2)$ with prompt length $N$. Research also shows the **Lost-in-the-Middle** U-shaped recall curve: models attend strongly to instructions at the **very beginning** and facts at the **very end** of a long prompt, while quietly missing facts buried in the middle.
- **How Engineers Actually Use It:** Engineers place core system rules at the top, retrieved evidence or user query near the bottom, prune dead conversation turns, and resist stuffing 80,000 noisy tokens when 4,000 sharp tokens give higher accuracy at 1/10th the cost and latency.
- **Common Failure Modes:** Dumping an entire 100-page PDF or chat log into the middle of the prompt and assuming the model reads every line with equal attention.
- **Plain-English Prompt Hook:** *"Put your strict rules at the very top, put the specific question and key facts near the very bottom, and strip out irrelevant filler in the middle so nothing important gets overlooked."*

### 4. KV-Cache & Prefix Caching
- **Core Mechanism:** During autoregressive generation, the model produces one token per pass. Instead of recomputing Key and Value attention tensors for every previous token on every step, inference engines save them in GPU VRAM (**KV-cache**). If multiple requests share the exact same starting tokens (system prompt, few-shot examples, shared handbook), **prefix caching** reuses those precomputed KV blocks instead of running prefill again.
- **How Engineers Actually Use It:** Engineers structure prompts so **static parts come first** (system instructions, tool schemas, stable docs) and **dynamic parts come last** (current timestamp, user ID, live message). Placing a live `timestamp` at line 1 invalidates the entire prefix cache on every single request!
- **Common Failure Modes:** Injecting per-user metadata or `Current time: 15:42:03` at the top of the system prompt—destroying prefix cache hit rates and spiking Time-To-First-Token and token bills.
- **Plain-English Prompt Hook:** *"Keep the top of the prompt completely static across requests (rules, tool definitions, shared docs) and put changing values like timestamps and user messages at the very end so prefix caching works."*

### 5. Mixture of Experts (MoE): RAM vs. Inference Speed Math
- **Core Mechanism:** A dense model activates 100% of its weights for every single token. A **Mixture of Experts (MoE)** model splits feed-forward layers into many specialized sub-networks ("experts") and uses a lightweight router to activate only top-$K$ experts per token (e.g., 70B total parameters, only ~12B active per token).
- **How Engineers Actually Use It:** Engineers pick MoE models when they want near-large-model intelligence at medium-model token speed—while remembering that **all** total parameters still have to sit in GPU/system RAM even though only a fraction run per token.
- **Common Failure Modes:** Assuming an "8B active / 100B total" MoE model fits on a 16 GB consumer GPU just because it runs fast like an 8B model—when loading all weights requires ~60+ GB even at 4-bit quantization.
- **Plain-English Prompt Hook:** *"When planning hardware for an MoE model, size RAM/VRAM for total parameters (plus KV-cache), while estimating response speed from active parameters per token."*

### 6. Sampling Controls & Constrained Decoding
- **Core Mechanism:** At each step, the model outputs raw scores (**logits**) across the entire vocabulary, converted via softmax into probabilities. **Temperature** scales sharpness (0 = greedy/deterministic; higher = flatter/more random), **Top-P (nucleus sampling)** restricts choices to the smallest token set summing to probability $P$, and **constrained decoding (grammar/JSON schema masking)** sets disallowed token probabilities to $-\infty$ before sampling so invalid syntax cannot be emitted.
- **How Engineers Actually Use It:** Engineers use low temperature (`0.0–0.2`) + schema-constrained decoding for extraction, routing, and tool calls, reserving higher temperature (`0.6–0.9`) for brainstorming or creative writing—and never changing prompt wording and temperature at the same time when debugging.
- **Common Failure Modes:** Asking nicely in English *"Return ONLY valid JSON"* with high temperature and no schema constraint—leading to conversational preambles (`"Sure! Here is..."`) or broken trailing commas in 1–5% of production runs.
- **Plain-English Prompt Hook:** *"Use low temperature (`0–0.2`) and enforce a strict output schema (constrained decoding or structured output mode) whenever software parses the reply, instead of hoping polite wording stops formatting errors."*

### 7. Post-Training Alignment: SFT, RLHF, DPO & GRPO
- **Core Mechanism:** Pretraining teaches next-token prediction on internet text, not helpful behavior. **SFT** (Supervised Fine-Tuning) teaches instruction/format patterns via curated input-output pairs. **RLHF** trains a reward model on human preferences and optimizes the policy with PPO; **DPO** skips the separate reward model by contrasting chosen vs. rejected response pairs directly; **GRPO** optimizes reasoning models by scoring groups of sampled solutions against verifiable checks (math/code tests) without a giant value network.
- **How Engineers Actually Use It:** Engineers start with SFT on 500–5,000 ultra-clean examples for format/style adaptation, add DPO when the model knows the skill but picks undesirable tone/habits, and reserve RL/GRPO for domains with automated verifiable graders (unit tests, math solvers).
- **Common Failure Modes:** Skipping data cleaning and dumping 100,000 noisy scraped examples into SFT—teaching the model bad habits faster—or running RL without strict checks against reward hacking (models gaming formatting quirks for higher reward).
- **Plain-English Prompt Hook:** *"Before fine-tuning, decide whether you're teaching a new format/skill (small clean SFT set), fixing preference/style (chosen vs. rejected DPO pairs), or optimizing verifiable multi-step reasoning."*

### 8. Quantization (FP16/FP8/INT4) & LoRA Fine-Tuning
- **Core Mechanism:** **Quantization** shrinks weight precision from 16-bit floats (2 bytes/param) down to 8-bit (1 byte) or 4-bit (~0.5 bytes), cutting VRAM use and memory-bandwidth bottlenecks during token generation. **LoRA** freezes the giant base weights and trains tiny low-rank adapter matrices ($A \times B$) injected into attention/MLP layers, cutting training memory by 10x+ and letting one base server hot-swap multiple small task adapters.
- **How Engineers Actually Use It:** Engineers run FP8 or high-quality 4-bit quantization (AWQ/GGUF Q4_K_M+) for serving cost/speed, keeping KV-cache at FP8/BF16 when long-context recall matters, and train QLoRA adapters on single GPUs before evaluating against the unquantized baseline.
- **Common Failure Modes:** Crushing small models (under 8B) down to aggressive 2-bit/3-bit quantization where instruction following and JSON syntax collapse, or forgetting to test multi-step reasoning regressions after quantizing.
- **Plain-English Prompt Hook:** *"Use FP8 or solid 4-bit quantization to fit models and boost speed, but keep tiny models above 4-bit and re-run your exact pass/fail accuracy tests before shipping."*
