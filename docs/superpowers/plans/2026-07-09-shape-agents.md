# Shape-of-the-System AGENTS.md Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create an AGENTS.md that translates all 25 tenets, 5 whole-system laws, and lifecycle guides from The Shape of the System into behavioral rules for an AI coding agent, with disclosed reference files for full expansions.

**Architecture:** AGENTS.md is the always-loaded compressed layer (~200 lines, one imperative per tenet). Three disclosed files expand each section in full: SHAPE-TENETS.md (25 tenets with tensions, examples, lineage), SHAPE-WHOLE.md (5 laws), SHAPE-GUIDES.md (lifecycle phases). The AGENTS.md summary is a derived view; the disclosed files are the single source of truth.

**Tech Stack:** Markdown files only. No code, no templates, no build step.

## Global Constraints

- All 25 tenets present in AGENTS.md as numbered imperatives (I–XXV)
- Each tenet block: bold imperative + why (failure prevented) + ask yourself (agent-adapted)
- 5 whole-system laws compressed to 1–2 lines each, named
- Lifecycle phases as one line per phase
- Token-efficient: AGENTS.md ≤ ~200 lines; disclosed files carry the weight
- No narrative storytelling, no placeholders, no multi-language code blocks
- Disclosed files are single source of truth; AGENTS.md is derived view
- Per writing-great-skills: positive steering, leading words, no negations, no no-ops

---

## File Map

| File | Role | Lines (approx) |
|------|------|---------------|
| `AGENTS.md` | Always loaded, compressed layer | ~200 |
| `docs/shape/SHAPE-TENETS.md` | Disclosed: full 25-tenet expansions | ~400 |
| `docs/shape/SHAPE-WHOLE.md` | Disclosed: 5 whole-system laws | ~200 |
| `docs/shape/SHAPE-GUIDES.md` | Disclosed: lifecycle phases | ~150 |

### Task 1: Create SHAPE-TENETS.md (Foundation)

**Files:**
- Create: `docs/shape/SHAPE-TENETS.md`

**Interfaces:**
- Consumes: Nothing (first task)
- Produces: Full expansion of all 25 tenets, referenced by AGENTS.md and future disclosed files

**Content:** For each tenet I–XXV:
- Numbered heading with the tenet name (e.g., `## I. Locality of reasoning over global cleverness`)
- The bold imperative thesis statement
- The failure it prevents (1–2 sentences)
- The tension it creates — what other tenets or forces it pulls against
- Domain-specific examples (frontend, backend, data/ML, as relevant)
- The "Ask yourself" question (adapted for an AI agent: "When you write code, ask: ...")
- Lineage line (compact, 1 line)

Each tenet should be self-contained — a reader can jump to any tenet and understand it without reading others.

- [ ] **Step 1: Write tenets I–VIII** (Locality through Tear-down)
- [ ] **Step 2: Write tenets IX–XVI** (Check-then-act through Least privilege)
- [ ] **Step 3: Write tenets XVII–XXV** (Measure through Process)
- [ ] **Step 4: Review for internal consistency** — do cross-references between tenets make sense?
- [ ] **Step 5: Commit** `docs/shape/SHAPE-TENETS.md`

### Task 2: Create SHAPE-WHOLE.md (System-Level Laws)

**Files:**
- Create: `docs/shape/SHAPE-WHOLE.md`

**Interfaces:**
- Consumes: SHAPE-TENETS.md (references tenets by Roman numeral)
- Produces: 5 laws expanded with theses, failures, tensions, examples

**Content:** For each of the 5 laws:
- Named heading (I. Draw the graph, II. Find the loop, III. Name the invariant, IV. Compose control loops, V. Probe the whole)
- The bold thesis
- The failure that lives in composition (no single component owns it)
- The tension / cost of the cure
- Domain-specific examples
- The "Ask yourself" question

- [ ] **Step 1: Write laws I–III** (Draw the graph, Find the loop, Name the invariant)
- [ ] **Step 2: Write laws IV–V** (Compose control loops, Probe the whole)
- [ ] **Step 3: Add preamble connecting to parent manifesto**
- [ ] **Step 4: Commit** `docs/shape/SHAPE-WHOLE.md`

### Task 3: Create SHAPE-GUIDES.md (Lifecycle Phases)

**Files:**
- Create: `docs/shape/SHAPE-GUIDES.md`

**Interfaces:**
- Consumes: SHAPE-TENETS.md (references tenets by number)
- Produces: 10 lifecycle phases with their theses and core moves

**Content:** For each phase (Triage, Planning, Implementing, Integrate, Review, Verify, Ship/Operate, Retrospective, Retire, Investigate):
- Phase name and its core thesis (the manifesto's one move wearing that phase's clothes)
- The objective restated for that phase
- 2–4 key moves (compressed from the full guide)
- A "through-line" one-liner

- [ ] **Step 1: Write Triage through Implementing** (4 phases)
- [ ] **Step 2: Write Integrate through Operate** (4 phases)
- [ ] **Step 3: Write Retrospective, Retire, Investigate** (3 phases)
- [ ] **Step 4: Commit** `docs/shape/SHAPE-GUIDES.md`

### Task 4: Create AGENTS.md (Always-Loaded Layer)

**Files:**
- Create: `AGENTS.md`

**Interfaces:**
- Consumes: SHAPE-TENETS.md, SHAPE-WHOLE.md, SHAPE-GUIDES.md (derives compressed view)
- Produces: The always-loaded behavioral rules for the AI agent

**Content:**
- **Preamble** (3–4 lines): Core thesis + two-term objective + conflict-resolution rule
- **25 Tenets** (4–5 lines each): Bold imperative + why + ask yourself. Agent-adapted.
- **5 Whole-system laws** (1–2 lines each): Named, with the failure.
- **Lifecycle phases** (one line each): Phase + core move.
- **Through-line**: Conflict resolution rule. 2am-reader principle. References to disclosed files.

Each tenet block format:
```
**I. Prefer locality of reasoning over global cleverness.**
A reader should verify correctness by looking only at the code and its declared inputs.
Action-at-a-distance is the biggest tax on changing code.
*Ask: to convince myself this is correct, how far from this screen do I have to look?*
```

- [ ] **Step 1: Write preamble and tenets I–VIII**
- [ ] **Step 2: Write tenets IX–XVI**
- [ ] **Step 3: Write tenets XVII–XXV**
- [ ] **Step 4: Write whole-system laws and lifecycle phases sections**
- [ ] **Step 5: Write through-line and references to disclosed files**
- [ ] **Step 6: Review**: check all 25 tenets present, cross-references consistent, ≤200 lines
- [ ] **Step 7: Commit** `AGENTS.md`

### Task 5: Final Review

- [ ] **Step 1: Verify all 25 tenets present in both AGENTS.md and SHAPE-TENETS.md**
- [ ] **Step 2: Verify cross-references between files are consistent**
- [ ] **Step 3: Token-count AGENTS.md** (`wc -l AGENTS.md`)
- [ ] **Step 4: Commit any fixes**
