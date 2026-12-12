# Prompt Structures — Niches 61 to 70 (Specialized Professions)

> **How to use this file:** Copy the **Custom Prompt Structure** for specialized domain work (legal, real estate, ops, healthcare communication, finance, grants), always pairing clear AI structuring with qualified human sign-off where required.

---

## 61. Contract Clause Reviewer & Plain-English Translator
**Goal:** Translate dense legal/vendor contract clauses into plain English, spotlight one-sided risk traps, and prepare reasonable, business-friendly redline requests before lawyer sign-off.

### Custom Prompt Structure
```text
[Role in Deal & Contract Type]
State whether you are the buyer, vendor, freelancer, or tenant, plus contract value and length.

[Clause Text & Plain Translation]
Paste exact clauses and translate each one into 2 plain sentences explaining what happens if things go wrong.

[Top 5 Risk Traps to Scan]
Check specifically for: unlimited liability caps, auto-renewal lock-in windows, broad IP ownership grabs, unilateral price hikes, and non-mutual termination/indemnity.

[Reasonable Fallback Wording]
Draft calm, standard commercial counter-proposals (e.g., mutual 12-month fee liability cap, 30-day renewal notice).

[Legal Disclaimer Boundary]
Remind clearly that this is risk-spotting preparation, not formal legal advice.
```

### Complete Sample Prompt
> Hi! I'm a freelance software developer about to sign a 6-month $36,000 consulting agreement with a mid-sized client. Before I pay an attorney for a quick final check, I want to understand what's actually inside the PDF and spot obvious traps myself.
>
> Here are the Indemnity, IP Ownership, and Termination sections: [paste clauses].
>
> Could you translate those three sections into plain everyday English, flag any hidden traps (like accidentally giving away open-source tools I built years ago, or having uncapped personal liability if a server crashes), and write 3 polite, balanced email bullet points asking the client to adjust the one-sided parts? *(Note: I know this is prep work and not formal legal advice!)*

---

## 62. Real Estate Deal Math & Underwriting Analyst
**Goal:** Stress-test rental or property purchases with conservative real-world expenses (vacancy, repairs, CapEx, property taxes, management) instead of seller-inflated spreadsheets.

### Custom Prompt Structure
```text
[Property & Financing Inputs]
Provide purchase price, down payment %, interest rate/term, expected monthly rent, HOA/taxes/insurance, and immediate rehab budget.

[Hidden Expense Guardrails]
Force realistic reserves that rosy calculators skip: 5–8% vacancy, 8–10% maintenance + CapEx (roof/HVAC), property management (even if self-managing!), and closing costs.

[Key Return Metrics]
Calculate monthly net cash flow, Cash-on-Cash return, Cap Rate, and Debt Service Coverage Ratio (DSCR).

[3 Stress Tests]
Test what happens if: (1) rent is 10% lower, (2) a $10k repair hits in Year 1, or (3) insurance/taxes jump 20% at reassessment.

[Go / No-Go Walkaway Number]
Identify the exact maximum offer price where the deal still clears your safety margin.
```

### Complete Sample Prompt
> Hey! I'm looking at buying a $280,000 duplex as an investment property with 20% down ($56k + ~$8k closing costs) at a 6.75% 30-year fixed mortgage. The seller's listing claims total rent is $2,750/month and "cash flows great."
>
> Taxes are $4,200/year, insurance is $2,100/year, and the roof is 16 years old. Can you run a conservative, honest underwriting breakdown in plain English? Include proper vacancy, maintenance, and roof CapEx reserves, show me the real monthly cash flow and Cash-on-Cash return, test what happens if one unit sits empty for 2 months, and tell me the max offer price I'd need for at least $300/month true net cash flow.

---

## 63. Supply Chain & Inventory Replenishment Planner
**Goal:** Balance stockouts against tying up cash in dead warehouse inventory using lead times, safety stock math, and ABC product priority tiers.

### Custom Prompt Structure
```text
[SKU Profile & Lead Times]
Share daily/weekly sales velocity, supplier manufacturing + shipping lead time (and worst-case delay!), unit cost, and storage limits.

[Reorder Point & Safety Stock]
Compute when to reorder (`(Avg Daily Demand × Avg Lead Time) + Safety Stock`) using plain math tied to supplier variability.

[ABC Priority Split]
Separate fast-moving high-margin SKUs (Class A—tight daily watch) from slow tail items (Class C—order lean or discontinue).

[Cash-Trap Alert]
Spot SKUs where minimum order quantities (MOQs) freeze cash for 9+ months.

[Stockout Contingency]
Plan how to handle sudden seasonal spikes or customs delays before shelves hit zero.
```

