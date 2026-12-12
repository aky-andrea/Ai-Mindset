# AI Mindset — Modular Knowledge & Prompting Index

> **Context-Rot Rule:** Always read this index first, then load **only the 1–2 files** needed for the current task. Never preload all folders into one prompt.

---

## 1. CS & AI Concepts (`/cs-ai-concepts`) — 6 Files, 46 Concepts
*Enforced schema: `Core Mechanism -> How Engineers Actually Use It -> Common Failure Modes -> Plain-English Prompt Hook`*

- **[01_cs_core_systems.md](cs-ai-concepts/01_cs_core_systems.md)** — **9 concepts**: OS/syscalls, processes vs. threads, virtual memory/OOM, CPU cache locality, locks/deadlocks, async event loops, TCP/UDP/TLS/HTTP3, compilers/AST, data structures — Load when: debugging freezes, race conditions, memory crashes, or slow low-level code
- **[02_distributed_systems_data.md](cs-ai-concepts/02_distributed_systems_data.md)** — **8 concepts**: CAP/PACELC, ACID/isolation, Raft/fencing locks, B-Tree/LSM/FTS5/HNSW, caching/stampedes, queues/backpressure/DLQ, idempotency/backoff, sharding — Load when: designing databases, caches, queues, retries, or distributed state
- **[03_deep_ai_ml_internals.md](cs-ai-concepts/03_deep_ai_ml_internals.md)** — **8 concepts**: tokenization/BPE, embeddings, self-attention/Lost-in-the-Middle, KV-cache/prefix caching, MoE RAM vs. speed math, sampling/constrained decoding, SFT/RLHF/DPO/GRPO, quantization/LoRA — Load when: sizing GPUs, tuning prompts for long context, or planning fine-tuning
- **[04_ai_engineer_prompt_context_architectures.md](cs-ai-concepts/04_ai_engineer_prompt_context_architectures.md)** — **8 concepts**: 5-layer AI stack, system prompt anatomy, context-rot hygiene, Hybrid RAG + reranking, MCP/tool schemas, agent loops/circuit breakers, memory types, LLM evals — Load when: building RAG pipelines, AI agents, tool schemas, or evals
- **[05_architecture_security_debugging.md](cs-ai-concepts/05_architecture_security_debugging.md)** — **7 concepts**: acyclic modular architecture, REST/GraphQL/gRPC/webhooks, AuthN vs. AuthZ/IDOR, prompt injection defense, rate limiting, structured observability, root-cause debugging — Load when: securing APIs, stopping prompt injection, or tracing production bugs
- **[06_workspace_extracted_patterns.md](cs-ai-concepts/06_workspace_extracted_patterns.md)** — **6 concepts**: BOSS Brief, "Interview Me" elicitation loop, state-locked approval pipelines, Style Bible vs. Content Bible, Errand Test, context desk-space hygiene — Load when: turning rough ideas into specs or running multi-step AI workflows

---

## 2. Prompt Structures (`/prompt-structures`) — 7 Files, 70 Niches (70 Sample Prompts)
*Enforced schema: `Goal` · `Custom Prompt Structure` · `Complete Sample Prompt` (plain English)*

