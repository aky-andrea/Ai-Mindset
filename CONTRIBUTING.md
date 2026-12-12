# Contributing to AI Mindset

Thank you for helping grow this modular prompt and engineering knowledge base. To keep context clean and quality sharp, every pull request must match the exact schemas and rules below.

---

## Required Schemas by Folder

### 1. `/cs-ai-concepts/`
Every entry **must** use the 4-part schema (no raw textbook dumps):
```markdown
### N. Concept Title
- **Core Mechanism:** Plain, accurate technical explanation of how it works.
- **How Engineers Actually Use It:** Real production patterns and tradeoffs.
- **Common Failure Modes:** What breaks in real systems when misused.
- **Plain-English Prompt Hook:** *"Ready-to-paste friendly English phrasing a beginner can drop into a prompt."*
```

### 2. `/prompt-structures/`
Every niche **must** include:
```markdown
## N. Niche Name
**Goal:** Clear 1-sentence outcome.

### Custom Prompt Structure
```text
[Tailored Input & Guardrail Blocks]
```

### Complete Sample Prompt
> Realistic, warm, plain-English sample prompt ready to copy and run.
```

### 3. `/idea-vault/`
Every idea **must** include both parts:
```markdown
### N. Idea Name
- **The Delusional Premise:** Bold, memorable, unconventional pitch.
- **The Hidden Wedge (How It Actually Works):** Realistic, focused v1 software/hardware wedge you can actually ship.
```

---

## Anti-Slop Writing Rules
- Write in **plain, kind, direct English**.
- **Banned words/phrases:** `delve`, `tapestry`, `leverage`, `elevate`, `underscore`, `revolutionize`, `unleash`, `unlock`, `navigate the landscape`, `game-changer`, `invaluable` (including inflections like `delving`, `leveraging`, `unlocking`, etc.).
- Avoid vague filler (`"be thorough"`, `"act as a world-class ninja"`). Every line should carry a concrete constraint, mechanism, or decision.

---

## `INDEX.md` Update Checklist
Before opening a PR, verify:
1. New files sit in the right topic folder without bloating existing files past clean topic boundaries.
2. `INDEX.md` lists every added or renamed file with accurate item counts.
3. All relative Markdown links resolve cleanly.
4. You ran an anti-slop scan across every modified file and got `0` hits.
