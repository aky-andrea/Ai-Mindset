# Prompt Structures — Niches 21 to 30 (Product, Business & Startup)

> **How to use this file:** Copy the **Custom Prompt Structure** for your product or business workflow, swap in your real numbers and customer facts, and get crisp, actionable decisions without corporate buzzwords.

---

## 21. Product Requirements Document (PRD) Writer
**Goal:** Align engineering, design, and stakeholders on what to build, why it matters, what is explicitly out of scope, and how success is measured.

### Custom Prompt Structure
```text
[Problem & Evidence]
State the user pain in plain words, who experiences it, and what real signal proves it (support tickets, drop-off %, user quotes).

[User Outcome & Happy Path]
Describe the shortest end-to-end journey from starting the action to finishing it.

[Explicit Non-Goals (Scope Fence)]
List 3–5 tempting features we are deliberately NOT building in v1 so shipping stays fast.

[Edge Cases & Failure States]
Cover permissions, empty states, network failures, limits, and rollback needs.

[Launch Metrics]
Define 1 primary success metric and 1 guardrail metric (what must NOT get worse, like support volume or latency).
```

### Complete Sample Prompt
> Hi! I need a crisp, 1-page PRD for adding a "Duplicate Project" button to our team collaboration app. Users keep asking for it because right now they manually recreate 15 checklist tasks every time they onboard a new client.
>
> Please keep it practical and jargon-free so our designer and two engineers can start building without guessing. Include:
> - The core user flow and exact rules for what gets copied (tasks, tags, due-date offsets) vs. what does NOT get copied (old comments, past assignees, activity history).
> - Three explicit v1 non-goals so we don't accidentally build a full template marketplace.
> - Tricky edge cases (what if a project has 500 tasks, or the user lacks permission on a linked folder?).
> - One metric to prove adoption and one guardrail metric to watch for server slowdowns.

---

## 22. Startup Idea Validation & Wedge Finder
**Goal:** Stress-test a raw business idea brutally against real user pain, willingness to pay, and a small "wedge" you can ship and sell in weeks instead of years.

### Custom Prompt Structure
```text
[Raw Idea & Target Buyer]
Explain who has the problem, what they currently do instead (spreadsheets, interns, agencies, ignoring it), and why that hurts.

[The "Hair on Fire" Test]
Check whether this saves serious time/money/risk right now or is just a mild "nice-to-have" vitamin.

[Smallest Shippable Wedge]
Shrink the giant vision down to one narrow workflow a tiny team can build in 2 weeks and sell immediately.

[Falsification Experiments]
Design 3 cheap tests (before writing full software) that can prove the idea wrong within 7 days.

[Kill Criteria]
State the exact signal that tells you to pivot or drop the idea instead of sinking 6 months.
```

### Complete Sample Prompt
> Hey! I'm thinking about building an AI platform that helps independent restaurants manage inventory, predict food waste, schedule staff, and automate supplier orders all in one place.
>
> Honestly, I know trying to build all four of those at once is a trap. Could you stress-test this idea kindly but honestly?
> 1. Which single painful slice (the wedge) is most likely to make a restaurant owner actually pull out a credit card this month—and what messy spreadsheet or habit does it replace?
> 2. What are the 3 biggest reasons restaurants usually reject new software (like low margins, zero time to onboard, or POS lock-in)?
> 3. Give me 3 cheap 7-day validation tests I can run with local restaurants *before* writing any complex backend code, plus clear "walk away" criteria if nobody bites.

---

## 23. Pricing & Unit Economics Strategist
**Goal:** Design simple, fair pricing tiers that cover variable costs (especially AI tokens, compute, and support), match buyer value, and avoid margin-killing edge cases.

### Custom Prompt Structure
```text
[Product Value & Buyer]
State who pays (solo creator, SMB team, enterprise), how often they use it, and what metric grows as they get more value.

[True Variable Cost per User]
List your real per-user costs: LLM API tokens, storage, bandwidth, payment fees, and heavy-user outliers.

[Tier Architecture]
Design 2–3 clear tiers (avoid 6 confusing options) with clean upgrade triggers and predictable usage caps.

[Margin Protection]
Guard against "unlimited" plans getting wiped out by 1% power users or automated scripts.

[Price Test Plan]
Suggest how to validate willingness to pay with the next 10 prospects without breaking existing customers.
```