- **[niches-01-to-10.md](prompt-structures/niches-01-to-10.md)** — **10 niches (01–10)**: Core AI, LLM Systems & Backend Engineering (LLM Apps, RAG, Agents, Evals, MLOps/Inference, Fine-Tuning, Distributed Systems, Databases, Data Pipelines, Production Debugging) — Load when: prompting for LLM apps, RAG, agents, evals, or backend infra
- **[niches-11-to-20.md](prompt-structures/niches-11-to-20.md)** — **10 niches (11–20)**: Remaining Software & CS (Frontend UI/UX, Legacy Refactoring, DevOps/CI-CD, AppSec/Threat Modeling, TDD, Architecture RFCs, Profiling, Local AI Hardware, Tech Teardowns, Meta-Prompting) — Load when: prompting for frontend, DevOps, security, TDD, RFCs, or local AI
- **[niches-21-to-30.md](prompt-structures/niches-21-to-30.md)** — **10 niches (21–30)**: Product, Business & Startup (PRDs, Idea Validation/Wedge, Pricing/Unit Economics, Pitch Decks, B2B Cold Outreach, Mom-Test Interviews, SOPs, Financial Modeling, GTM Launches, Churn/Review Rescue) — Load when: writing PRDs, validating startup ideas, pricing, pitches, or GTM plans
- **[niches-31-to-40.md](prompt-structures/niches-31-to-40.md)** — **10 niches (31–40)**: Content, Media & Creative (Documentaries, Short-Form Hooks, Thumbnails/Titles, Newsletters, Podcasts, Storyboarding, Fiction Worldbuilding, Brand Voice Bibles, Founder Ghostwriting, Game Loops) — Load when: writing scripts, newsletters, podcasts, worldbuilding, brand voice, or game loops
- **[niches-41-to-50.md](prompt-structures/niches-41-to-50.md)** — **10 niches (41–50)**: Marketing, Growth & E-Commerce (Landing Pages, Paid Ads, Technical SEO, Email Lifecycle, E-Commerce Listings, Community Launches, Sponsorships, CRO Audits, Local Lead Gen, Referral Loops) — Load when: writing landing pages, ads, SEO guides, onboarding emails, or CRO
- **[niches-51-to-60.md](prompt-structures/niches-51-to-60.md)** — **10 niches (51–60)**: Education, Career & Personal (First-Principles Tutoring, Active Recall Quizzes, Project Courses, Technical Resumes, Mock Interviews, Language Roleplay, Habit Systems, Pre-Mortems, Book Distillation, Research Papers) — Load when: studying hard topics, prepping interviews, resumes, habits, or reading papers
- **[niches-61-to-70.md](prompt-structures/niches-61-to-70.md)** — **10 niches (61–70)**: Specialized Professions (Contract Review, Real Estate Underwriting, Inventory/Supply Chain, HR Scorecards, Patient Care Guides, Interior Layout Briefs, Live Event Run-of-Show, Personal Finance/Debt, Compliance Simplification, Grant Proposals) — Load when: reviewing contracts, real estate math, hiring rubrics, finance, or grants

---

## 3. Idea Vault (`/idea-vault`) — 5 Files, 160 Ideas (32 per File)
*Enforced schema: `The Delusional Premise` · `The Hidden Wedge (How It Actually Works)`*

- **[01_unhinged_ai_agents_and_dev_tools.md](idea-vault/01_unhinged_ai_agents_and_dev_tools.md)** — **32 ideas**: AI agents, dev tools, CI guards, debuggers, and local-model utilities — Load when: brainstorming bold developer tools, coding agents, or CI/debugging utilities
- **[02_consumer_social_and_internet_culture.md](idea-vault/02_consumer_social_and_internet_culture.md)** — **32 ideas**: Consumer apps, social utilities, everyday life friction, and internet culture — Load when: brainstorming consumer apps, social utilities, or internet-culture products
- **[03_b2b_money_and_absurd_saas.md](idea-vault/03_b2b_money_and_absurd_saas.md)** — **32 ideas**: Niche B2B workflows, margin protection, ops automation, and revenue wedges — Load when: brainstorming niche B2B SaaS, ops automation, or revenue tools
- **[04_hardware_bio_and_real_world_moonshots.md](idea-vault/04_hardware_bio_and_real_world_moonshots.md)** — **32 ideas**: Sensors, robotics, climate, home hardware, health/bio, and physical-world systems — Load when: brainstorming sensors, home hardware, climate, bio, or physical-world ideas
- **[05_creator_economy_media_and_weird_niches.md](idea-vault/05_creator_economy_media_and_weird_niches.md)** — **32 ideas**: Creators, media tooling, learning sandboxes, music/audio, and hyper-weird niches — Load when: brainstorming creator tools, media formats, learning sandboxes, or weird niches

---

## 4. Root Repo & Governance Files
- **[AGENTS.md](AGENTS.md)** — T3 Code & agent operating manual (boundaries, routing, verification checklist)
- **[README.md](README.md)** — Project overview, bugs fixed, badges, and quick-start
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — Schemas, anti-slop rules, and PR guidelines
- **[LICENSE](LICENSE)** — MIT License (`Copyright (c) 2026 Anirudh Kumar Yadav`)
- **[.gitignore](.gitignore)** — OS, IDE, env, and cache ignores
- **[.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md)** — PR checklist
