# sharp-essay-sparring

A sparring gym for sharp English analytical essays.

## Purpose

Train two things in parallel:

- **Analytical thinking** — systems thinking, falsification, and ACH (Analysis of Competing Hypotheses).
- **Sharp English essay writing** — argue a clear claim, expose weak reasoning, and revise under pressure.

Each essay is a self-contained folder; `cognitive-changelog.md` carries the learning forward between essays.

## Directory Structure

```
sharp-essay-sparring/
├── README.md
├── cognitive-changelog.md
└── essays/
    └── YYYY-MM-DD-topic-slug/
        ├── prompt.md      # Phase 1A: the essay prompt / question
        ├── research.md    # self-research notes and evidence
        └── essay.md       # draft, critique, and revisions
```

## 4-Phase Workflow Cheatsheet

1. **Phase 1A — Prompt**
   Write the essay question into `prompt.md` for a new `essays/YYYY-MM-DD-topic-slug/` folder.
2. **Phase 1B — Auto-scaffold essay folder**
   Create the dated folder with `prompt.md`, `research.md`, and `essay.md`.
3. **Self-research & draft**
   Fill `research.md`, then write the first draft of `essay.md`.
4. **Phase 2 — Round 1 Red-Team Critique**
   Attack the draft: falsify claims, surface hidden assumptions, name the weakest link.
5. **Phase 3 — Round 2+ Socratic Resolution & Writing Clinic**
   Resolve the critique through Socratic questioning, then tighten prose at the sentence level.
6. **Phase 4 — Update Changelog**
   Prepend a new entry to `cognitive-changelog.md` capturing the blind spot and next focus lens.

## Context Hygiene Rules

- Always open a **fresh thread** per essay/phase.
- Attach **only** the single target `@essays/.../essay.md` file.
- Never attach the whole `essays/` folder — it burns context and pollutes reasoning.

## Recommended Git Commit Convention

| Step            | Commit message                    |
| --------------- | --------------------------------- |
| Start an essay  | `init: <slug>`                    |
| First draft     | `draft: <slug> round 1`           |
| Critique logged | `review: <slug> round 1 log`      |
| Revision        | `revise: <slug> round 2`          |
| Essay finished  | `final: <slug> complete`          |
