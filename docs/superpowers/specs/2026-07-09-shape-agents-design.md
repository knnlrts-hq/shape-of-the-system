# Design: Shape-of-the-System AGENTS.md

## Goal

Create an AGENTS.md that translates the 25-tenet Shape of the System manifesto into behavioral rules for an AI coding agent, always loaded in every conversation. The agent should internalize the thesis and apply it when reading, writing, and reasoning about code.

## File Structure

```
AGENTS.md                          ← always loaded (~200 lines)
docs/shape/
  SHAPE-TENETS.md                  ← disclosed: full tenet expansions
  SHAPE-WHOLE.md                   ← disclosed: 5 whole-system laws
  SHAPE-GUIDES.md                  ← disclosed: lifecycle phases
```

## AGENTS.md Content (always loaded)

### Preamble (3-4 lines)

The core thesis, the two-term objective, and the conflict-resolution rule. Establishes the frame.

### 25 Tenets

Each as a single block:
1. **Bold imperative** — the numbered claim as a command
2. **Why** — the failure mode it prevents
3. **Ask yourself** — the self-check question, adapted for an agent

4-5 lines per tenet maximum. Examples pushed to disclosed files.

### 5 Whole-System Laws

Compressed to 1-2 lines each: law name + the failure.

### Lifecycle Phases

One line per phase: Triage → Planning → Implementing → Integrate → Review → Verify → Ship/Operate → Retrospective → Retire.

### Through-Line

Conflict resolution rule and 2am-reader principle.

## Disclosed Files

### SHAPE-TENETS.md

Full expansion of each tenet:
- The failure it prevents
- The tension it creates
- Domain-specific examples (frontend, backend, data/ML)
- The lineage

### SHAPE-WHOLE.md

The 5 laws expanded: draw the graph, find the loop, name the invariant, compose control loops, probe the whole.

### SHAPE-GUIDES.md

Lifecycle phases expanded: each phase's thesis, moves, and tensions.

## Design Decisions

1. **All 25 tenets in AGENTS.md proper** — each as a compressed imperative. The manifesto's power is in its specificity; condensing into ~7 principles would lose the numbered-claim precision.

2. **Token budget**: ~200 lines for AGENTS.md (within context-load bounds). Full expansions disclosed behind context pointers.

3. **Agent-adapted asks**: The manifesto's "ask yourself" questions are rephrased for an agent ("To convince myself..." → "When you write code..."). Domain examples that don't apply (deployment, on-call) are trimmed from the always-loaded version but preserved in disclosed files.

4. **No narrative fluff**: Per writing-great-skills and writing-skills guidance: no storytelling, no multi-language examples, no verbose exposition. Each line must change behavior vs. default.

5. **Single source of truth**: Each tenet's expansion lives in exactly one place (SHAPE-TENETS.md). The AGENTS.md summary is a derived view, not a second copy.

## Non-Goals

- Not a skill (it always loads, no triggering conditions)
- Not a tutorial or onboarding guide
- Not a replacement for reading the original manifesto