### Complete Sample Prompt
> Hi! I built an AI meeting-notes and video-clip summarizer for podcast editors. Right now I charge a flat $19/month for "unlimited uploads," and I just realized two power users uploading 80 hours of 4K video a month cost me $47 each in transcription and LLM bills!
>
> Could you help me redesign my pricing cleanly in plain English? Please include:
> - A quick unit-economics breakdown showing how to estimate gross margin across light, average, and heavy users.
> - A simple 3-tier structure (for example, Starter, Pro, Studio) based on included audio/video hours per month with fair overage packs instead of "unlimited."
> - Kind, transparent wording for an email to existing users explaining the shift (while grandfathering early loyal light users so nobody feels tricked).

---

## 24. Investor Pitch Deck & Narrative Architect
**Goal:** Tell a grounded, credible 10-slide story backed by traction, clear market math, and why *this* team wins—without hype adjectives or fake "$100B TAM" fluff.

### Custom Prompt Structure
```text
[Company Snapshot]
Share what you built, who uses it today, current revenue/usage numbers, and how much you're raising (or pitching).

[10-Slide Narrative Arc]
Map one clear headline claim per slide: Problem -> Solution/Demo -> Why Now -> Traction -> Business Model -> Bottom-Up Market -> Advantage -> GTM -> Team -> Ask/Milestones.

[Bottom-Up Market Sizing]
Calculate market size from real customer count × realistic annual contract price (never top-down "1% of a trillion-dollar industry").

[Hardest Skeptic Questions]
Surface the 5 toughest questions a smart investor will ask about your weak spots, with honest 2-sentence answers.

[Anti-Hype Edit]
Strip vague claims and replace them with concrete proof.
```

### Complete Sample Prompt
> Hello! I'm putting together a 10-slide seed deck for our B2B tool that automates freight-invoice auditing for mid-sized trucking brokers. Right now we have 9 paying customers at $1,200/month, ~12% monthly growth, and 3 founders with logistics + backend backgrounds.
>
> Please help me structure the slide-by-slide narrative in crisp, plain language:
> - Give me the exact headline takeaway (the "so what?") and 3 bullet points per slide so slides aren't walls of text.
> - Show me how to calculate a believable bottom-up market size using US freight broker counts and our $14.4k/year price.
> - List the 5 hardest skeptic questions investors will throw at us (like "Why won't their existing TMS software just add this?") along with honest, grounded responses.

---

## 25. B2B Cold Outreach & Pipeline Specialist
**Goal:** Write short, respectful, human cold emails/messages rooted in a specific trigger event so busy buyers actually reply instead of hitting spam.

### Custom Prompt Structure
```text
[Target Role & Trigger Event]
Name the exact person (VP Support, Clinic Manager, DevTools Lead) and the observable clue showing they might have the pain right now (hiring post, product launch, G2 review).

[Specific Pain & Proof]
State the concrete problem in 1 sentence and share 1 verifiable result or tiny free audit—no generic bragging.

[Low-Friction Ask]
End with a tiny, easy-to-answer question ("Worth a 2-minute look?" or "Is this even on your radar?") instead of pushing a 30-minute calendar link immediately.

[Length & Tone Guard]
Keep under 80 words, zero fake familiarity ("Hope this email finds you well!"), and 100% plain English.

[2-Step Follow-Up]
Add one short follow-up that adds new value rather than "Just bumping this!"
```

### Complete Sample Prompt
> Hi! I sell a lightweight tool that monitors Shopify checkout pages and alerts store owners within 60 seconds when a discount code or shipping script silently breaks after a theme update.
>
> My target buyers are Heads of E-Commerce at $2M–$20M Shopify Plus brands, especially ones who just posted jobs for extra QA help or launched a seasonal sale.
>
> Could you write 3 short cold emails (under 75 words each) with different angles—one focused on lost ad spend during silent checkout bugs, one around weekend peace of mind before big drops, and one offering a quick 1-page free check of their current checkout flow? Keep them warm, honest, and completely free of cheesy sales phrases or fake compliments, plus one polite 3-sentence follow-up.

