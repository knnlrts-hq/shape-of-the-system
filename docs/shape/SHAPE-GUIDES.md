# The Shape of the System — Lifecycle Guides

> The 25 tenets projected onto the lifecycle of an issue, from arrival through running in production, retrospective, and retirement. Each guide keeps the manifesto's form: a bold thesis, the failure it prevents, contrast bullets, the tension, and a question to ask. The objective never changes — only the clothes it wears.

---

## Triage

**Decide whether an issue is real, how urgently it must move, and who owns it next, spending only as much as the decision needs.**

- **Treat the report as hostile input** (IV): re-derive what actually happened from the evidence. A "data loss" report gets confirmed against the store before the on-call is paged.
- **Reproduce before you rank** (XXIV): a deterministic repro is the executable proof the problem exists. No repro, no ranking — label it unconfirmed.
- **Rank by blast radius, not by who is shouting** (IV, XIX): a silent data-corruptor outranks a cosmetic flaw no matter how loudly reported.
- **Triage on the signals you shipped** (XVIII): error rates, traces, affected-tenant counts size the issue. If you can't tell, file the observability gap as its own issue.
- **Give it one owner of record** (XXV): one named person accountable for the next move, and a title that reveals the failure mode, not the symptom.
- **Decide the disposition explicitly**: fix-now, schedule, needs-a-spike, or won't-fix — recorded with its reason so it can be reopened on new evidence.
- **Keep triage bounded** (VII): it decides _whether_, not _how_. Time-box it; hand the real work to the next phase.

> **Through-line:** Rank by what the evidence shows and how far the damage spreads, never by how loudly it was reported. Decide whether and how urgently, write down why, give it one owner, and hand the how to the phase that owns it.

---

## Planning

**Turn a fuzzy want into a bounded, owned, reversible plan an implementer can execute while ignorant of 99% of what you hold in your head.**

- **Bound the unknown before you commit** (IV): an underspecified requirement and the cross-team dependency are the hostile inputs of planning. Spike the unknowns, then estimate the knowns.
- **Anchor every fact to one owner** (II, XIV): the decision made in a meeting, the constraint living in someone's memory — each gets an authoritative source linked from the plan.
- **Write "done" once, as the contract** (III, XV): acceptance criteria at the top, so "is it done?" cannot be re-litigated at review.
- **Cap the scope** (VII): "improve performance" grows without limit. Cap it, split when the work crosses the ceiling. Delete the stale ticket.
- **Separate the decision from the doing** (XI): a design doc reviewed before a line is cut. A dry-run before the irreversible apply. Re-confirm assumptions at kickoff.
- **Sequence for reversibility** (XX): expand → contract, behind a flag, ramped. Every intermediate state runnable and rollback-able.
- **Name the failure modes in the plan, not the incident** (XIII, XIX): for each risky dependency, decide now what feature you lose and whether the fallback is designed.

> **Through-line:** Push correctness out of the planner's vigilance and into the shape of the plan — bounded unknowns, owned facts, a contract for done, a capped scope, a reversible sequence, and named failure modes.

---

## Implementing

**Build the change so the illegal state can't be built and the hostile input can't get in, and write the test that pins each move as you make it.**

- **Parse at the door** (III): turn unstructured input into a typed, constrained value once. The raw, unchecked form can't reach past the boundary.
- **Treat every trust boundary as hostile** (IV): cap body sizes before deserialising, re-derive identity from verified tokens, never trust a caller-asserted field.
- **Explicit data flow, one override point** (II): give every ambient dependency a declared seam. Hardcoded `Date.now()` with no override is a flake.
- **Locality of reasoning** (I): a reader should verify correctness by looking only at the code and its declared inputs.
- **Check-then-act is atomic or serialised** (IX): `SELECT` then `INSERT` is a race. Use `ON CONFLICT`, compare-and-swap, or serialisation.
- **Make operations idempotent** (X): key writes by a stable id so a retry doesn't corrupt.
- **Separate the decision from the effect** (XI): a pure `whichToDelete(state)` tested to death, a thin wrapper that executes the plan.
- **Bound what callers can create; release what you acquire** (VII): cap by caller-controlled growth. Close with `defer`, `with`, `try/finally`.
- **Tear down what you set up** (VIII): every listener, timer, subscription has a teardown on the correct lifecycle hook.
- **Least privilege by construction** (XVI): take the narrowest authority. A read-only connection can't drop a table.
- **Write the test first** (XXIV): pin each invariant with an executable test while the reasoning is fresh. Test the contract, not the internals.

> **Through-line:** Make the wrong thing impossible to express. The test is structure, not an afterthought. Write it first.

---

## Integrate

**Wire the change into the whole, where failures live in the join and not in any one part.**

