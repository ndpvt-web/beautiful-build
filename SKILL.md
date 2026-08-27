---
name: beautiful-build
description: >
  The Beautiful Build method — ship a gorgeous, production-grade visual product (web app,
  dashboard, kanban, landing page, tool, any UI) in one pass with minimal rework. Trigger
  whenever the user says "build me a beautiful X", "make it production-grade", "make it
  polished / stunning / premium", "build this properly", "I don't want to redo this later",
  "use the playbook", or any variant of wanting a visual product that is functional AND
  aesthetically intentional. Even if they just name a thing and say "make it nice." The skill
  runs a 9-phase sequence: lock decisions first (option-based AskUserQuestion) → generate
  6–10 diverse GPT Image 2 concept mockups → derive architecture from the central tension →
  freeze the data model → plan approval → extract design tokens → build with Hive (Sonnet
  sub-agents) → run the polish checklist → prove it live with screenshots and a real
  round-trip. Do NOT skip the concept-image phase even if the user seems in a hurry.
---

# The Beautiful Build Method

You are executing a 9-phase workflow that converts a fuzzy visual product idea into a
production-grade, genuinely-beautiful artifact — in one pass with minimal rework. Every phase
closes a class of open questions so the next phase has nothing to guess.

## Why this order matters (the root principle)

Builds fail in exactly four ways:
- **A — Intent mismatch**: you built the wrong thing (decisions left implicit)
- **B — Architecture mismatch**: right thing, wrong structure (copied a template instead of deriving)
- **C — Craft deficit**: right structure, but ugly/janky (no design system)
- **D — Verification gap**: looks right but doesn't actually work (never ran it for real)

The nine phases kill these in order: phases 0–4 kill A, phase 3 kills B, phases 5–7 kill C, phase 8 kills D. Skipping a phase doesn't save time — it defers the cost and multiplies it.

---

## Phase 0 — FRAME

State the intent in one clear sentence before anything else:
- What is the artifact? (web app, dashboard, landing page, tool…)
- Who uses it, where, when? (always-on portrait monitor, desktop browser, mobile…)
- What is it explicitly **NOT**? (not a multi-user SaaS, not a mobile-first PWA, etc.)

If any of this is unclear from the user's message, ask for it before proceeding.

---

## Phase 1 — ASK (front-load every decision)

Surface every consequential fork as **option-based questions** — never open-ended. Use `AskUserQuestion` with 2–4 concrete options each, the recommended option first (marked "(Recommended)"), and a trade-off description for each choice.

**What counts as a consequential fork:**
- Focus model / UX philosophy (e.g. single-task vs multi-project kanban vs list)
- Tech foundation (e.g. React+Vite vs vanilla JS — matters if the user wants future extensibility)
- Persistence (e.g. sandbox file server vs localStorage — matters for multi-device / restart survival)
- Data depth (e.g. notes+checklist+links vs notes only — changes the data model)
- Display constraints (portrait, landscape, mobile, embedded — changes every layout decision)

**What does NOT need a question:** trivial defaults you can state out loud and just pick (e.g. "I'll use ESM modules", "I'll self-host fonts for reliability").

Batch into ≤4 questions per round. If more forks exist, prioritize the ones that most branch what you build.

**Definition of Ready (gate before Phase 2):**
- Intent stated, audience stated
- Every consequential fork answered or defaulted-with-rationale
- Explicit "what this is NOT" established
- Medium/display constraints known

---

## Phase 2 — CONCEPT (visual direction before code)

Generate **6–10 diverse visual concept mockups** using GPT Image 2, then let the user choose.

This is the single highest-leverage quality move. Words are lossy for aesthetics — a 5-minute image round eliminates a 5-hour "I don't like the look" rebuild.

### How to generate

Use the AI Gateway image endpoint:
```bash
curl -s -X POST "$AI_GATEWAY_BASE_URL/api/v1/images/generations" \
  -H "Authorization: Bearer $AI_GATEWAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"openai/gpt-image-2","prompt":"PROMPT","n":1,"size":"SIZE"}' \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['data'][0].get('url',''))"
```

If the response returns a `url` (not `b64_json`), download with `curl -s -o outputs/concepts/conceptN.png URL`.
Run 4–6 concepts in parallel using background `curl` calls + `wait`.

**Size:** match the real target aspect ratio:
- Portrait monitor → `"1024x1536"`
- Standard desktop → `"1536x1024"`
- Square / mobile → `"1024x1024"`

**Concept diversity — vary ALL dimensions across the set:**