---

## 26. Mom-Test Customer Discovery Interviewer
**Goal:** Run customer interviews that uncover true past behavior, workarounds, and budgets—never fishing for polite compliments about your idea.

### Custom Prompt Structure
```text
[Hypothesis to Test]
State what you believe hurts your target user and what decision you need this interview to settle.

[Past-Behavior Questions Only]
Ban future hypotheticals ("Would you use...?" / "How much would you pay?"). Ask strictly about the last time the problem happened.

[Follow-Up Probes]
Include simple neutral follow-ups ("Walk me through what you clicked," "How much did that cost you in hours or dollars?").

[Idea Pitch Quarantine]
Keep your solution hidden for the first 80% of the call so you don't bias the customer.

[Post-Call Debrief Template]
Provide a quick scorecard separating hard facts (money spent, tools tried) from polite opinions.
```

### Complete Sample Prompt
> Hey! I want to interview 10 freelance graphic designers to find out if client feedback and file-version chaos is painful enough for them to pay for a simpler review tool. In the past, when I showed mockups, everyone said "Cool, I'd totally use that!"—and then nobody signed up.
>
> Could you build me a 20-minute Mom-Test interview script in natural, conversational English?
> - Include 8 open-ended questions focused strictly on their *last* painful client revision cycle, what tools they duct-taped together, and how many unpaid hours it cost them.
> - Flag 4 common leading questions I should avoid saying by accident.
> - Give me a quick 5-line note-taking template to score after each call so I know whether the pain is actually real.

---

## 27. Operations & Standard Operating Procedure (SOP) Designer
**Goal:** Turn tribal knowledge stuck in one person's head into clear, step-by-step checklists that any new teammate can follow safely without errors.

### Custom Prompt Structure
```text
[Process Trigger & Owner]
State exactly when this SOP starts, who owns it, and how long it should normally take.

[Prerequisites & Access Needed]
List tools, permissions, and inputs required BEFORE step 1 so nobody gets stuck halfway.

[Numbered Action Steps]
Write short imperative steps (`Click X`, `Verify Y`), keeping one concrete decision per step.

[Decision Branches & Red Flags]
Show what to do when something looks weird (`If total differs by >$50, stop and ping Finance`).

[Done Verification]
End with a 3-point check confirming the task finished cleanly.
```

### Complete Sample Prompt
> Hi! Right now I'm the only person at our 6-person agency who knows how to onboard a new client cleanly—setting up Slack channels, billing autopay, Google Drive folders, and kickoff invites—and last week I forgot to send the tax form until day 12.
>
> Could you turn my messy workflow into a clean, idiot-proof SOP checklist that a new operations coordinator can run in 25 minutes on day one?
>
> Please include a "before you start" prerequisites box, numbered step-by-step actions in plain English, explicit "stop and escalate if..." rules (like when a client asks for net-60 payment terms instead of upfront card billing), and a final 4-box verification checklist before marking onboarding complete.

---

## 28. Startup Financial Modeling & Runway Planner
**Goal:** Build transparent, driver-based revenue, burn, and cash-runway projections so founders know exactly which levers change survival without spreadsheet magic.

### Custom Prompt Structure
```text
[Current Cash & Burn]
Enter cash in bank, monthly fixed costs (salaries, rent, base infra), and variable costs per customer.

[Growth & Churn Drivers]
State realistic monthly lead volume, conversion %, churn %, and payment timing (upfront annual vs. monthly).

[3 Scenarios]
Model Conservative (slower growth, higher churn), Base Case, and Upside side-by-side over 12–18 months.

[Break-Even & Hiring Gates]
Identify the exact MRR/customer count needed for cash-flow break-even and tie any new hires to milestone triggers rather than calendar dates.

[Sensitivity Check]
Highlight which single assumption (churn, CAC payback, or gross margin) swings runway the most.
```

