# 04 — AI Engineer Prompt & Context Architectures

> **Scope:** How production AI engineers stack prompts, context pipelines, tools, loops, memory, and automated evaluations. Load this file whenever designing an AI workflow, chatbot, or agent system.

---

### 1. The 5-Layer AI Engineering Stack (Prompt / Context / Harness / Loop / Graph)
- **Core Mechanism:** Production AI is never "just a prompt." It sits across five distinct layers: **Prompt** (instructions + output rules), **Context** (what facts enter the window right now), **Harness** (tool wrappers, schema validators, permission checks, UI hooks), **Loop** (multi-step execution, retries, stopping criteria), and **Graph** (routing or handing off across specialized sub-agents/workflows).
- **How Engineers Actually Use It:** When an AI feature misbehaves, engineers diagnose which layer actually failed before editing words—if a model missed a fact, fix **Context**; if it called a broken API, fix **Harness**; if it kept retrying forever, fix **Loop**; only rewrite **Prompt** when behavior with complete context is wrong.
- **Common Failure Modes:** Stuffing 40 lines of desperate rules into the Prompt layer to compensate for missing Context or a flaky Tool Harness—creating brittle, contradictory instructions.
- **Plain-English Prompt Hook:** *"Before rewriting instructions, help me check which layer is failing: the wording (Prompt), the facts fed in (Context), the tool/schema wrapper (Harness), or the retry/stop rules (Loop)."*

