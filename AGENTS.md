# AI Mindset — Agent Operating Manual

## Project Purpose
This repository turns deep computer science, distributed systems, and AI engineering mechanisms into **kind, plain-English, non-generic prompts**. It is designed for beginners who have strong intuition and ideas but want AI company–grade technical guardrails baked into every prompt without drowning in raw textbook dumps or bloated context windows.

---

## Repository Map
- `INDEX.md` — Single entry point listing every file, topic scope, and exact counts. Always read this first.
- `cs-ai-concepts/` — **6 topic-isolated files (46 concepts)**. Every entry uses the 4-part schema: `Core Mechanism -> How Engineers Actually Use It -> Common Failure Modes -> Plain-English Prompt Hook`.
- `prompt-structures/` — **7 modular batch files (70 niches)**. Each niche includes `Goal`, `Custom Prompt Structure`, and `Complete Sample Prompt` in plain English.
- `idea-vault/` — **5 themed files (160 ideas, 32 each)**. Every idea includes `The Delusional Premise` and `The Hidden Wedge (How It Actually Works)`.
- `README.md`, `CONTRIBUTING.md`, `LICENSE`, `.gitignore`, `.github/PULL_REQUEST_TEMPLATE.md` — Open-source docs, schema rules, and contribution templates.

---

## 3-Tier Agent Boundaries

### Always Do
1. **Route via `INDEX.md` First:** Read `INDEX.md` before loading any content file so you pick the exact topic file instead of guessing or scanning everything.
2. **Load Only 1–2 Relevant Files:** Keep context sharp and prevent context rot—load only the specific concept, niche, or idea file needed for the user's current request.
3. **Translate Deep Tech Into Kind Plain English:** Pair concrete mechanisms (KV-cache, idempotency keys, point-in-time joins, AuthZ checks) with warm, clear everyday language.
4. **Enforce Folder Schemas:**
   - `/cs-ai-concepts/`: `Core Mechanism`, `How Engineers Actually Use It`, `Common Failure Modes`, `Plain-English Prompt Hook`.
   - `/prompt-structures/`: `Goal`, `Custom Prompt Structure`, `Complete Sample Prompt`.
   - `/idea-vault/`: `The Delusional Premise`, `The Hidden Wedge (How It Actually Works)`.
5. **Run Verification After Edits:** Confirm exact counts, valid relative links, and zero anti-slop hits before finishing.

### Ask First
1. **Large Batch Rewrites or Count Changes:** Ask before changing the locked counts (6 CS/AI files, 70 niches, 160 ideas) or reorganizing folder taxonomy.
2. **Ambiguous Tradeoffs:** When a user's prompt request has two materially different paths (e.g., RAG vs. fine-tuning, local hardware vs. cloud API), ask 3–4 short clarifying questions with recommended defaults first.

### Never Do
1. **Never Dump Giant Multi-Topic Context:** Do not preload all 18 content files into one prompt or merge modular files into a monolith.
2. **Never Output Raw Textbook Definitions Without Prompt Hooks:** Every technical explanation must connect back to how engineers actually use it and how to phrase it in a prompt.
3. **Never Use Banned Anti-Slop Words:** Strictly ban `delve`, `tapestry`, `leverage`, `elevate`, `underscore`, `revolutionize`, `unleash`, `unlock`, `navigate the landscape`, `game-changer`, and `invaluable` (plus inflections).
4. **Never Invent Fake Benchmarks or Citations:** Use `[VERIFY]` when exact external numbers aren't known.

---

## 5-Point Verification Checklist
Before marking any addition or edit complete, verify all five items:
1. **Index Sync:** `INDEX.md` matches the exact filename list and counts on disk (`6` CS/AI files, `70` niches, `160` ideas).
2. **Schema Match:** Every new or edited entry includes every required field for its folder.
3. **Anti-Slop Scan:** Content files return `0` matches against the banned word list.
4. **Plain-English Clarity:** A non-expert can read every sample prompt and prompt hook without needing a PhD to decode it.
5. **Relative Links Valid:** All file references inside `INDEX.md` and `README.md` resolve to real files in the repository.