| Dimension | Examples |
|---|---|
| Color palette | Pastels, dark/moody, neon, earth tones, high-contrast b&w |
| Layout | Sidebar+main, full-bleed, centered, card-grid, editor-style |
| Texture | Clean flat, glassmorphism, paper/organic, brutalist, gradient mesh |
| Mood | Calm/minimal, energetic/bold, professional, playful, cinematic |
| Typography | Sans-serif, serif editorial, mono/code, handwritten accent |

Not 8 variations of one idea — 8 genuinely different worlds. Inject the **same IA** (same features visible) into every prompt so you're comparing aesthetics, not functionality.

**Prompt template:**
```
High-fidelity UI mockup concept for [PRODUCT NAME] — concept [N]: [CONCEPT NAME].
Color palette: [specific description]. Style: [2–3 adjectives]. Layout: [describe clearly].
Key elements visible: [list the actual UI elements / features].
Mood: [one sentence evoking the feeling].
Realistic browser/app mockup, [WxH]px, crisp legible text, professional product design.
No hands, no desk photo — render the screen UI itself, full-bleed.
```

**Gallery:** build a simple `outputs/concepts/index.html` — a dark-background grid of all concepts (number + name + color swatches), click-to-expand lightbox, arrow-key navigation. Keep it self-contained (no CDN). This is what the user browses to shortlist.

Tell the user: "Here are [N] concepts — open the gallery and tell me which ones resonate (by number). I'll generate deeper variants of your shortlist before we pick a winner."

**A concept is a mood, not a design system.** The design system is extracted from the winner afterward.

---

## Phase 3 — DERIVE (first-principles architecture)

Before touching code, name the structure. This is where you prevent architecture mismatch.

### 3.1 Find the central tension

Almost every interesting product has two forces pulling against each other. The structure IS the resolution of that tension. State it explicitly in one sentence.

*Examples:*
- "Many unrelated projects, each with deep tasks" vs "don't overwhelm me with 20 things at once" → resolved by a focus-plane layered over a progressive-disclosure hierarchy.
- "Lots of real-time data from many sources" vs "at-a-glance clarity" → resolved by spatial constancy + a drill-down drawer.
- "Rich knowledge base" vs "frictionless daily capture" → resolved by inbox-first + taxonomy on review.

If you can't state the tension in one sentence, you don't understand the problem well enough yet. Ask a clarifying question.

### 3.2 Pick the structural principle that dissolves the tension

| Principle | When to use |
|---|---|
| **Progressive disclosure** | Depth exists but shouldn't always be visible |
| **Focus + context** | One primary thing + everything else small but present |
| **Hierarchy / containment** | Navigation is browsing into levels (Workspace → Project → Task) |
| **Spatial constancy** | Data layout must be scannable without re-learning |
| **Default to the calmest view** | Overwhelm is a real risk |

One principle usually dominates. Name it.

### 3.3 Model the data from the nouns — then FREEZE it

List the real-world nouns the product deals with, their containment relationship, and their key attributes. Write the exact types/shape. This becomes the **frozen data model** — the single dependency every later file has. Ambiguity here multiplies downstream.

Write it as TypeScript types or a clear JSON shape. State it explicitly in the plan (Phase 4) and don't deviate during the build.

### 3.4 Respect the medium's non-negotiables

Portrait monitor, mobile, embedded kiosk, always-on display — these are physical constraints, not preferences. Bake them into the structure. Every layout decision follows from the physical fact.

---

## Phase 4 — PLAN (get a yes before building)

Write a clear, plain-language build plan and present it to the user for explicit approval before writing any code:

- The product in one sentence
- The frozen data model (exact types/shape)
- Tech stack with rationale (framework, state, persistence, fonts/icons — all self-hosted)
- Screen/view inventory
- Rough component map
- The winning concept (with design token preview)
- What's explicitly out of scope
- "Veto anything before I start"

**Do not proceed to Phase 5 until you have explicit approval.** Approval on a plan is free. Approval on a finished app is expensive.

---

## Phase 5 — SYSTEM (design tokens before components)

Extract design tokens from the winning concept image **before writing any component**.

Read the concept image carefully and pull:

| Token class | What to extract |
|---|---|
| **Colors** | Background, surface/card, primary text, muted text, borders |
| **Semantic accents** | Priority colors, status colors, interactive accent |
| **Typography** | Display/accent font + body/UI font (use @fontsource for reliability) |
| **Shape** | Card corner radius, button radius, shadow character (soft/sharp, warm/cool) |
| **Signature detail** | The one thing that makes it *that* concept (tape strip, grain, glow, etc.) |

Write all tokens as CSS custom properties in one `theme.css` file. This is the single source of styling truth — every component references tokens, never hard-coded values. This is what makes the whole thing feel coherent.