### 2. System Prompt Anatomy
- **Core Mechanism:** High-reliability system prompts separate concerns cleanly into ordered sections: **Job & Scope** (what it owns and doesn't), **Rules & Invariants** (non-negotiable constraints), **Tool/Output Contract** (exact structure), **Few-Shot Examples** (2–4 edge-case examples showing behavior rather than describing it), and **Escape Hatch** (exact response when unsure or blocked).
- **How Engineers Actually Use It:** Engineers keep system prompts concise, positive ("do X" alongside clear "never do Y" boundaries), and place high-priority rules at the very top and bottom while validating outputs in code afterward.
- **Common Failure Modes:** Writing a giant wall of vague adjectives (*"Be smart, thorough, creative, accurate, and fast"*) with no concrete examples and no escape hatch when information is missing.
- **Plain-English Prompt Hook:** *"Organize the system prompt into clear blocks: the exact job, strict boundaries, 2–3 real edge-case examples, the output format, and what to say when information is missing."*

### 3. Context-Rot Hygiene (Compaction, Isolation & Retrieval Discipline)
- **Core Mechanism:** As a conversation or agent trace grows with raw tool dumps, old errors, and unrelated files, signal-to-noise collapses (**context rot**): attention scatters, latency and cost spike, and the model starts contradicting earlier rules or repeating stale bugs.
- **How Engineers Actually Use It:** Engineers keep the main thread clean by **isolating** noisy searches in subagents (returning only a crisp summary), **compacting** finished steps into key decisions/diffs, and **loading on demand** via small index files instead of preloading entire knowledge bases.
- **Common Failure Modes:** Pasting full 2,000-line log files or 15 unrelated docs into one session, then wondering why the model forgets basic formatting rules from turn 1.
- **Plain-English Prompt Hook:** *"Keep our working context lean: read only the exact index and target file needed for this step, summarize bulky tool outputs, and clear out finished detour threads."*

### 4. Hybrid RAG + Cross-Encoder Reranking
- **Core Mechanism:** **Dense vector search** finds conceptually related passages (e.g., *"cancel plan"* matching *"terminate subscription"*), while **BM25/FTS5 keyword search** finds exact IDs, acronyms, and names (`ERR_409`, `OAuth2`). Merging both candidate lists (e.g., via Reciprocal Rank Fusion) and scoring the top 30–50 pairs through a **cross-encoder reranker** (which reads query + passage together) delivers high precision in the top 5–8 chunks.
- **How Engineers Actually Use It:** Engineers tune retrieval separately from generation: first measure *Did the right answer appear in the top 5 chunks?* (**Recall@5**), and only then tune how the LLM writes the final reply.
- **Common Failure Modes:** Skipping keyword search or reranking, sending top-25 mediocre chunks straight into the LLM, and blaming the LLM for hallucinating when retrieval never fetched the right paragraph.
- **Plain-English Prompt Hook:** *"Combine keyword search and meaning search, rerank the top candidates down to the best 5 chunks, and check retrieval accuracy separately before tweaking the answer prompt."*

### 5. MCP & Tool Schema Design
- **Core Mechanism:** Models decide which tool to call and what arguments to pass purely by reading each tool's **name, description, and JSON schema**. Model Context Protocol (MCP) standardizes exposing tools, resources, and prompts across apps, meaning tool documentation acts directly as prompt engineering.
- **How Engineers Actually Use It:** Engineers write crystal-clear, mutually exclusive tool descriptions (explaining *when to use* vs *when NOT to use*), keep parameter counts small with enums/defaults, and return short, actionable error messages telling the model how to fix bad inputs.
- **Common Failure Modes:** Exposing 50 overlapping tools with vague parameter names like `data: object` or `mode: string`, causing the model to guess parameters or burn thousands of tokens picking between nearly identical tools.
- **Plain-English Prompt Hook:** *"Give every tool a clear purpose, tight typed inputs (with enums where possible), and helpful error messages so the AI knows right away how to recover if a call fails."*

### 6. Agent Loops, State Locks & Circuit Breakers
- **Core Mechanism:** An autonomous agent runs a loop (`Observe -> Plan -> Call Tool -> Check Result`) until a stop condition fires. **State locks** enforce ordered phases (e.g., cannot deploy before tests pass), and **circuit breakers** halt execution automatically after $N$ steps, $M$ consecutive identical failures, or a dollar/token cap.
- **How Engineers Actually Use It:** Engineers wrap agent loops in deterministic state machines whenever order matters, cap total iterations, detect repeated identical tool calls (stuck-loop detection), and ask a human before crossing high-risk boundaries.
- **Common Failure Modes:** Letting an agent retry the exact same broken command 20 times in a row or spend $40 of API credits spinning on an unsolvable permissions error.
- **Plain-English Prompt Hook:** *"Put strict step limits, duplicate-error breakers, and explicit approval checkpoints around the agent loop so it stops cleanly and asks for help instead of spinning."*

### 7. Memory Types (Working, Episodic, Semantic, Procedural)
- **Core Mechanism:** Useful AI systems separate four distinct memories: **Working Memory** (the active context window right now), **Episodic Memory** (logs of past sessions, bugs, and attempts), **Semantic Memory** (verified facts, user preferences, project rules), and **Procedural Memory** (reusable skills, checklists, and tool recipes).
- **How Engineers Actually Use It:** Engineers keep Semantic and Procedural rules in compact, structured markdown/JSON files loaded only when relevant, store Episodic history in searchable logs outside the live prompt, and avoid dumping raw chat transcripts into permanent memory.
- **Common Failure Modes:** Appending every user chat verbatim into a growing "memory prompt" until contradictions pile up (old discarded preferences overriding new ones).
- **Plain-English Prompt Hook:** *"Separate active task context from long-term facts, past mistake logs, and reusable step-by-step skills—and give newer confirmed decisions priority over old notes."*

### 8. LLM Evals (Golden Sets, LLM-as-a-Judge & Regression Gates)
- **Core Mechanism:** Because LLM outputs vary slightly across runs and model updates, engineers maintain a **golden dataset** of real inputs + edge cases, run automated **code assertions** (JSON validity, forbidden strings, tool calls) alongside calibrated **LLM-as-a-Judge** rubrics (with A/B order swapping), and block releases if scores drop below threshold.
- **How Engineers Actually Use It:** Every real user bug turns into a permanent eval test case; engineers track pass rates on small focused sets (30–100 cases) before changing prompts, models, or chunk sizes.
- **Common Failure Modes:** Testing a prompt change on 2 happy-path examples by eye, shipping it, and breaking 20% of messy edge-case users silently.
- **Plain-English Prompt Hook:** *"Build a repeatable test set from real user edge cases (with both code checks and simple pass/fail rubrics) so every prompt or model change is measured before release."*