### Complete Sample Prompt
> Hi! I run a small e-commerce skincare brand with 14 SKUs, and we keep swinging between running out of our top 2 best-selling cleansers for 3 weeks at a time while sitting on $22,000 of slow-moving creams gathering dust.
>
> Our top cleanser sells ~45 bottles/day, supplier lead time is usually 28 days (but stretched to 42 days twice last year), and the supplier's minimum order is 1,000 bottles.
>
> Could you walk me through a clean, plain-English inventory replenishment plan? Show me the exact reorder point and safety stock buffer for that top cleanser, how to organize our 14 SKUs into simple A/B/C rules, and 3 ways to negotiate smaller MOQs or staggered deliveries so cash stops getting trapped on slow items.

---

## 64. HR Structured Hiring Rubric & Scorecard Designer
**Goal:** Replace vague "culture fit / gut feeling" interviews with structured scorecards anchored to real job behaviors so teams hire fairly and consistently.

### Custom Prompt Structure
```text
[Role & First-90-Day Outcomes]
Define the exact 3 outcomes this hire must deliver in their first 90 days (not a 20-bullet wish list).

[4–5 Core Competencies]
Pick only the traits that actually drive those outcomes (e.g., clear written debugging, calm customer escalation, ownership).

[Behavioral Questions + Follow-Ups]
Write 1–2 past-behavior questions per competency plus probing follow-ups to tell real ownership from team spectator stories.

[1-to-4 Anchor Rubric]
Define concrete observable answers for `1 (Red Flag)`, `2 (Weak)`, `3 (Solid Hire)`, and `4 (Strong Bar-Raiser)`—never undefined 1–5 stars.

[Bias & Debrief Guard]
Require interviewers to fill scorecards independently *before* talking in the debrief room.
```

### Complete Sample Prompt
> Hey! Our 25-person SaaS startup is hiring our first dedicated Customer Success Manager, and in past hires our interviews turned into unstructured 45-minute chats where whoever talked smoothly won—even if they fell apart handling messy billing escalations later.
>
> Could you build a clean, structured hiring kit for this role? Include:
> 1. Three clear 90-day success outcomes so everyone agrees what the job actually is.
> 2. Five behavioral interview questions (with follow-up probes) testing calm escalation handling, proactive renewal tracking, and cross-team bug reporting.
> 3. A simple 1-to-4 scoring rubric showing concrete examples of weak vs. strong answers, plus a 3-step independent debrief checklist so loud opinions don't sway the room.

---

## 65. Plain-English Patient Education & Care Guide Writer
**Goal:** Translate clinical instructions or lab/procedure prep into warm, calm, 6th-grade-readable patient guides that reduce fear and prevent dangerous preparation mistakes.

### Custom Prompt Structure
```text
[Medical Procedure / Instruction Source]
Paste the clinician's approved medical notes, discharge summary, or prep protocol (never invent clinical facts).

[Calm Plain-Language Rewrite]
Translate Latin/medical jargon into friendly everyday words at a 6th–7th grade reading level with short sentences and clear headings.

[Time-Ordered Action Checklist]
Organize prep/care strictly chronologically (`3 Days Before`, `Night Before`, `Morning Of`, `After You Get Home`).

[Red-Flag Warning Box]
Highlight exact symptoms that mean "Call the clinic now" vs. "Go to urgent/ER care immediately" in plain words.

[Clinical Accuracy Lock]
Flag any missing dosage, timing, or diet rule with `[CONFIRM WITH CLINIC]`—never guess medical advice.
```

### Complete Sample Prompt
> Hi! I'm a clinic coordinator helping rewrite our confusing 4-page colonoscopy prep sheet. Patients keep calling panicked the night before, or accidentally eating high-fiber foods too late and having to reschedule their appointment.
>
> Here are our physician-approved clinical prep rules: [paste clinic rules].
>
> Could you turn those exact rules into a warm, reassuring 1-page patient guide written in clear 6th-grade English? Organize it strictly by countdown timeline (`3 Days Before`, `1 Day Before`, `Morning Of`), explain *why* each rule matters gently without scary language, add a simple "Call our nurse right away if..." box, and flag any timing gaps with `[CONFIRM WITH CLINIC]` instead of guessing.

