---
name: contex-management
description: "Use at session start when CONTEX.md exists, or whenever the user shares background, communication style, tone, brainstorming preferences, or asks to create or update CONTEX.md without duplicating AGENTS.md, specs, or ADRs."
---

# CONTEX.md Management

Maintain `CONTEX.md` as the single home for **how to collaborate with the human** so every fresh agent immediately matches their background, communication style, tone, and planning workflow.

## 1. Boundary Rule (One Rule, One Home)

`CONTEX.md` owns **collaborator context only**. Never duplicate content owned by other project docs:

| Belongs in `CONTEX.md` | Belongs Elsewhere (Link, Never Copy) |
| :--- | :--- |
| Technical background & unfamiliar domains | Stack, folder layout, code/test rules → `AGENTS.md` |
| How to explain concepts (analogies, jargon rules, code snippets) | Step-by-step human tool/editor checklists → Human Guide / `CONTRIBUTING.md` |
| Tone, humor preservation, faithfulness / no-invention rules | Product/game design & mechanics → Proposal / `openspec/specs/` |
| Brainstorming, planning & doc-structuring preferences | Architecture decisions → ADRs (`adr-management` / `adr-generator`) |
| High-level human vs. AI ownership boundary | Multi-step agent procedures → `.agents/skills/*/SKILL.md` |

## 2. When to Use / When Not

- **Read on session start:** Whenever `CONTEX.md` exists, read it alongside `AGENTS.md` before interviewing, explaining, planning, or editing docs.
- **Create:** When initializing a project for agentic work or when no `CONTEX.md` exists and the user requests collaborator onboarding.
- **Update:** Whenever the user corrects your jargon level, tone, sanitizing, detail level, or scope discipline, or shares new personal constraints/preferences for how they work with agents.
- **Do not use for:** Codebase rules (`agents-docs-sync`), architecture decisions (`adr-generator` / `adr-management`), or feature behavior (`openspec`).

## 3. File Placement & Budget

- Check in order: root `CONTEX.md`, then `docs/CONTEX.md`, then `.docs/CONTEX.md`. Create at repo root `CONTEX.md` by default unless `AGENTS.md` names another path.
- Ensure root `AGENTS.md` includes a one-line pointer to `CONTEX.md` in its read-order section.
- Soft target: **~50–110 lines**. Keep bullets short, concrete, and high-signal to avoid context bloat.

## 4. Workflows

### Reading (Every New Session)
1. Locate and read `CONTEX.md` early in the session.
2. Adapt explanations, analogies, tone, and scope boundaries immediately to match it without announcing that you read the file.

### Creating (`CONTEX.md` Missing)
1. Extract **only directly observed facts** from the current conversation or user instructions. Never invent personality traits, preferences, or experience levels.
2. If critical collaboration preferences are unknown (e.g., technical background, jargon tolerance, explanation style, brainstorming style, human vs. AI split), run a short 3–5 question interview first.
3. Write `CONTEX.md` using the canonical sections in §5 and verify zero overlap with `AGENTS.md`, specs, and human guides.

### Updating (User Feedback or New Context)
1. **Classify first:** Confirm the insight is about *collaborating with the human* rather than a repo rule (`AGENTS.md`) or product feature.
2. **Search before editing:** Check `CONTEX.md`, `AGENTS.md`, and the human/proposal docs for existing lines or contradictions.
3. **Edit minimally:** Add, refine, or replace the bullet in its proper section. Delete superseded lines—never keep two conflicting preferences.

## 5. Canonical Structure

```markdown
# CONTEX.md — Collaborator Profile & Working Style

> Read alongside `AGENTS.md` before planning, interviewing, explaining, or structuring docs. Link project rules, specs, and human checklists instead of duplicating them.

## 1. Who You Are Working With
- Technical background, domain gaps, time/cost/model constraints.

## 2. How to Explain & Communicate
- Preferred analogies, code-example style, directness, literal question/scope rules.

## 3. How to Brainstorm, Compact & Document
- Tone preservation, strict faithfulness rules, Q&A cadence, doc-organization preferences.

## 4. Creative vs. Agentic Ownership
- High-level boundary between human-crafted personality/assets and AI-owned engineering.
```

## 6. Hard Rules & Validation

- **Never fabricate:** Record only explicit user statements or confirmed interview answers.
- **Never sanitize:** Preserve the user's preferred voice, humor, and domain framing verbatim in spirit.
- **Zero duplication check:** After every edit, re-read `CONTEX.md` and confirm no stack/architecture rule, gameplay/product spec, or Editor checklist leaked in.
- **Keep `AGENTS.md` linked:** Confirm `AGENTS.md` points to `CONTEX.md` without repeating its bullets.
