# 01 — Unhinged AI Agents & Dev Tools (32 Ideas)

> **How to use this vault:** When a user wants wild, memorable AI/devtools concepts that sound slightly unhinged at first glance—but hide a razor-sharp, shippable engineering v1—pick from here and pair with `/cs-ai-concepts/` for implementation prompts.

---

### 1. Commit-Shame Pre-Push Bouncer
- **The Delusional Premise:** An AI gatekeeper inside `git push` that psychologically roasts your spaghetti diff and refuses to push until you defend your architecture in a live 60-second voice interrogation.
- **The Hidden Wedge (How It Actually Works):** A fast local pre-push CLI running AST complexity + diff heuristics (circular imports, missing tests, unhandled errors) that asks 2 targeted text questions in terminal before allowing `main` pushes.

### 2. Zero-UI Terminal Ghost Coworker
- **The Delusional Premise:** Fire every Slack notification and project tracker—an invisible daemon watches your git commits and silently opens PRs, updates tickets, and argues with CI flakes while you sleep.
- **The Hidden Wedge (How It Actually Works):** A webhook listener on CI failures that parses stack traces, runs `git bisect` automatically on flaky tests, and posts a single root-cause comment on the failing PR.

### 3. Legacy Codebase Archaeology Simulator
- **The Delusional Premise:** Turn a terrifying 10-year-old monolith into an interactive 3D dungeon crawler where every circular dependency is a locked door and dead functions are ghosts haunting the halls.
- **The Hidden Wedge (How It Actually Works):** An AST + `git log` churn analyzer that visualizes coupling hotspots (`high churn × high complexity`) as an explorable neighborhood map showing the exact 5% of files causing 80% of bugs.

### 4. Adversarial PR Devil's Advocate
- **The Delusional Premise:** A paranoid AI co-founder whose sole job is trying to bankrupt your startup by finding ways hackers, careless interns, or 100x traffic spikes will break every PR you write.
- **The Hidden Wedge (How It Actually Works):** A scoped GitHub Action that runs 4 deterministic checks per PR (missing AuthZ/IDOR filters, unbounded loops, missing API timeouts, unindexed queries) and posts minimal patch suggestions.

### 5. "Kill My Startup" Synthetic Chaos Monkey
- **The Delusional Premise:** Give an autonomous agent $50 of cloud credits and permission to simulate 1,000 angry, distracted, prompt-injecting users hammering your staging app until something explodes.
- **The Hidden Wedge (How It Actually Works):** A Playwright + fuzz-testing harness driven by an LLM persona list (double-clickers, emoji-spammers, expired-session tabs) that outputs reproducible bug scripts instead of vague reports.

### 6. Natural-Language Database Time Machine
- **The Delusional Premise:** Ask your database *"Who accidentally wiped user #402's workspace at 3:14 AM and what would have happened if we didn't deploy v2.9?"* and watch it rewind reality.
- **The Hidden Wedge (How It Actually Works):** A read-only Postgres WAL/audit-log reader paired with safe SQL synthesis that reconstructs row-level state diffs over time inside a disposable snapshot branch.

### 7. Self-Healing Regex Exorcist
- **The Delusional Premise:** Every time a fragile regex breaks on weird user input in production, a micro-agent hunts down every regex in your repo and replaces them with proper grammars while sending apologies.
- **The Hidden Wedge (How It Actually Works):** A static scanner that flags nested/backtracking regexes (ReDoS risks) and auto-generates tested parser functions or clear finite-state matchers with unit tests.

### 8. Token-Burn Tax Auditor
- **The Delusional Premise:** A browser + IDE plugin that flashes a real-time spinning taxi meter in bright red dollars every time your bloated system prompt or redundant agent loop wastes API cash.
- **The Hidden Wedge (How It Actually Works):** An OpenTelemetry LLM proxy that spots broken prefix caches (dynamic timestamps at prompt line 1), oversized unused tool schemas, and duplicate RAG chunks, showing exact monthly savings.

### 9. Passive-Aggressive Documentation Enforcer
- **The Delusional Premise:** Whenever an engineer changes function behavior without updating the README, the bot locks their Spotify and reads out stale docs aloud over headphones until they fix it.
- **The Hidden Wedge (How It Actually Works):** A CI diff checker mapping modified exported function signatures/env vars to Markdown doc references, opening a pre-written 4-line doc patch on the same PR.

### 10. Local-First Model Cage-Match Arena
- **The Delusional Premise:** Trap five quantized open-weight models inside an air-gapped Docker arena overnight and force them to battle over your real codebase bugs until only the fastest non-hallucinating survivor gets promoted.
- **The Hidden Wedge (How It Actually Works):** A local Ollama/llama.cpp batch runner that executes your 30 real repo prompts across 4-bit/8-bit models and outputs a single table of VRAM, TTFT, and JSON/test pass rate.

