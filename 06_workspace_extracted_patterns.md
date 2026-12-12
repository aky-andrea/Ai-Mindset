# 06 — Workspace-Extracted Prompting & Agent Patterns

> **Scope:** Battle-tested collaboration patterns distilled from real AI engineering workflows. Load this file when turning fuzzy ideas into crisp specs, orchestrating multi-step tasks, or keeping AI outputs consistent across sessions.

---

### 1. The BOSS Brief Framework (Background, Objective, Scope, Success Criteria)
- **Core Mechanism:** Fuzzy prompts produce fuzzy guesses because the AI fills missing decisions silently. A **BOSS Brief** forces four crisp inputs before work begins: **Background** (current state and tech/context), **Objective** (the exact user outcome), **Scope & Constraints** (what is in, what is explicitly out, budget/stack limits), and **Success Criteria** (how you will verify it actually worked).
- **How Engineers Actually Use It:** Whenever a task spans more than one quick edit, engineers write a 6–10 line BOSS Brief first—turning vague wishes (*"make a dashboard"*) into an actionable contract with clear boundaries and verification checks.
- **Common Failure Modes:** Skipping Scope and Success Criteria, causing the AI to over-engineer unwanted features while missing the one verification check that actually mattered.
- **Plain-English Prompt Hook:** *"Help me turn my rough idea into a quick BOSS Brief (Background, Objective, Scope/Limits, and Success Criteria) before writing any code or content."*

### 2. The "Interview Me" Elicitation Loop
- **Core Mechanism:** Beginners often don't know which technical details an AI needs in order to avoid generic assumptions. Instead of asking the AI to build immediately, you ask it to **interview you in 3–5 sharp questions** (with sensible defaults offered) to uncover missing tradeoffs before generating the real output.
- **How Engineers Actually Use It:** Engineers trigger a fast elicitation pass for ambiguous specs, architecture choices, or product ideas—asking the AI to expose hidden forks (scale, budget, latency, audience, edge cases) one short round at a time.
- **Common Failure Modes:** Letting the AI ask 25 overwhelming questions at once, OR letting it silently guess 10 architectural choices and dump 500 lines of unusable code.
- **Plain-English Prompt Hook:** *"Before building this, ask me the 4–5 most important questions where my answer would change the design, and suggest your recommended default for each."*

### 3. State-Locked Approval Pipelines
- **Core Mechanism:** High-stakes multi-step work breaks when an AI jumps straight from idea to finished execution without pausing at critical checkpoints. A **state-locked pipeline** enforces explicit stages—e.g., `1. Spec -> [User Approves] -> 2. Failing Test -> [Verify Red] -> 3. Minimal Implementation -> [Verify Green] -> 4. Review`—where stage $N+1$ cannot run until stage $N$ clears its gate.
- **How Engineers Actually Use It:** Engineers lock risky phases (database migrations, large refactors, architecture plans, external publishes) behind short human checkpoints so mistakes get caught when they cost 3 lines of text, not 20 modified files.
- **Common Failure Modes:** Giving an AI a giant 5-stage prompt and telling it *"go do everything automatically,"* leading to compounding errors from step 1 ruining steps 2 through 5.
- **Plain-English Prompt Hook:** *"Work in strict checkpoints: finish Step 1, show me the short plan or check result, and wait for my 'proceed' before starting Step 2."*

### 4. Style Bible vs. Content Bible Separation
- **Core Mechanism:** When generating writing, UI, or code consistently over many files, mixing **what to say** (facts, specs, domain data = **Content Bible**) with **how it should look/sound** (tone, banned words, formatting schema, design tokens = **Style Bible**) creates bloated, messy prompts where style drifts as facts change.
- **How Engineers Actually Use It:** Engineers maintain one small reusable **Style Bible** (voice rules, schema layout, anti-slop ban list) and swap only the **Content Bible** per task—keeping tone and structure identical across 10, 50, or 100 outputs.
- **Common Failure Modes:** Re-explaining tone rules differently in every prompt, causing file #1 to sound crisp and file #15 to drift back into stiff, wordy boilerplate.
- **Plain-English Prompt Hook:** *"Follow these two separate guides: keep the facts strictly from the Content notes, and apply the exact tone, schema, and banned-word rules from the Style guide."*

### 5. The Errand Test (Thinking vs. Waiting Agents & Tool Boundaries)
- **Core Mechanism:** Just like delegating errands to teammates, delegate work only when the boundary is crisp: **read-only research/surveys** can run safely in isolated background contexts, while **write/code tasks** need clear file ownership, explicit verification commands, and zero shared-file collisions. Never spawn five workers to edit the same file or explore one tiny 2-line question.
- **How Engineers Actually Use It:** Engineers run quick lookups directly in the main thread, dispatch scoped subagents for genuinely independent multi-file research or parallel non-overlapping tracks, and wait reactively instead of polling in loops.
- **Common Failure Modes:** Over-delegating simple tasks (paying huge coordination overhead for tiny wins) or letting parallel workers edit overlapping files without clear boundaries.
- **Plain-English Prompt Hook:** *"Keep small lookups direct; if we split big work into parallel helpers, give each one non-overlapping files, a strict schema, and a clear done check."*

### 6. Context Desk-Space Hygiene
- **Core Mechanism:** Treat the AI's context window like a small physical workbench, not an infinite warehouse. Every file, rule, or log left open on the desk competes for attention with the current task. Clean desks produce sharper reasoning, fewer forgotten rules, and lower cost.
- **How Engineers Actually Use It:** Engineers keep modular index files (`INDEX.md`), split huge libraries into focused topic files, check search/graph results before reading full files, read only relevant line ranges, and start fresh sessions cleanly between unrelated tasks.
- **Common Failure Modes:** Treating a single 200-turn chat thread as a permanent workspace for five different projects until instructions from three days ago pollute today's output.
- **Plain-English Prompt Hook:** *"Load only the index and the 1–2 specific files needed right now—keep unrelated topics out of this prompt so your attention stays sharp on the exact task."*