- **Draw the graph** (Whole I): map the shared substrate (DNS, config store, identity provider) the new and old components secretly share. Check that independence claims are real.
- **Name the cross-component invariant** (Whole III): if the change spans services, where does the rule live — in a coordinator, a saga, a reconciliation sweep, or an explicit acceptance of eventual consistency?
- **Compose the control loops** (Whole IV): if the change adds a new breaker, retry policy, or autoscaler, check that it doesn't fight the existing ones.
- **Probe the path end to end** (Whole V): a green health check on each service doesn't mean the full path works. Exercise the composition before a user does.

> **Through-line:** The failures that matter live in the join. Integrate is where you find them in daylight.

---

## Reviewing

**A reading order that confirms correctness was pushed into the structure, sorted by blast radius into must-fix and consider.**

- **First pass — blast radius** (IV, XIX): can an attacker-controlled or unlucky input break this? Can one tenant's bad day spread? These are must-fix.
- **Second pass — structure** (I, III, IX): is the illegal state unrepresentable? Is the check-then-act window closed? Can a reader verify correctness locally?
- **Third pass — edge cases** (VII, VIII, XII): what are the bounds? What happens at zero, at capacity, during shutdown, on error?
- **Fourth pass — naming and clarity** (XXII): does the name reveal the load-bearing fact? Can the next reader understand this cold?

> **Through-line:** Review for structure, not for style. The question isn't "is this clever" but "can a tired person make a correct change here without holding the whole system in their head."

---

## Verify

**Prove the change actually resolves the issue and breaks nothing, in a running system, against the criteria triage and planning set.**

- **Verify against the acceptance criteria** (III, XXIV): the contract defined in planning is the yardstick. Check each criterion.
- **Test the degraded paths** (XIX): exercise the fallback before you need it. Untested degraded paths are second bugs.
- **Reproduce the original report and confirm it's gone** (triage II): the repro is the proof the issue existed and the proof it's fixed.
- **Run the end-to-end probe** (Whole V): component tests green doesn't mean the path works. Walk it like a user.

> **Through-line:** Verification is not testing — that happened in Implementing. Verification proves the change resolves the issue in a running system.

---

## Ship & Operate

**Release it so a mistake is cheap, and keep it healthy once it is live.**

- **Ship behind a flag, ramp** (XX): 1% → 100%. A bad release is a config toggle, not an emergency redeploy.
- **Watch the signals** (XVIII): error rates, latency, queue depth, retry budget. The first sign of trouble is in the metrics, not the tickets.
- **Have a rollback plan** (XX): the rollback procedure written beside the forward plan, not figured out during the incident.
- **Every deploy toggles the monitor** (XVIII): if you can't see it, you didn't ship it.
- **The on-call has a runbook** (XXV): known failure modes and their first responses, written before the page.

> **Through-line:** Ship to learn, not to pray. Make the mistake cheap by making retreat cheap.

---

## Retrospective

**After an incident or notable ship, turn what happened into a structural change, blaming the system rather than the person.**

- **Start from the structure, not the person** (I, preamble): ask "what in the shape of the system allowed this?" not "who made the mistake?"
- **Produce a structural fix**: a test, an alert, a guardrail, a deleted state, a simplified path. The output of retro is structure.
- **Feed back to triage** (loop): the structural fix becomes a new issue that enters the pipeline at triage. The lifecycle is a loop, not a line.
- **Write it down** (XIV, XXV): the timeline, the contributing factors, the fix. One source of truth for what happened.

> **Through-line:** The retrospective turns a failure into a structural change, feeds it back to triage, and closes the loop. Blame the system, improve the system.

---

## Retire

**Remove a feature, service, flag, table, or dataset so nothing that still depends on it breaks and it stays gone.**

- **Map dependents first** (Whole I): what still calls this? Check traces, not your memory.
- **Expand-then-contract the removal** (XX): deprecate → remove callers → stop writes → archive data → drop. Rollback-able at each step.
- **Clean up the flag, the cache, the quota** (XX, VII): every artefact with an expiry. The sunset written in the plan is now enforced.
- **Hard-delete where obligated** (XX): data you must destroy gets a true hard-delete path with retention policy encoded.

> **Through-line:** Removal is an issue that runs the whole pipeline. The destructive part gets the same care as the creative part.

---

## Investigate

**The mode you drop into when an unknown blocks you — a forward spike to de-risk an approach, or a backward debug to diagnose a defect.**

- **Spike: bound the unknown** (planning I): name the question, time-box the investigation, produce a decision record with a recommendation and the rejected alternatives.
- **Debug: follow the evidence, not the intuition** (XVIII): start from the signal (error rate, trace, log), not the guess. Reproduce before you hypothesise.
- **Narrow the blast radius** (XIX): isolate the failure to a component or a path before attempting a fix.
- **Exit cleanly** (XII): return to the calling phase with the unknown resolved or explicitly bounded. A spike with no output is a meeting.

> **Through-line:** Investigate is not a phase — it's a mode you enter from planning, implementing, or operating, reduce the one unknown, and return. Don't let it become a permanent state.