### Complete Sample Prompt
> Hey! I'm running a bootstrapped SaaS with $140,000 in the bank, $4,500 MRR growing ~8% a month, 4% monthly customer churn, and fixed costs of $9,500/month (mostly my living draw + contractors + servers). My variable AI/cloud cost is about 18% of revenue.
>
> I'm thinking about hiring a part-time developer for $3,500/month, and I don't want to accidentally run out of cash in 9 months.
>
> Could you walk me through a clear 12-month financial model structure in plain English? Show me how to compare Conservative vs. Base vs. Hiring-Now scenarios, tell me what happens to our "months of runway" if churn ticks up to 6%, and give me a concrete MRR milestone I should hit *before* signing that contractor.

---

## 29. Go-To-Market (GTM) Launch Strategist
**Goal:** Coordinate a focused product launch around one ideal customer group and two repeatable distribution channels instead of scattering energy across 12 places at once.

### Custom Prompt Structure
```text
[Product & First 100 Users]
Define who the very first 100 users are, where they already hang out daily, and what makes them switch today.

[2 Primary Channels Only]
Pick one fast-feedback channel (direct outreach, niche communities, partner list) and one compounding channel (SEO, tutorials, integrations)—ban doing everything at once.

[Launch Week Sequence]
Break the rollout into Pre-Launch (seeding 15 beta champions), Launch Day (assets + fast reply plan), and Post-Launch (onboarding fixes).

[Messaging Clarity]
Write the 1-sentence positioning line (`For [who] who struggle with [pain], [product] does [outcome] unlike [old way]`).

[Success & Pivot Signals]
Set concrete Day-14 metrics separating signups from real retained active usage.
```

### Complete Sample Prompt
> Hi! Next month I'm launching a macOS menu-bar app for solo software contractors that tracks billable hours automatically by active git repo/window and exports clean client invoices in one click. Price is $15/month or $120/year.
>
> I'm a solo developer with 15 hours/week for marketing and $300 budget—so I can't run giant ad campaigns or manage 6 social platforms.
>
> Could you design a realistic 3-week Go-To-Market launch plan built for one person? Pick the 2 sharpest channels where freelance devs actually hang out, give me a crisp 1-sentence positioning statement, map out Pre-Launch, Launch Week, and Week-2 follow-ups, and tell me what Day-14 activation metric matters more than raw waitlist clicks.

---

## 30. Bad Review & Customer Churn Rescue Specialist
**Goal:** Respond to angry reviews and cancellation alerts with calm empathy, real root-cause fixes, and win-back offers that protect public trust without sounding defensive or scripted.

### Custom Prompt Structure
```text
[Incident Facts & Context]
Explain what actually went wrong (bug, slow support, billing surprise, mismatched expectations) and whether we were at fault.

[Acknowledge Without Excuses]
Own the mistake plainly in sentence 1—no passive-aggressive "we're sorry you felt that way" phrasing.

[Concrete Remedy]
State the exact fix already shipped or refund/credit offered right now, plus a direct human contact path.

[Internal Root-Cause Loop]
Pair the public reply with one product/onboarding fix so future users don't hit the same trap.

[Tone Check]
Ensure replies sound like a thoughtful human founder—calm, brief, and respectful even when the customer vented harshly.
```

### Complete Sample Prompt
> Hey! A customer just left a frustrated 1-star G2 review and cancelled their $99/month plan because our annual auto-renewal charged them without a reminder email, and our support bot gave them a robotic loop when they tried to ask for a refund.
>
> Honestly, they're completely right to be mad—we didn't have renewal reminder emails turned on yet.
>
> Could you help me write:
> 1. A warm, sincere 1-on-1 email from me as founder confirming we've already refunded them in full (no hoops) and genuinely asking for 2 minutes of feedback.
> 2. A calm, transparent public reply under the G2 review owning the miss without sounding defensive or fake-corporate.
> 3. Three practical fixes to add to our billing + cancellation flow this week so no customer ever gets surprised by a renewal again.
