# AI Mindset

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![AGENTS.md](https://img.shields.io/badge/AGENTS.md-T3%20Code%20Ready-10b981.svg)](AGENTS.md)

**Turn rough ideas into sharp, plain-English prompts backed by real computer science and AI engineering guardrails.**

Most beginners know *what* they want to build, yet get stuck turning technical ideas into prompts that produce reliable software, workflows, or content instead of generic filler. **AI Mindset** solves this by pairing distilled production engineering concepts with 70 niche prompt structures and 160 practical-yet-ambitious build ideas—organized so AI coding agents load only the exact slice they need.

---

## Two Architectural Bugs Fixed by Design

1. **The "Raw Textbook Dump" Trap**
   - *Bug:* Dumping textbook definitions (like KV-cache or Raft consensus) still leaves an AI guessing how to phrase a practical prompt.
   - *Fix:* Every concept in `cs-ai-concepts/` follows a strict 4-part schema:
     `Core Mechanism -> How Engineers Actually Use It -> Common Failure Modes -> Plain-English Prompt Hook`.

2. **Context Rot**
   - *Bug:* Stuffing 70 niches and 160 ideas into one giant file bloats context windows, spikes cost, and degrades output quality.
   - *Fix:* Everything is split into small, topic-isolated files routed through [`INDEX.md`](INDEX.md), so you or your coding agent loads only 1–2 files per task.

---

## Folder Breakdown

| Folder | Contents | Schema Enforced |
| :--- | :--- | :--- |
| [`cs-ai-concepts/`](cs-ai-concepts/) | **6 files (46 concepts)** covering OS/core CS, distributed data, LLM internals, AI prompt/context stacks, security/debugging, and collaboration patterns | `Core Mechanism` · `How Engineers Actually Use It` · `Common Failure Modes` · `Plain-English Prompt Hook` |
| [`prompt-structures/`](prompt-structures/) | **7 files (70 niches)** spanning AI/CS engineering, product/startups, creative media, marketing/e-commerce, education/career, and specialized professions | `Goal` · `Custom Prompt Structure` · `Complete Sample Prompt` |
| [`idea-vault/`](idea-vault/) | **5 files (160 ideas, 32 per file)** across devtools, consumer social, B2B/money, hardware/moonshots, and creator niches | `The Delusional Premise` · `The Hidden Wedge (How It Actually Works)` |

Start from [`INDEX.md`](INDEX.md) to jump straight to the exact file you need.

---

## T3 Code & CLI Quick-Start

```bash
git clone https://github.com/<your-username>/ai-mindset.git
cd ai-mindset
```

1. **Point your agent or T3 Code workspace at this folder.**
   `AGENTS.md` is automatically read at the repo root (plain Markdown, zero frontmatter).
2. **Route through the index first:**
   > *"Read `INDEX.md`, load only the relevant `/cs-ai-concepts/` and `/prompt-structures/` files for building a reliable webhook queue, and write me a plain-English prompt."*
3. **Combine modules on demand:**
   - Pick **1 idea** from [`idea-vault/`](idea-vault/)
   - Pair it with **1–2 concept files** from [`cs-ai-concepts/`](cs-ai-concepts/)
   - Shape the final ask using **1 matching niche** from [`prompt-structures/`](prompt-structures/)

---

## Contributing & License

- See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the exact schemas, anti-slop rules, and PR checklist.
- Licensed under the [MIT License](LICENSE).

### Recommended GitHub Topics
`prompt-engineering` · `context-engineering` · `agents-md` · `computer-science` · `ai-engineering` · `llm-prompts` · `startup-ideas` · `developer-tools`
