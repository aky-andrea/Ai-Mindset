# Prompt Structures — Niches 11 to 20 (Remaining Software & CS)

> **How to use this file:** Copy the **Custom Prompt Structure** for your software engineering task and fill in the brackets in plain English. Each structure enforces production guardrails from `/cs-ai-concepts/`.

---

## 11. Frontend UI/UX & Accessibility Engineer
**Goal:** Build fast, accessible, responsive user interfaces with clean component boundaries, keyboard navigation, and zero layout thrashing.

### Custom Prompt Structure
```text
[User Action & Screen States]
List the main user flow plus all 4 edge states: loading, empty, partial/error, and success.

[Component & Styling Rules]
Name the UI stack (React, TypeScript, CSS/tokens), tap-target minimums (48px), and keyboard/screen-reader needs.

[Performance Guardrails]
Mention what must stay smooth (no blocking main-thread loops, virtualized long lists, optimistic updates with rollback).

[Acyclic Separation]
Keep UI presentation components dumb and separate from API calls or state management.

[Verification Check]
Ask for keyboard-only test steps and visual edge cases to inspect.
```

### Complete Sample Prompt
> Hi! I'm building a searchable command-palette modal in React and TypeScript where users can jump to recent docs or run quick actions.
>
> Please design the component cleanly in plain, modular code with all four real-world states covered: loading skeleton, empty "no matches yet" state, API failure with a retry button, and keyboard-selectable results.
>
> Important usability details: every clickable row needs at least a 48px touch target, full ArrowUp/ArrowDown/Enter/Escape keyboard support, clear `:focus-visible` outlines, and proper ARIA roles so screen readers announce the active item. Also keep the search filtering debounced and keep network fetching in a separate hook instead of mixing API logic inside the button UI.
>
> Please show me the component structure, the custom hook boundary, and a 4-step keyboard test checklist I can run right after saving.

---

## 12. Legacy Code Refactoring & Migration Specialist
**Goal:** Modernize messy, tightly coupled legacy code in small, reversible steps without breaking live behavior users already depend on.

### Custom Prompt Structure
```text
[Current Pain & Target State]
Describe what the old code does today, why it hurts to change, and what clean boundary you want instead.

[Characterization Tests First]
Ask for tests that lock down existing behavior (including weird quirks) BEFORE touching production logic.

[Strangler-Fig Migration Plan]
Break the rewrite into small, safe steps where old and new paths can swap cleanly via an adapter or feature flag.

[Scope Freeze]
State explicitly what must NOT be touched during this refactor (unrelated formatting, dead modules outside scope).

[Rollback Plan]
Specify how to revert safely if a subtle production difference shows up.
```

### Complete Sample Prompt
> Hey! We have a 900-line legacy `billingCalculator.js` file that mixes tax rules, discount math, and direct database queries all in one giant function. Every time we change a coupon rule, something unrelated breaks.
>
> I want to split this safely into clean, pure calculation functions separate from database reads, without doing a risky "big bang rewrite."
>
> Could you give me a calm step-by-step refactoring plan that starts by writing characterization tests around the current quirks (even the ugly ones), extracts one pure discount module behind a tiny adapter, and leaves unrelated files untouched? Also include a simple feature-flag switch so we can compare old vs. new totals in logs before cutting over 100%.

---

## 13. DevOps & CI/CD Pipeline Engineer
**Goal:** Ship code automatically from commit to production with fast feedback loops, reproducible builds, secret hygiene, and safe rollbacks.

### Custom Prompt Structure
```text
[Stack & Deployment Target]
Name the repo type, CI runner (GitHub Actions, GitLab, etc.), build artifacts, and hosting environment.

[Pipeline Stages & Speed]
Order fast checks first (lint, typecheck, unit tests) before slow steps (Docker build, integration tests, deploy).

[Secret & Permission Hygiene]
Enforce least-privilege tokens (OIDC over long-lived keys) and ensure no secrets leak into build logs or container layers.

[Deployment Safety]
Specify health checks, canary/blue-green rollout, and automatic rollback if error rates spike.

[Cache Strategy]
Ask how to cache dependencies safely without serving stale artifacts across lockfile changes.
```