### 11. Vibe-Code Debt Collector
- **The Delusional Premise:** Built an app in one weekend using AI prompts and now it's an unmaintainable hairball? This bot confiscates your "New Feature" button until you pay back 20% technical debt.
- **The Hidden Wedge (How It Actually Works):** A repo health CLI scoring duplicate functions, 600-line monster files, and missing type checks, then generating small 30-minute surgical extraction tasks one module at a time.

### 12. Voice-Memo-to-Deployed-Micro-Tool
- **The Delusional Premise:** Mumble a half-asleep rant while walking your dog (*"I wish a script watched this folder and renamed tax PDFs"*) and wake up to a tested single-binary utility waiting in your tray.
- **The Hidden Wedge (How It Actually Works):** A Whisper + constrained-spec CLI generator that produces single-file Python/Go scripts with `--dry-run` defaults and a sandboxed test pass before touching real folders.

### 13. API Contract Lie Detector
- **The Delusional Premise:** An interceptor that sits between frontend and backend, catching the exact second a backend engineer silently renames a JSON field without telling anyone and publicly ringing a bell.
- **The Hidden Wedge (How It Actually Works):** A lightweight staging proxy logging live response payloads against TypeScript/OpenAPI schemas and failing CI with the exact mismatched field path.

### 14. Browser Extension That Turns Every SaaS Into a CLI
- **The Delusional Premise:** Hate clicking 14 bloated React menus to export one CSV? Rip the UI off any web app and control your entire workday from one Vim-keystroke command bar.
- **The Hidden Wedge (How It Actually Works):** A local Chrome extension that records your 5 most repeated network/DOM sequences once and exposes them as deterministic keyboard commands with confirmation previews.

### 15. Autonomous Bug Bounty Reproducer
- **The Delusional Premise:** Feed raw, half-coherent user bug emails (*"button vanished when I clicked back twice on Safari"*) and watch an agent replay thousands of browser paths until it hands you an exact failing Playwright test.
- **The Hidden Wedge (How It Actually Works):** A session-replay + console-log parser that turns user error timestamps into minimal deterministic Playwright reproduction scripts in CI.

### 16. Dead-Code Funeral Director
- **The Delusional Premise:** Hold dignified automated funerals for unused components, orphan feature flags, and zombie microservices—complete with eulogies quoting the engineer who wrote them in 2021.
- **The Hidden Wedge (How It Actually Works):** A combined static reachability + 30-day production trace analyzer that flags zero-hit routes/flags and opens safe deletion PRs in small batches.

### 17. Infinite Rubber-Duck Voice Debugger
- **The Delusional Premise:** An emotionally perceptive AI rubber duck sitting on your monitor that knows from your sighing cadence when you've been staring at a missing `await` for 40 minutes and intervenes gently.
- **The Hidden Wedge (How It Actually Works):** A local push-to-talk coding companion anchored strictly on your current git diff + terminal error output—giving 1-question diagnostic nudges instead of dumping 200 lines of code.

### 18. Schema-Migration Blast Simulator
- **The Delusional Premise:** Clone a ghostly mirror of production traffic shapes in RAM and detonate your `ALTER TABLE` migration inside it so you watch locks stall *before* taking down Friday checkout.
- **The Hidden Wedge (How It Actually Works):** A Postgres lock-analyzer script running against anonymized schema + table row stats that flags table-rewriting migrations and suggests `CONCURRENTLY` / two-step backfills.

### 19. Open-Source Maintainer Clones
- **The Delusional Premise:** Clone yourself into 10 tired-proof digital maintainers that politely reject vague "pls fix" issues, reproduce real bugs, and merge typo PRs before you finish breakfast.
- **The Hidden Wedge (How It Actually Works):** A GitHub App enforcing minimal issue reproduction templates, tagging duplicates via hybrid search, and running safe label/triage workflows without auto-merging unreviewed code.

### 20. Dependency Supply-Chain Paranoid Guard
- **The Delusional Premise:** Refuse to install any `npm` or `pip` package update until a sandboxed spy agency inspects every diff line for sneaky post-install scripts, crypto miners, or maintainer handoffs.
- **The Hidden Wedge (How It Actually Works):** A `package-lock` diff auditor flagging newly added install scripts, sudden maintainer changes, and outbound network calls in updated packages before `npm install` runs.

### 21. Prompt-to-Eval Time Inverter
- **The Delusional Premise:** Ban engineers from typing a single line of prompt wording until they've written 20 ugly failure cases—if they try to write the prompt first, the editor blurs the text box.
- **The Hidden Wedge (How It Actually Works):** An eval-first prompt workbench that forces defining JSON schema + 10 test rows + abstention cases first, then iterates prompts automatically against your golden pass rate.

