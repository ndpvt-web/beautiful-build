# Beautiful Build

A [Claude Code](https://claude.com/claude-code) skill that turns a fuzzy "build me a nice app" request into a production-grade, genuinely beautiful visual product — in one pass, with minimal rework.

## The problem this solves

Most AI-assisted builds fail in one of four predictable ways: you built the wrong thing (decisions were left implicit), you built the right thing with the wrong structure (a template got copied instead of derived from the actual problem), the structure is right but it's ugly (no real design system, just hardcoded colors sprinkled around), or it looks right in the transcript but doesn't actually work (nobody ran it for real).

This skill is a 9-phase sequence specifically ordered to kill each of those failure modes before it can compound into a rebuild.

## The 9 phases

| Phase | Kills |
|---|---|
| 0 — **Frame** the intent in one sentence | Intent mismatch |
| 1 — **Ask** every consequential decision up front, option-based | Intent mismatch |
| 2 — **Concept**: generate 6-10 diverse visual mockups before any code | Intent mismatch (aesthetics are lossy in words) |
| 3 — **Derive** the architecture from the product's central tension | Structure mismatch |
| 4 — **Plan** and get explicit approval before building | Intent mismatch |
| 5 — **System**: extract design tokens from the winning concept | Craft deficit |
| 6 — **Build** against frozen types + tokens (parallel sub-agents for real scope) | Craft deficit |
| 7 — **Polish**: run a fixed checklist (motion, states, forgiveness, responsive, calm) | Craft deficit |
| 8 — **Prove** it works live: run it, screenshot it, do a real round-trip | Verification gap |
| 9 — **Hand off**: live URL, restart instructions, what's still open | — |

The order is load-bearing. Skipping phase 2 (concept images before code) is the single most common way a "one-pass" build turns into three passes — words are lossy for aesthetics, and a 5-minute image round beats a 5-hour "I don't like the look" rebuild every time.

## Key ideas worth adopting even outside this skill

- **Option-based questions, never open-ended.** "How do you want it to look?" produces vague answers. "Pick a layout: sidebar+main / full-bleed / card-grid / editor-style" produces a decision.
- **Name the central tension before touching code.** Almost every interesting product has two forces pulling against each other (e.g. "many unrelated projects" vs "don't overwhelm me at once"). The structure IS the resolution of that tension — copying a layout that merely *looks like* the genre won't fit *this* tension.
- **Freeze the data model before building.** Write the exact types/shape once, reference it everywhere. Ambiguity in the data model multiplies downstream.
- **Polish is a checklist, not a vibe.** Motion, empty/loading/error states, undo-on-delete, input ergonomics, responsive behavior, visual calm — each is a specific, checkable item, not a feeling you either have or don't.
- **"Done" is a claim you prove.** A live URL, a real screenshot of every key screen, and an observed before/after count from an actual CRUD round-trip — not "it should work."

## Requirements

- An image-generation-capable model for the concept phase (built against an AI-gateway-style endpoint using `openai/gpt-image-2`, but any image model works — swap the endpoint).
- Whatever build stack fits the product (the skill is stack-agnostic; it dictates process, not framework).
- A way to run and expose the built app for the live-verification phase (the skill assumes a sandboxed environment with a port-export mechanism — adapt phase 8/9 to your own deploy/preview setup if different).

## Repo structure

```
SKILL.md              The full 9-phase method
evals/evals.json       3 example prompts + explicit pass/fail expectations for each phase,
                       useful as a checklist for verifying an agent actually followed the method
```

## Who this is for

Anyone using an AI coding agent to build a UI-heavy product end to end and wanting a repeatable process that front-loads decisions instead of discovering them mid-build — dashboards, kanban tools, landing pages, internal tools, anything where "looks premium AND actually works" both matter.