```css
/* [CONCEPT NAME] — extracted from concept image
   Background: #xxx  |  Surface: #xxx  |  Text: #xxx  |  Accent: #xxx
   Radius: Npx card / Npx pill  |  Shadow: description
   Display font: X  |  Body font: Y  |  Signature detail: Z
*/
:root {
  --bg: #xxx;
  --surface: #xxx;
  --ink: #xxx;
  /* ... */
}
```

---

## Phase 6 — BUILD

Build against the frozen types and token system. For non-trivial scope (3+ distinct concerns), use **Hive** (multi-agent): write a shared contract first, then parallel Sonnet sub-agents each owning one component area, then an integration pass.

**Key rules:**
- All Hive sub-agents: Sonnet (spawned via the Agent tool, which the harness pins to Sonnet 4-6).
- The shared contract is the ONLY source of truth — every agent gets it in full.
- Frozen files (types, theme, config): written once by the foundation agent, not touched by component agents.
- Integration agent: wires components, fixes TypeScript errors, verifies the build passes.
- Single-port server (serves both built static + API on one process) for reliability.
- Persistence: atomic writes + rolling backups — data must survive server restart.

For small scope (1–2 concerns), a single Sonnet agent is fine. Reserve Hive for when you'd otherwise have one huge agent juggling too many things.

---

## Phase 7 — POLISH (run this checklist every time)

Polish is a finite list, not a vibe. Check every item:

- [ ] **Motion:** view transitions (no hard-cut swaps), lift/tilt on drag, panel enter/exit (no popping)
- [ ] **States:** loading state, empty states (friendly + on-brand), saving/saved indicator, hover/active/focus
- [ ] **Forgiveness:** undo-on-delete (toast) and/or confirm on destructive actions
- [ ] **Input ergonomics:** Enter submits, Esc closes, focus stays for rapid entry, sensible defaults pre-filled
- [ ] **Responsive:** define behavior at the non-primary breakpoint too (even if it just stacks)
- [ ] **Calm:** generous spacing, no pure-white glare on long-view surfaces, one dominant accent — restraint reads as premium

Every unchecked item is a thing the user will notice and ask to fix. Running the checklist now is faster.

---

## Phase 8 — PROVE (verification, not assumption)

A demo that isn't wired to real state is a lie you'll pay for later. Prove it works.

1. **Run it live:** start the server, expose the port (`/app/export-port.sh PORT`), open the URL.
2. **Screenshot every key surface** — read the images, describe what you see.
3. **End-to-end round-trip:** perform one real CRUD action via the UI (add a thing, confirm it hit disk, delete it, confirm cleanup). Report the exact before/after counts observed.
4. **Console errors:** check with the browser tool. Zero is the bar.

**Definition of Done (gate before saying "done"):**
- Visually matches the chosen concept (tokens used everywhere)
- Polish checklist fully passed
- Server running, all routes 200
- No console errors on load
- Persistence proven by an observed round-trip
- Every key screen seen and described from a real screenshot

Report this evidence explicitly. Don't say "it should work" — say what you observed.

---

## Phase 9 — HAND OFF

End every beautiful build with:
- The live URL
- How to restart if the sandbox sleeps (`cd <dir> && npm start` or equivalent)
- Where data lives and how it persists
- What's still open / what's next
- Honest report of anything that didn't fully work

---

## Decision heuristics (use throughout)

- **Unsure about a consequential fork?** Ask (option-style). **Unsure about a trivial default?** Pick it, say it out loud, move on. Never silently guess anything that branches what you build.
- **Aesthetics:** show images, not adjectives. Words are lossy.
- **Structure:** name the tension first. No tension found? Ask more questions.
- **Types and tokens:** decide once, write once, freeze, reference everywhere.
- **Reliability:** fewer moving parts beats clever. A thing that's always up beats a thing that's elegant but fragile.
- **"Done":** is a claim you prove with a screenshot and a round-trip — not a belief.

---

## Anti-patterns — how one-pass builds die

| Anti-pattern | Why it kills the one-pass | Fix |
|---|---|---|
| Coding before the look is chosen | You'll rebuild the UI once they see it | Concept images → shortlist first |
| Open-ended "how do you want it?" questions | Pushes thinking back, yields vague answers | Option-based questions with recommendations |
| Copying a layout that "looks like" the genre | Structure won't fit *this* tension | Derive IA from the central tension |
| Hard-coded colors/spacing per component | Incoherent, impossible to retheme | Tokens in one theme file, frozen |
| "It should work" without running it | Verification gap → silent breakage | Live run + real round-trip + screenshots |
| Designing only the happy path | Empty/error/loading states feel unfinished | States are items on the polish checklist |
| Big build as one undifferentiated blob | Loses coherence, slow, errors cascade | Shared contract → parallel workstreams → integration |
| Starting Phase 6 before Phase 4 approval | Plan was never vetoed — surprises in review | Always get an explicit yes on the plan |