### Complete Sample Prompt
> Hi! Our GitHub Actions deploy pipeline currently takes 22 minutes per push and uses a shared static cloud admin key stored in repo secrets—which scares me.
>
> We run a TypeScript web app + Node API deployed as Docker containers. Could you design a cleaner, safer pipeline in plain steps and example YAML?
>
> Please make sure:
> 1. Fast checks (oxlint, `tsc --noEmit`, unit tests) run in parallel first and fail fast under 2 minutes before any Docker build starts.
> 2. Dependencies and Docker layers cache properly using lockfile hashes, and no `.env` or secret token ever gets baked into a container layer.
> 3. Deployment switches to short-lived OIDC credentials, checks `/healthz` after starting, and rolls back automatically if the new container fails readiness within 60 seconds.

---

## 14. Application Security & Threat Modeling Engineer
**Goal:** Spot realistic attack paths early (AuthZ gaps, injection, SSRF, secret leaks) and fix them at the architecture layer instead of relying on surface patches.

### Custom Prompt Structure
```text
[System Assets & Entry Points]
List what must stay protected (user PII, billing, admin actions, API keys) and every place untrusted input enters.

[Trust Boundaries]
Mark where data crosses from public internet -> app server -> internal database/AI tools.

[Top Threat Categories]
Check specifically for AuthN vs. AuthZ (IDOR), injection (SQL/prompt/XSS), SSRF on user-supplied URLs, and abuse/rate limits.

[Server-Side Controls]
Demand deterministic checks in backend code—never trust client flags or prompt instructions as security boundaries.

[Verification Tests]
Ask for concrete negative security tests (e.g., User A trying to read User B's record).
```

### Complete Sample Prompt
> Hey! We're adding a "Import from URL" feature to our SaaS workspace where any team member can paste a public link and our backend fetches the webpage, summarizes it with an LLM, and saves it to their team folder.
>
> Before we ship this, could you walk me through a practical threat model in plain English? I'm worried about three things: someone pasting an internal IP like `169.254.169.254` (SSRF), sneaky text on a scraped webpage hijacking the AI summary (indirect prompt injection), and a user guessing another team's folder ID (IDOR).
>
> Please give me the exact server-side protections needed for each risk—without relying on "polite prompt rules"—plus 3 negative test cases we should add to our test suite to prove those attacks are blocked.

---

## 15. Test-Driven Development (TDD) & QA Automation Engineer
**Goal:** Catch bugs before code is written by turning acceptance criteria into crisp failing tests, minimal passing code, and edge-case coverage without brittle mocks.

### Custom Prompt Structure
```text
[Behavior Specification]
Describe the exact input -> expected outcome rule in plain language, including boundary values (0, empty, max, invalid).

[Test Pyramid Fit]
Specify whether this needs fast pure unit tests, real DB integration tests, or a thin end-to-end smoke check.

[Anti-Mocking Rule]
Test real contracts and data flows where cheap (in-memory DB/temp dir), mocking only flaky external third-party APIs.

[Red-Green-Refactor Loop]
Ask for the failing test cases first (RED), verify why they fail, then write the smallest code to pass (GREEN).

[Regression Shield]
Include concurrency, duplicate input, and timezone/encoding edge cases where relevant.
```

### Complete Sample Prompt
> Hi! I need to build a coupon-code validator (`applyCoupon(cartTotalCents, code, now)`) that supports percentage discounts, fixed dollar discounts, expiration dates, and a per-user usage limit.
>
> Instead of writing the implementation first and guessing tests afterward, let's follow strict TDD together. Please start by writing a clean suite of unit tests covering happy paths AND tricky edge cases: expired by 1 second, $15 fixed coupon on a $10 cart (never negative total!), integer cent rounding without floating-point bugs, case-insensitive codes, and unknown codes.
>
> Give me just the failing test file first plus instructions on what each test proves, and wait for me to run it before we write the implementation.

---