### 22. Multi-Agent Courtroom for Code Reviews
- **The Delusional Premise:** Put every major architecture decision on trial with an AI Prosecutor (Security), Defense Attorney (Shipping Speed), and Skeptical Judge (Maintainability) arguing until a verdict prints.
- **The Hidden Wedge (How It Actually Works):** A structured RFC reviewer running 3 short single-purpose passes (Security, Complexity, Ops Cost) and summarizing only concrete disagreements into 5 review bullets.

### 23. Zero-Latency Local Codebase Telegraph
- **The Delusional Premise:** Stop pasting 15 files into chat—whisper half a symbol name and an invisible knowledge graph beams the exact 40 relevant lines across your repo into any AI tool instantly.
- **The Hidden Wedge (How It Actually Works):** A local tree-sitter AST + import graph indexer exposing a tiny MCP tool (`search_symbol`, `callers_of`) so agents read 80 lines instead of 8,000.

### 24. Sleep-Deprived Incident Commander Copilot
- **The Delusional Premise:** At 3 AM when alerts scream, this tool disables all complex menus, turns your screen calm amber, speaks slowly, and prevents you from running `DROP` or restarting the wrong database.
- **The Hidden Wedge (How It Actually Works):** A PagerDuty-triggered runbook assistant displaying only recent deploys, top error traces, rollback buttons, and read-only diagnostic commands with destructive-command confirmation locks.

### 25. "Why Does This Cost $4,000/Mo?" Cloud Detective
- **The Delusional Premise:** Turn loose an accountant AI armed with bolt cutters inside your AWS/GCP account to hunt down forgotten NAT gateways, zombie GPUs, and chatty cross-AZ traffic.
- **The Hidden Wedge (How It Actually Works):** A read-only cloud billing + idle-resource scanner ranking top 5 monthly waste items with exact CLI commands to downsize or schedule dev environments off-hours.

### 26. Auto-Translating Error Message Empathizer
- **The Delusional Premise:** Intercept ugly developer panic strings (`ECONNREFUSED 127.0.0.1:5432`) and rewrite them into calm, accurate human explanations tailored to whoever triggered them.
- **The Hidden Wedge (How It Actually Works):** A build-time error-catalog linter + runtime mapper pairing internal error codes with safe user-facing recovery steps while keeping raw stack traces strictly in private logs.

### 27. Deterministic AI Browser Macro Recorder
- **The Delusional Premise:** Teach an AI how to file annoying government or vendor portal forms *once* by watching you click, and freeze its brain into pure deterministic code so it never hallucinates clicking "Delete Account."
- **The Hidden Wedge (How It Actually Works):** An LLM-assisted Playwright script generator that uses AI only during initial recording/selector repair, then executes purely as cached deterministic DOM steps.

### 28. Micro-Benchmark Reality Check Bot
- **The Delusional Premise:** Whenever someone on X or Slack claims *"Rust/Bun/Redis made our endpoint 100x faster!"*, this bot spins up a fair benchmark container and exposes whether they just forgot an index.
- **The Hidden Wedge (How It Actually Works):** A reproducible `hyperfine` + `wrk` benchmark template comparing candidate implementations under identical CPU/RAM limits and reporting p95/p99 latency + memory.

### 29. Personal Context Compactor Proxy
- **The Delusional Premise:** An invisible middleman between you and every AI chat that ruthlessly trims fluff, extracts dead facts into a neat side notebook, and keeps your 300-turn project thread crisp forever.
- **The Hidden Wedge (How It Actually Works):** A lightweight local proxy enforcing sliding-window + structured state-summary compaction (`decisions.md`, `open_bugs.md`) whenever context crosses 50% capacity.

### 30. Hardware-Whisperer Quantization Tuner
- **The Delusional Premise:** Drop any huge model onto a scrappy gaming laptop and watch an optimizer dynamically shave precision layer-by-layer until it purrs at 45 tokens/sec without turning illiterate.
- **The Hidden Wedge (How It Actually Works):** An automated GGUF/AWQ quantization selector benchmarking memory footprint vs. domain eval pass rates across mixed-precision recipes for your exact GPU VRAM.

### 31. "Wait, Did We Already Build This?" Repo Memory
- **The Delusional Premise:** An aggressive anti-duplication sentinel that pops up mid-keystroke whenever a developer starts writing a new helper function that already exists under a slightly different name three folders away.
- **The Hidden Wedge (How It Actually Works):** An embedding + AST signature index of internal repo utilities queried from editor save hooks, surfacing existing shared helpers before duplicate code lands.

### 32. Solo Founder's 4-Person Synthetic Engineering Org
- **The Delusional Premise:** Boot a single terminal command and watch a Planner, Skeptic Tester, Minimal Coder, and Security Reviewer debate each feature in clean markdown artifacts before touching a single source file.
- **The Hidden Wedge (How It Actually Works):** A state-locked 4-step workflow script (`Spec -> Red Test -> Green Diff -> Security/Lint Gate`) where each stage passes compact artifacts rather than bloated shared chat histories.