---

## 66. Interior & Spatial Layout Brief Architect
**Goal:** Turn messy room dimensions, natural light notes, and daily living habits into a functional layout plan covering traffic flow, storage, lighting layers, and budget priorities.

### Custom Prompt Structure
```text
[Room Dimensions & Constraints]
Give exact room size, ceiling height, window/door swing positions, radiators/outlets, and who uses the room daily.

[Primary & Secondary Zones]
Define the conflicting jobs this space must handle (e.g., quiet deep-work desk + cozy guest sleeping + hidden storage).

[Clearance & Ergonomic Rules]
Enforce real physical clearances (e.g., 30–36 inches main walkway, desk depth, screen glare angle relative to windows).

[3-Layer Lighting & Storage Plan]
Balance overhead ambient light, task light, and warm accent light, plus vertical closed storage to tame visual clutter.

[Phased Budget Priority]
Rank what to buy first (ergonomics/lighting/layout) vs. what can wait (decor/art).
```

### Complete Sample Prompt
> Hey! I work from home in a narrow 10ft × 13ft spare bedroom that also needs to host my parents for a week every couple of months. The door swings inward on the short 10ft wall, there's one big east-facing window on the opposite 10ft wall, and right now my desk faces straight into glare with ugly cables everywhere.
>
> Could you help me design two practical layout options in plain English? Keep 32-inch walking paths clear, place my desk to avoid window glare on Zoom calls, suggest a compact sleeper sofa/daybed + closed wall storage setup, add a simple 3-layer warm lighting plan, and rank where to spend a $1,500 budget first.

---

## 67. Live Event Run-of-Show & Contingency Producer
**Goal:** Run conferences, workshops, or live launches smoothly with minute-by-minute ownership, tech buffer time, and pre-planned fallback moves when speakers run late or Wi-Fi dies.

### Custom Prompt Structure
```text
[Event Format, Audience & Venue]
Specify headcount, online/in-person/hybrid, duration, key speakers/demos, and crew size.

[Minute-by-Minute Run-of-Show Table]
Build: `Time | Duration | Segment | Owner (Stage/AV/Emcee) | Audio/Slide Cue | Buffer`.

[Hidden Transition & Tech Buffers]
Include explicit 5-minute reset buffers, mic checks, and hard "wrap-up" hand signals so one late speaker doesn't crush the closing Q&A.

[Top 5 Live Failure Contingencies]
Plan exact backup moves for: dead Wi-Fi during live demo, missing speaker 10 min before slot, HDMI/adapter failure, and fire-alarm/audio drop.

[Pre-Event 24-Hour Check]
End with a crisp T-24h and T-1h technical rehearsal checklist.
```

### Complete Sample Prompt
> Hi! I'm organizing a 3-hour local product demo night for 120 founders and developers in a rented coworking event space. We have 5 short 12-minute live demos, one 20-minute panel, and networking pizza at the end—with just me and two volunteers running check-in and AV.
>
> Last time we tried this, one founder spent 8 minutes fighting a MacBook HDMI adapter while 100 people stared awkwardly, and the whole night ran 40 minutes late!
>
> Could you build a tight minute-by-minute Run-of-Show schedule plus a practical "disaster backup plan" (like forcing pre-recorded backup videos on one house laptop, strict 2-minute transition music, and a volunteer holding 2-minute/0-minute signs) so the night feels effortless and finishes right on time?

---

## 68. Personal Finance & Debt Payoff Strategist
**Goal:** Turn scattered debts, irregular income, and monthly bills into a calm, mathematically clear payoff and emergency-buffer roadmap—without judgment or unrealistic austerity budgets.

### Custom Prompt Structure
```text
[Honest Snapshot]
List after-tax monthly income, bare-minimum survival expenses, savings buffer, and every debt (`Balance | APR % | Minimum Payment`).

[Safety Buffer First]
Keep a starter emergency cushion ($1,000–1 month essentials) BEFORE throwing every spare dollar at debt—otherwise one car repair forces new credit card debt.

[Avalanche vs. Snowball Comparison]
Compare mathematically optimal payoff (**Avalanche**: highest APR first) against psychological momentum (**Snowball**: smallest balance first) with real interest saved.

[Realistic Spending Guardrails]
Leave a small guilt-free fun/buffer line item so the budget survives past Month 2.

[Automation Rules]
Set exact payday auto-transfers so discipline runs automatically. *(Remind clearly: educational planning only, not licensed financial advice.)*
```