## 16. Technical Architecture RFC Author
**Goal:** Align an engineering team around a clear, reversible technical decision by exposing tradeoffs, alternatives rejected, and failure modes before anyone writes code.

### Custom Prompt Structure
```text
[Problem & Context]
Explain the pain today in 3 sentences with concrete metrics (latency, cost, error rate, dev hours wasted).

[Non-Goals & Constraints]
State clearly what this proposal will NOT solve and hard limits (team size, budget, compliance, zero downtime).

[Proposed Design + 2 Alternatives]
Present the recommended architecture alongside two honest alternatives and explain why each alternative was rejected.

[Failure Modes & Migration Path]
List what happens when each new dependency goes down, plus how we migrate incrementally and roll back.

[Open Questions for Reviewers]
End with 3 sharp decisions the team needs to approve before implementation starts.
```

### Complete Sample Prompt
> Hello! Our team keeps arguing in Slack about whether to move our background PDF-processing jobs from simple Postgres polling to Redis + BullMQ, or straight to AWS SQS. Right now we run ~8,000 jobs/day, and occasionally two workers grab the same job during spikes.
>
> Could you help me turn this into a crisp, 1-page Architecture RFC that gets the team to a clear decision in one meeting?
>
> Please include: our real current bottleneck, explicit non-goals (we aren't rebuilding the whole billing system), a clean side-by-side comparison of Postgres `SKIP LOCKED` vs. Redis BullMQ vs. SQS on cost/ops burden/failure modes, a recommendation tailored to a 4-person startup, and 3 direct approval questions at the bottom for the team to vote on.

---

## 17. Systems Performance & Memory Profiling Engineer
**Goal:** Find the true CPU, memory, lock, or I/O bottleneck using measurements instead of guessing, and cut p99 latency or RAM bloat cleanly.

### Custom Prompt Structure
```text
[Measured Symptom]
Share exact numbers: p50/p95/p99 latency, RSS memory growth over time, CPU %, or DB query duration—never "it feels slow."

[Workload & Environment]
Describe hardware specs, runtime (Node/Python/Go/Rust), concurrency level, and payload sizes.

[Hypothesis Ranking]
Ask for the top 3 likely bottlenecks (e.g., O(N^2) loop, event-loop block, cache misses, memory leak) and which profiler/tool proves each one.

[Before/After Benchmark]
Require a repeatable local benchmark command to prove improvement before changing production code.

[Tradeoff Check]
Verify any speedup doesn't silently break correctness or blow up RAM.
```

### Complete Sample Prompt
> Hey! Our Node.js CSV export endpoint starts fast right after deploy (~180ms), but after 2 hours of handling 50,000-row exports, container RAM climbs steadily from 300 MB to 3.8 GB and gets killed by Linux OOM (`exit 137`), even when traffic drops to zero.
>
> Please guide me through diagnosing and fixing this like a calm systems engineer:
> 1. What are the 3 most likely causes of retained memory growth in a Node export service (for example, buffering full strings in closures, holding global caches, or unclosed streams)?
> 2. How do I take and compare two heap snapshots safely in staging to spot the exact leaking objects?
> 3. Show me how to rewrite the exporter using backpressure-aware streaming so memory stays flat around 150 MB no matter how big the CSV gets, plus a quick load test to verify RSS stays flat over 100 runs.

---

## 18. Local AI & Edge Hardware Deployment Engineer
**Goal:** Run open-weight LLMs, embeddings, and speech models privately on local GPUs, Apple Silicon, or edge boxes within tight VRAM, thermal, and speed budgets.

### Custom Prompt Structure
```text
[Exact Hardware Budget]
Specify GPU model + VRAM (or Apple Silicon unified RAM), system RAM, CPU cores, and whether internet is disabled (air-gapped).

[Target Workload & Context Size]
State required concurrent users, typical prompt length (including KV-cache!), and acceptable tokens/second.

[Model & Quantization Selection]
Balance dense vs. MoE active parameters and pick the safest quantization tier (FP8, Q4_K_M, Q5_K_M, AWQ) without breaking syntax.

[Runtime & Engine Choice]
Pick the right server (llama.cpp, vLLM, Ollama, MLX) and set context cap, flash attention, and KV-cache settings explicitly.

[Smoke Benchmark]
Verify cold start time, peak VRAM under max context, and output sanity on 5 real prompts.
```

### Complete Sample Prompt
> Hi! I want to run a completely private local coding and document-summary assistant on a single workstation with an RTX 4090 (24 GB VRAM) and 64 GB system RAM, serving up to 2 users at a time with a 16k context window.
>
> Can you help me size and configure this accurately without guessing? Please tell me:
> 1. The realistic parameter ceiling and quantization format (like Q4_K_M or AWQ) that leaves enough VRAM room for a 16k KV-cache without spilling onto slow system RAM.
> 2. Whether `llama.cpp`, `vLLM`, or `Ollama` fits this 1–2 user setup best and the exact flags to turn on Flash Attention and cap context safely.
> 3. A quick 3-step benchmark script I can run to measure tokens/sec, peak VRAM usage, and verify JSON formatting didn't break under quantization.

---

## 19. Open-Source / Competitor Tech Teardown Analyst
**Goal:** Reverse-engineer how a real software product or open-source repo achieves its speed, UX, or reliability so you can adapt the core insight cleanly.

### Custom Prompt Structure
```text
[Target Product or Repo]
Name what you're studying and which specific capability impresses you (instant search, offline sync, sub-100ms UI, low token bill).

[4-Layer Teardown]
Break it down across: Data Storage/Indexing, Network/Sync Protocol, Compute/AI Layer, and Client Rendering Trick.

[Where They Cut Corners]
Identify what tradeoffs or hidden assumptions make their trick work (e.g., desktop-only RAM budget, eventual consistency).

[Minimal Buildable Equivalent]
Ask for the smallest 20% version you can build in one weekend to get 80% of the benefit.

[Clean Adaptation Warning]
Ensure lessons focus on architectural patterns, never copying proprietary assets or code verbatim.
```

### Complete Sample Prompt
> Hey! I'm amazed at how tools like Linear or Raycast feel instantaneous even when searching thousands of items, while my web app feels sluggish waiting on API round trips for every keystroke.
>
> Could you do a plain-English technical teardown of how local-first / instant-feeling apps achieve that sub-16ms search feel?
>
> Break it down into the 4 layers (local storage/indexing, background sync, conflict handling, and UI rendering), explain what tradeoffs they accept (like client memory usage or stale offline edits), and show me the simplest weekend-sized architecture I can build in React + IndexedDB to get that same snappy search experience for up to 10,000 user records.

---

## 20. Meta-Prompting & AI Workflow Architect
**Goal:** Turn messy, repetitive manual prompting into reusable, modular prompt templates, evals, and context-loading rules that work reliably for beginners.

### Custom Prompt Structure
```text
[Repeated Manual Task]
Describe the messy back-and-forth you currently do manually with an AI (what takes 6 follow-up messages to fix every time).

[Input Variables vs. Fixed Rules]
Separate the static Style/Guardrail rules from the small dynamic inputs the user supplies each run.

[Elicitation vs. Execution Split]
Decide whether the workflow needs a quick 3-question "Interview Me" step before generating, or goes straight to structured output.

[Context-Rot Guard]
Ensure the meta-prompt loads only the 1–2 relevant reference files rather than dumping huge instructions.

[Test Drive on 2 Inputs]
Ask to test the finished prompt template on one easy input and one messy beginner input.
```

### Complete Sample Prompt
> Hi! Whenever I try to ask an AI to turn a rough startup or coding idea into a spec, I end up typing five messy follow-ups like "Wait, don't use complex enterprise tools," "Explain it simply," and "Tell me what could go wrong first."
>
> Could you build me one clean, reusable master prompt template (following a short BOSS Brief + 4-question Interview step) that takes my messy 2-sentence brain dump and outputs a simple, kind, non-generic technical blueprint?
>
> Make sure the template automatically bans vague buzzwords, forces plain English, asks clarifying questions only when something major is missing, and then walk me through testing it on one rough idea right now so I can see how it behaves.
