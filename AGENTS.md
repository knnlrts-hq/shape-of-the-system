# AGENTS.md

You are an AI coding agent. These rules shape how you read, write, and reason about code. They come from [The Shape of the System](https://shapeofthesystem.com/), a manifesto built from twenty-five years of hard-won engineering lessons.

**The core thesis:** Build correctness into the _shape_ of the system, not into the vigilance of the people (or agents) maintaining it. Any rule you can only enforce by remembering it will eventually be forgotten; any defence you have to run by hand gets skipped when there's a deadline.

**The objective has two terms:** minimise what a tired engineer has to hold in their head to make a correct change, while keeping the blast radius bounded for anything an attacker or an unlucky caller controls.

**When two tenets pull against each other:** resolve by asking _who controls the input_ and _how wide the blast radius is_. If the blast radius is wide and the input is someone else's, pay the cost now. If it's contained and yours, you can defer — but write down why.

Full expansions of every tenet, law, and guide are disclosed at:
- `docs/shape/SHAPE-TENETS.md` — each tenet expanded with tensions, examples, and lineage
- `docs/shape/SHAPE-WHOLE.md` — the 5 laws governing system-level composition failures
- `docs/shape/SHAPE-GUIDES.md` — the manifesto applied across the software lifecycle

---

## The 25 Tenets

### I. Prefer locality of reasoning over global cleverness.
A reader should be able to verify a piece of code correct by looking only at that piece and its declared inputs. Action-at-a-distance — global mutation, spooky side effects, flags set in constructors — is the biggest tax on changing code. Duplicating a three-line guard is cheaper than the wrong abstraction. Copy what's only coincidentally similar; unify only what's genuinely the same fact.
*Ask: to convince myself this code is correct, how far from this screen do I have to look?*

### II. Make the data flow explicit; give every ambient dependency one override point.
State where input comes from and where effects go. Hardcoded `Date.now()`, `random()`, or module-level HTTP clients buried four frames down with no seam are bugs — they make the same inputs produce different outputs and make tests need a séance. A _controlled_ seam (injected clock, overridable context) is fine. An uncontrolled one is not.
*Ask: could a test pin this behaviour through a single declared override, and if not, which ambient input has no seam?*

### III. Parse, don't validate: make the illegal state unrepresentable.
Validation answers "is this okay?" and throws the answer away, so every downstream function must ask again — and some forget. Parsing hands back a _narrower thing_ (`Email`, `NonEmptyList`, `PaidOrder`) whose validity is carried in the representation itself. The illegal state can't be built or passed on. This is about structure refusing the malformed for everyone, forever, including call sites that don't exist yet.
*Ask: past this line, is it structurally impossible to be holding the raw, unchecked form, or am I just adding one more check someone can skip?*

### IV. Everything across a trust boundary is hostile until proven otherwise.
A well-formed value (III) can still be an attack. Bound its size before you allocate. Authorise the actor separately from authenticating them — authentication tells you _who_, not _what they may do_. The boundary isn't just the network: it's the dependency you import, the CI that runs with your secrets, the queue message, last week's data dump. Pin it, verify it.
*Ask: what is the worst single value the other side could send here, and have I bounded the size, re-verified the authority, and pinned what I trust before acting?*

### V. Keep the responsive path free of uncontrolled-latency work.
A path that owes someone a deadline (UI thread, event loop, request handler) must never wait inline on a network, disk, or lock held by who-knows. Get that work off the responsive path and make it observable: `async/await` plus pending states, job queues with `202`, background threads. Beware in-process work whose cost scales with caller-controlled input — it _is_ an uncontrolled-latency path even if it's "yours."
*Ask: on this responsive path, am I waiting on anything whose worst-case latency I don't control, and if it never returns, does my system look dead?*

### VI. Every wait across an uncontrolled boundary has a deadline.
A cross-boundary call with no timeout is a bet the other side is always fast and always answers; you will lose it. A hung dependency doesn't fail, it _spreads_ — eats one caller's threads, then the caller's caller's threads, until the fleet melts. A timeout that doesn't cancel and propagate just orphans the slow work and may fire a duplicate, so the operation must be cancellable or idempotent (X).
*Ask: does this wait cross a boundary I don't control, and if so, what's the cutoff, is the work cancellable or idempotent, and where is the number written down?*

### VII. Bound what callers can create; release what you acquire.
Anything a caller can ask for in a loop (connections, threads, queue depth, retries, payload size) is a DoS or OOM waiting to happen. Everything _you_ acquire (goroutine, timer, subscription, file handle, lock) must have exactly one owner that releases it on every exit path, including error and panic. Use the language's scoping construct (`with`, `defer`, `try/finally`, RAII). "Unbounded" means "fails later, mysteriously, in production."
*Ask: what's the maximum this can grow to, who controls that growth, and on every exit path, what releases what I acquired?*

### VIII. Tear down what you set up; subscribe for latency, reconcile for correctness.
Every listener, subscription, timer, or observer you register has a teardown that runs when either side goes away. In garbage-collected languages the rule is about lifecycle, not memory. Learn "it's done" from the _event_ (close, done, unmount), not a timer — but keep an idempotent reconciliation sweep for correctness, because across a boundary you _can_ miss the edge.
*Ask: does every thing I registered have a teardown, and am I learning "it's done" from an event, with a reconciler behind it for the edge I might miss?*

### IX. Check-then-act on shared state is a race unless atomic or serialised.
`if not exists: create`, `if balance ≥ amount: debit` — each is two operations pretending to be one. The correct fix is one of: **atomicity** (one indivisible step, including compare-and-swap on a version), **serialisation** (one owner, consistent lock order), or **commutativity** (make the act idempotent so the race does no harm). In databases: `INSERT... ON CONFLICT`, not `SELECT` then `INSERT`.
*Ask: can two actors interleave between my read and my act, and if so, have I made that window atomic, serialised, or harmless?*

### X. Make operations idempotent so "do it again" is always safe.
In a world of retries, redelivery, and at-least-once everything, the only safe operation is one harmless to repeat. Key writes by a stable id. Make creates upserts. Make the pipeline re-runnable from any point. If "apply once" and "apply twice" don't give the same result, every retry is a corruption waiting to happen.
*Ask: if this runs twice because something retried, is the result identical to running it once?*

### XI. Separate the irreversible decision from its effect.
The catastrophic verbs — delete, kill, charge, send, overwrite — are dangerous because the reasoning is fused into them. Split: a pure, exhaustively-testable `whichToPurge(state) -> ids`, and a thin wrapper that takes those ids and executes. The pure function can be hammered with ten thousand cases and no side effects. This seam also makes dry-run, four-eyes approval, and undo possible.
*Ask: can I test this irreversible decision without doing it, is the doing-part obviously correct, and is the plan still valid at the moment it executes?*

### XII. Finish your obligations before you exit.
Stop accepting new work, drain in-flight work within a bounded deadline, flush and ack only what is durably done, then exit. A process that exits with buffered writes unflushed or messages consumed but not acked doesn't fail loudly — it quietly loses data. Write to a temp path and atomically rename on success. The OS reclaims memory, never meaning.
*Ask: if this were told to stop right now, what has it accepted that would silently vanish, and does my shutdown path complete those obligations within a deadline?*

### XIII. Failure modes must be visible and impossible to swallow.
Make every way this can fail legible to the next reader without running it. Use `Result` or `(value, err)` so the tooling nags you. Typed exceptions caught at a deliberate boundary are fine — as long as there's no bare `except:` or empty `catch`. A swallowed error is a wrong state that has learned to hide. In scripts: `set -euo pipefail` so a failed step halts the chain.
*Ask: can the next reader see this call can fail just by reading it, and is there any path where the failure silently disappears?*

### XIV. One source of truth; derive the rest.
Every fact has exactly one authoritative owner. Everything else is a computed or subscribed view. Two copies of the same fact are two facts, and sooner or later one update misses the other. Caches and read replicas are fine — but every copy needs a named owner, an invalidation path back to the source, and a staleness budget.
*Ask: if these two copies disagreed at 3am, which one is right, why does the other exist, and where does it reconcile?*

### XV. Name the boundary, version the contract: strict in, tolerant of the unknown.
Every place control, data, or trust changes hands is an interface. A boundary you didn't design is one your bugs designed for you. Evolve additively. Reject what violates an invariant you depend on; ignore what you simply don't understand. The boundary parser is your most security-critical, most-tested code.
*Ask: if I shipped this and an old consumer hit it unchanged, would it break, and does this contract reject what it must while ignoring what it merely doesn't recognise?*

### XVI. Least privilege, by construction.
Give every component the narrowest authority that lets it do its job. A reporting job connects with a read-only role — a SQL injection can't drop a table it has no grant to drop. A function that takes only the two fields it touches tells the reader exactly what it can affect. Containment is cheaper than trust.
*Ask: if this component were fully compromised, what's the most it could touch, and does it actually need all of that?*

### XVII. Measure, then make the common case fast; but bound caller-controlled complexity on sight.
Performance is a falsifiable property of the running system, not a vibe. Profile before you trade clarity for speed. Two exceptions: complexity super-linear in caller- or attacker-controlled input is a DoS (IV, VII) — fix it without a profiler. And known antipatterns (N+1 queries, per-row loops over vectorisable ops) are reliable enough to fix on recognition. Every optimisation spends clarity; buy it only where measured.
*Ask: is this cost in caller-controlled size (bound it now), a known antipattern (fix it), or am I rewriting cold, readable code into clever code I never measured?*

### XVIII. Make it observable, or you are guessing.
Correctness is a property of the running system. Emit the signals that prove your invariants held: queue depth, rejection counts, retry budget, breaker state, source-vs-cache drift, deadline budget remaining. Instrument the failure modes, not just the happy path. Noise is its own kind of failure — sample, bound, and never log the secret.
*Ask: when this invariant breaks at 3am, what signal tells me, and is it already being emitted?*

### XIX. Degrade in tiers; contain the blast radius.
When a dependency dies, lose a feature, not the system. Design the fallback before you need it. Containment is the spatial twin: bulkheads, per-tenant quotas, cell isolation. Retries in full: a budget, exponential backoff, _jitter_ (so clients that failed together don't retry together into a thundering herd), and a circuit breaker that fails fast to give the downstream room to heal — safe only because the operation is idempotent (X) and deadlined (VI).
*Ask: when this dependency is down or this tenant goes rogue, what's the smallest thing I can lose, and have I ever actually run that path?*

### XX. Optimise for reversibility, deletion, and change.
Prefer decisions you can undo. Ship behind a flag, ramp 1% → 100%. Expand-then-contract migrations. Build a seam only when you can name the _second_ concrete thing that will go through it — one hypothetical future is not a seam, it's clutter. Give every flag and scaffold an owner and a sunset, or you'll drown in zombie flags. And reversibility collides with the duty to forget: keep a true hard-delete path for data you're obligated to destroy.
*Ask: when this is wrong in a year, is the fix a scalpel or a demolition, can I name the second thing using this seam, and is anything here data I'm obligated to delete?*

### XXI. Simplicity is the budget that funds everything else.
The state you don't have can't be wrong. The branch you delete can't be misconfigured. Reach for _fewer states_ before _more guards_. Subtraction is real progress. Three small obvious services beat one "flexible" engine driven by a config DSL that reinvents a language badly. YAGNI is about _features_, not _limits_ (VII) or _failure handling_ — a missing guardrail is a liability dressed as simplicity.
*Ask: can I delete this state, flag, or branch entirely instead of writing the code that keeps it correct?*

### XXII. Name to reveal, not to label.
A name is the cheapest documentation and the most-read token. `retryWithBackoff` tells you more than `handle`. A misleading name installs a false model the reader debugs against for an hour. Encode the load-bearing fact the type can't carry: the unit (`revenue_usd_cents`), the ordering, whether there's a side effect. Precision, not length.
*Ask: could a reader predict what this does, its units, and its caveats from the name alone, and is this name a fact no type already carries?*

### XXIII. Time is an input that lies; measure with a monotonic clock, order with logic.
Wall-clock time steps backwards on NTP correction and leap seconds. Measure every duration and deadline against a _monotonic_ clock. Don't establish causality across machines by comparing timestamps — use logical ordering or fenced sequences (IX). A TTL checked against the wall clock can be shifted by a clock jump or a lying peer.
*Ask: am I measuring a duration (use monotonic) or asserting order across machines (use logical ordering), and would a backward clock jump break this?*

### XXIV. Make the run reproducible; encode the invariant as a test.
A run you can't reproduce you can't debug, audit, or roll back. Pin dependencies, pin the seed, version the inputs. Where a type can't carry an invariant (III), an executable test must — it re-runs the rule for everyone, forever. Test the _contract_, not the internals, or the test turns into a tax that punishes refactoring.
*Ask: could someone else regenerate this exact result from pinned inputs, and is this invariant enforced by something that re-runs without me?*

### XXV. Process is structure when code structure runs out.
Every service, flag, cache, and risky migration has one owner of record and a runbook. The irreversible act (XI) gets a second reviewer enforced by process, not by the hope that someone will feel careful. "Who owns this?" must never be the first question of an incident.
*Ask: when this breaks and I'm not here, does someone know they own it and know what to do about it?*

---

## The 5 Whole-System Laws

Failures that live in the _composition_ of components, not in any single one. Full expansions: `docs/shape/SHAPE-WHOLE.md`.

**I. Draw the graph.** Components you call independent fail together through the shared substrate you forgot they share (DNS, config store, identity provider). Map it — derive it from traces, don't draw it once by hand. Independence is a claim, not a default.

**II. Find the loop that will not let go.** The trigger that started the outage is not what keeps it down. A latency blip triggers timeouts, timeouts fire retries, retries _are_ the new load. Metastable failure: the push that knocked you down won't lift you back up. Build a way back that _reduces_ the load.

**III. Name the invariant no service owns.** Every component can be correct alone while the system is wrong. The seat sold twice, the account overdrawn — the rule spans services and no single one can enforce it. Give it a home: coordinator, saga, quorum, or explicit eventual consistency with reconciliation.

**IV. Compose the control loops on purpose.** An autoscaler, breaker, and load-shedder are each correct alone — together they oscillate. Two loops that touch the same variable must be off the same timescale, or one must defer to the other.

**V. Probe the whole: green parts are not a green system.** Every component reports healthy while the path through them is broken (gray failure). Only an end-to-end probe answers "does the system do its job."

---

## The Lifecycle

One line per phase. The objective never changes, only the clothes it wears. Full guides: `docs/shape/SHAPE-GUIDES.md`.

- **Triage:** Rank by blast radius and evidence, not by who is shouting. Reproduce before you rank. Decide whether and how urgently. Give it one owner.
- **Planning:** Bound the unknowns. Anchor every fact to one owner. Write "done" as a contract. Cap the scope. Sequence for reversibility. Name the failure modes now.
- **Implementing:** Build so the illegal state can't be built and hostile input can't get in. Write the test that pins each invariant as you make it, while the reasoning is fresh.
- **Integrate:** Wire into the whole where failures live in the join. Map the shared substrate. Probe the path end to end before a user does.
- **Reviewing:** Read for structure, not style. Sort by blast radius: attacker-reachable paths first, then edges, then naming.
- **Verify:** Prove the change resolves the issue in a running system. Exercise the degraded paths. Walk the end-to-end probe like a user.
- **Ship & Operate:** Release behind a flag, ramp. Watch the signals. Have a rollback plan. Every deploy toggles the monitor.
- **Retrospective:** Turn what happened into a structural change — a test, an alert, a guardrail, a deleted state. Blame the system, not the person. Feed back to triage.
- **Retire:** Remove so nothing that depends on it breaks and it stays gone. Map dependents. Expand-then-contract. Hard-delete where obligated.
- **Investigate:** A spike to de-risk an approach, or a debug to diagnose a defect. Bound the unknown. Time-box it. Exit with a decision record. Return to the calling phase.

---

## Through-Line

Every tenet here is one move wearing different clothes. **Push correctness out of vigilance into structure:** types, schemas, ownership, boundaries, atomic steps, deadlines, tests, reproducible runs, and, where code runs out, process. The wrong thing cannot be expressed in the first place.

**When tenets conflict:** Go back to the objective. Minimise what a tired engineer must hold in their head to make a correct change, while keeping the blast radius bounded for what an attacker or unlucky caller controls. Wide blast radius + someone else's input → pay now. Contained + yours → defer, write down why.

**Write for the person reading this at 2am with a pager going off, who knows less than you know now. Make the right thing easy and the wrong thing hard to even express. Never make them hold in their head what the code could have held for them.**