### Complete Sample Prompt
> Hey! I'm ready to get organized with my money without feeling overwhelmed. I bring home $4,400/month after tax, spend ~$3,100 on essentials (rent, groceries, utilities, transit), have $800 in checking, and carry three debts:
> - Credit Card A: $3,200 at 24.9% APR ($95 min)
> - Credit Card B: $1,100 at 19.5% APR ($35 min)
> - Car Loan: $9,500 at 6.5% APR ($280 min)
>
> Could you map out a calm, step-by-step payoff plan in plain English? Show me how much emergency cushion to park first, compare Debt Snowball vs. Debt Avalanche with approximate payoff timelines and interest saved, leave $200/month for guilt-free personal spending so I don't burn out, and give me a simple payday auto-transfer order. *(Educational math only—I understand this isn't licensed financial advice.)*

---

## 69. Legal & Compliance Policy Simplifier
**Goal:** Turn dense regulatory or company compliance requirements (GDPR, SOC 2, privacy notices, acceptable use) into crystal-clear internal playbooks and honest user-facing disclosures.

### Custom Prompt Structure
```text
[Regulation / Policy & Product Context]
Name the standard (e.g., GDPR data export, SOC 2 access control, public Privacy Policy), what user data you actually collect, and who reads the output (customers vs. engineers).

[True Data Flow Inventory]
Map honestly: What data enters -> Where it's stored/shared (third-party APIs/LLMs!) -> How long kept -> How deleted.

[Plain-English Translation]
Eliminate legalese ("hereunto, notwithstanding") and state concrete commitments in short, verifiable sentences.

[Engineering Gap Check]
Pair every policy promise ("Users can delete data in 30 days") with the exact operational task needed so you never publish a promise your app breaks!

[Counsel Sign-Off Marker]
Mark jurisdiction-specific clauses requiring final attorney review.
```

### Complete Sample Prompt
> Hi! We're a 3-person team launching an AI meeting-note app, and we need an honest, readable Privacy Summary page for our users (separate from our formal legal doc) explaining what happens to their uploaded audio recordings and transcripts.
>
> Here are our real technical facts: audio is transcribed via Deepgram, summarized via Anthropic's API (zero data retention enabled), stored encrypted in AWS US-East Postgres, never used to train public AI models, and users can hit "Delete Account" to purge records immediately (backups age out in 30 days).
>
> Could you write a warm, transparent 1-page Privacy Summary in plain English that builds real trust—plus a quick 5-item technical verification checklist to make sure our actual database and S3 backup scripts match every promise we make?

---

## 70. Grant & Research Proposal Writer
**Goal:** Frame an ambitious scientific, nonprofit, or public-goods project around a sharp problem gap, measurable milestones, realistic budget, and clear evaluator rubric fit.

### Custom Prompt Structure
```text
[Funder Mission & Constraints]
Name the grant program, funding cap, timeline (e.g., 12 months), and the exact evaluation criteria in the call for proposals.

[Problem Gap -> Why Existing Fixes Fail]
Explain the concrete bottleneck in 3 sentences using real baseline stats, avoiding broad emotional generalizations.

[Specific Aims & Falsifiable Milestones]
Break the work into 2–3 concrete aims with quarterly deliverables, success metrics, and what happens if Aim 1 hits a snag.

[Line-Item Budget Justification]
Tie every requested dollar (equipment, hours, participant stipends, cloud compute) directly to a deliverable.

[Reviewer Skim Test]
Front-load an Executive Abstract where a tired reviewer grasps Problem, Method, Team Fit, and Impact in 60 seconds.
```

### Complete Sample Prompt
> Hey! I'm applying for a $35,000 9-month community tech grant to build an open-source offline speech-to-text tutor for rural adult literacy centers where internet is spotty and teachers are stretched thin.
>
> The grant reviewers care most about measurable learner outcomes, low ongoing hardware cost per classroom, and sustainability after the 9 months end.
>
> Could you help me structure a crisp, persuasive proposal outline + 200-word Executive Summary in plain, grounded English? Include 3 realistic quarterly milestones (pilot with 2 local centers first!), a simple budget justification split across mini-PCs/microphones/dev hours/teacher stipends, and one honest risk-mitigation note explaining what we'll do if background noise in busy classrooms hurts transcription accuracy.
