# The Shape of the System — 25 Tenets

> Full expansion of each tenet from the parent manifesto. For the always-loaded compressed version, see `AGENTS.md`.
> Each tenet cites its tension with other tenets by Roman numeral. Read them in any order.

---

## I. Locality of reasoning over global cleverness

**A reader should be able to verify a piece of code correct by looking only at that piece and its declared inputs.**

When understanding one function means you also have to know the call order of three others, and a flag set in a constructor, and some global that gets mutated somewhere else, then you haven't written a function — you've written a puzzle and scattered the pieces across the repo. Action-at-a-distance is the biggest tax there is on changing code, because before the reader can touch anything they have to rebuild all that invisible context in their head first. Locality is the thing that lets people (and agents) make correct changes while staying ignorant of 99% of the system.

- **Frontend:** A component that derives everything from its props and local state vs one whose behaviour depends on a `useEffect` three files away mutating shared context.
- **Backend:** A handler that reads request-scoped, explicitly-passed config vs one reaching into a process-global singleton mutated by middleware.
- **Data/ML:** A stage that declares its input schema and emits a new dataset vs one that mutates a shared dataframe in place, so stage 7's correctness depends on stage 2's side effects.

**Tension:** DRY and single source of truth (XIV) push back here. Inlining everything so each unit stands on its own ends up duplicating logic that then drifts apart. Resolve it by scope: keep _control flow and invariants_ local, but let _named, owned_ shared facts live somewhere else as long as the dependency is explicit. Duplicating a three-line guard is cheaper than the wrong abstraction. Copy what's only coincidentally similar; unify only what's genuinely the same fact.

**When you write code, ask:** To convince myself this is correct, how far from this screen do I have to look?

> *Lineage:* local reasoning / frame rule [O'Hearn, Reynolds & Yang 2001]; information hiding [Parnas 1972]; coupling and cohesion [Constantine et al. 1974]; the wrong abstraction [Metz 2016]; DRY [Hunt & Thomas 1999]

---

## II. Make the data flow explicit, and give every ambient dependency one override point

**Show where state comes from and where effects go; an ambient dependency with no declared override is a bug you can't see yet.**

Globals, mutable module state, and `now()` and `random()` in particular, pulled out of the ether, make behaviour depend on things that aren't in the call. The same inputs give you different outputs and the tests need a séance to reproduce anything. The rule is _not_ "pass everything as an argument" — threading a clock and an RNG down through forty layers is its own kind of parameter soup. The rule is that every ambient dependency has exactly one declared seam a test can actually reach: an injected default, an overridable context, a virtual clock. A _controlled_ seam is fine. An _uncontrolled_ `Date.now()` buried four frames down with no override is the bug. This is the precondition for both locality (I) and any honest test at all.

- **Testing/backend:** A function reachable via an injected `clock` and `httpClient` is reproducible; a hardcoded `Date.now()` and a module-level client deep inside is a flake you'll chase for days.
- **Frontend:** Prefer props and explicit stores to deeply-nested implicit context; one-way data flow exists so you can answer "why did this re-render?"
- **Scripting/glue:** Pass config and paths as arguments, not via a mutated environment variable a reader has to hunt for.

**When you write code, ask:** Could a test pin this behaviour through a single declared override, and if not, which ambient input has no seam?

> *Lineage:* dependency injection [Fowler 2004]; seam [Feathers 2004]; test double / virtual clock [Meszaros 2007]; one-way data flow [Facebook 2014]; referential transparency [Quine 1960]

---

## III. Parse, don't validate: make the illegal state unrepresentable

**Turn unstructured input into a typed, constrained value once at the door, so the bad shape can't be built or passed on.**

Validation answers "is this okay?" and throws the answer away, so every later function has to ask again, and some of them forget. Parsing answers "what is this, exactly?" and hands back a _narrower thing_ (an `Email`, a `NonEmptyList`, a `PaidOrder`) whose validity is carried in the representation itself. This tenet is purely about _shape_: structure refuses the malformed for everyone, forever, including the call sites that don't even exist yet.

- **Backend/types:** Separate `UnvalidatedInput` and `ValidatedInput` so an unvalidated value physically cannot reach the database call; the boundary cross is the function that changes the type.
- **Frontend:** Model UI as a discriminated union (`loading | error | loaded(data)`) so "spinner showing and stale data rendered" is literally untypeable, instead of three booleans encoding five nonsense states.
- **Databases:** A `NOT NULL`, a `CHECK`, a foreign key, a partial unique index. The schema refuses the bad row for every writer, including the migration script and the intern at a `psql` prompt.

**Tension:** In Python, JS, Bash, or a notebook the compiler won't carry this for you, and even in strong type systems you can build a cathedral of phantom types nobody can read. The principle survives, demoted to a single chokepoint everything funnels through — still better than forty scattered checks, which beat a comment. For tabular data there are no per-cell types, so assert a schema once at ingestion and quarantine bad rows.

**When you write code, ask:** Past this line, is it structurally impossible to be holding the raw, unchecked form, or am I just adding one more check someone can skip?

> *Lineage:* parse, don't validate [King 2019]; make illegal states unrepresentable [Minsky 2010]; type-driven development [Brady 2017]; correct by construction [Dijkstra 1976]

---

## IV. Everything across a trust boundary is hostile until proven otherwise

**A well-formed value can still be an attack; bound its size before you allocate, and authorise the actor separately from authenticating them.**

Tenet III makes the value well-formed. Tenet IV guards the things a type can't encode: crashing on malformed input is a free DoS; allocating in proportion to a size the attacker picks is the 2 GB JSON body that parses fine and then kills your heap; trusting an identity the request merely asserts is privilege escalation. Authentication tells you _who_; it says nothing about _what they may do_. The boundary is the socket, the form field, the queue message, last week's data dump, a sibling service, **and the dependency you import and the CI that runs with your secrets.** A library runs with your privileges, a build job runs with your keys, and the code you didn't write but shipped is still code you shipped. Pin it and verify it.

- **Web/backend:** Cap body size and array lengths before deserialising; re-derive identity from the verified token, never from a `userId` in the payload; client-side validation is UX, not security.
- **Supply chain:** Lockfiles with checksums, signature verification, a minimised dependency surface (XXI), and least privilege (XVI) on the build. A typosquat is a boundary crossing, not a convenience.
- **Embedded/ML:** Clamp every reading off the bus to a physical range before it reaches actuator maths; quarantine the row whose null-rate violates the schema rather than NaN-poisoning a model.

**Tension:** Re-validating at every internal hop is tenet III's anti-pattern, and zero-trust between your own in-process functions buys clutter for no reduction in threat. Bound the trust boundary deliberately: validate and parse once at each real crossing (process edge, deserialisation point, privilege change) and carry the parsed type inward.

**When you write code, ask:** What is the worst single value, or the worst package, the other side could send here, and have I bounded the size, re-verified the authority, and pinned what I trust before acting on it?

> *Lineage:* trust boundary [Swiderski & Snyder 2004]; all input is evil [Howard & LeBlanc 2002]; authn vs authz [Lampson 1971]; STRIDE [Kohnfelder & Garg 1999]; least privilege [Saltzer & Schroeder 1975]

---

## V. Keep the responsive path free of uncontrolled-latency work

**A path that owes someone a deadline must never wait inline on work whose completion depends on a party you don't control.**

A UI thread, an event loop, a request handler, a game frame, a scheduler tick — each one is a heartbeat with a deadline it owes. The instant it synchronously calls a slow network, a disk, or a lock held by who-knows, its responsiveness is hostage to a stranger's worst day. Get that work off the responsive path and make it observable: `async/await` plus a pending state in a UI; a job queue and a `202` in a service; an off-thread load in a game loop; a background process in a script, so the one thread a human is watching never goes dark.

- **Frontend:** Hand a heavy parse to a Web Worker and render a pending state; a synchronous `fetch` or a data-dependent 200 ms sort on the main thread freezes scroll and input.
- **Backend:** Enqueue the third-party call or the transcode, return `202`, surface "queue full" as a `503`. Don't tie your tail latency to their bad day.
- **Scripting/data:** A long step belongs in a background job or a separate stage, not inline where the user stares at a dead terminal.

**Tension:** A queue absorbs bursts, not sustained overload. Under sustained load a deep buffer just delays the rejection and fills up with already-dead work. Pair it with deadline-aware shedding. Watch out for the data-dependent case — in-process work whose cost scales with input you don't bound _is_ an uncontrolled-latency path even though it's "yours."

**When you write code, ask:** On this responsive path, am I waiting on anything whose worst-case latency I don't control, and if it never returns, does my system look dead?

> *Lineage:* don't block the event loop [Node.js]; 16 ms frame budget [Irish & Lewis 2015]; tail latency [Dean & Barroso 2013]; backpressure [Reactive Streams 2015]

---

## VI. Every wait across an uncontrolled boundary has a deadline

**A cross-boundary call with no timeout is a bet that the other side is always fast and always answers; you will lose it.**

Scope this to waits that cross a boundary you don't control: a network, an IPC, a lock you don't own. A hung dependency without a deadline doesn't fail, it _spreads_. It eats the caller's threads, then the caller's caller's threads, until one slow database melts the whole fleet. A deadline turns an unbounded hang into a bounded, observable error. But a deadline only protects you from a _hung_ dependency, not from a _slow-but-progressing_ one — a six-hour training run needs progress, heartbeat, and cancellation, not a wall-clock cutoff.

**A timeout that doesn't cancel and propagate just orphans the slow work and may fire a duplicate**, so a deadline is only safe when the operation is cancellable or idempotent (X) on retry.

- **Distributed systems:** Propagate a deadline through the call chain, so a 5 s edge budget isn't spent waiting on a service that itself waits 30 s.
- **Databases:** Set `statement_timeout` and connection-acquisition timeouts; one runaway query must not hold a pool slot forever.
- **Data/ML (the exception):** A legitimately long batch job gets cancellation and a progress signal, not a deadline that murders correct work at hour five.

**When you write code, ask:** Does this wait cross a boundary I don't control, and if so, what's the cutoff, is the work cancellable or idempotent if it fires, and where is the number written down?

> *Lineage:* timeouts / Fail Fast [Nygard 2007]; cascading failure & deadline propagation [Ulrich 2016]; deadline vs timeout [Sheehy 2015]; idempotent retry-safety [RFC 7231]

---

## VII. Bound what callers can create; release what you acquire

**Every resource has a ceiling, and everything you acquire has exactly one owner that releases it on every exit path, including error and panic.**

Anything a caller can ask for in a loop (connections, threads, queue depth, retries, cache keys, recursion, payload size) is a DoS or an OOM waiting to happen. And anything _you_ go and acquire (a goroutine, a timer, a subprocess, a subscription, a file handle, a lock) is an orphan-in-waiting unless something releases it. In garbage-collected and scripting languages the runtime reclaims _memory_ and nothing else: a subscription, timer, subprocess, file handle, or lock is still yours to release by hand. Use the language's scoping construct where there is one (`with`, `defer`, `try/finally`, RAII). "Unbounded" is just a synonym for "fails later, mysteriously, in production."

- **Backend:** A fixed pool with a wait-or-reject policy degrades into `503`s; unbounded connection or thread creation per request turns a spike into a death spiral.
- **Data/ML:** Cap batch size and parallelism, or one skewed key OOMs the cluster; cap retries with backoff or a flaky upstream becomes a self-inflicted DDoS.
- **Mobile/frontend:** An unbounded image cache is an OOM kill; a timer or listener registered on mount and not torn down on unmount leaks the screen the user already left.

**Tension:** Not every list needs a configurable max today, and premature limits become wrong limits. Ask _who controls the growth_. If it's caller-driven, external-input-driven, or unbounded-by-time, it always gets a ceiling. The twelve months of the year do not.

**When you write code, ask:** What's the maximum this can grow to, who controls that (me or my caller), and on every exit path, what releases what I acquired?

> *Lineage:* RAII [Stroustrup 1994]; bound the unbounded [Nygard 2007]; cap retries with backoff+jitter [Brooker 2015]; GC reclaims memory not external resources [Bloch 2001]

---

## VIII. Tear down what you set up; subscribe for latency, reconcile for correctness

**Every subscription, listener, or handle you register has a teardown that runs when either side goes away, and prefer the event over the timer, except where the event is silence.**

A cache, a registry, an observer will routinely outlive the thing it references. In a garbage-collected language the rule is about lifecycle, not memory: clean up the listener on unmount, or it goes on firing callbacks into a thing that no longer exists. In manual-memory languages (Rust, C++) hold weak where the watcher survives the watched disappearing, and hold strong-with-explicit-teardown where it doesn't. And learn that something is finished from the _event_ (a close, a done, an unmount) rather than from a clock.

- **Frontend:** A listener set up on mount and removed on unmount; the missing cleanup keeps a dead component alive and updating.
- **Distributed/backend:** Subscribe to the close event for latency, but keep an idempotent (X) reconciliation sweep for correctness — across a boundary you _can_ miss the edge.
- **Mobile/embedded:** Detect "DMA done" from its completion interrupt, not a status-bit poll.

**Tension:** Events are sharp but lossy. When completion is _absence_ (a crash, a hang emits no event), a timer or heartbeat is the only signal you'll get. So subscribe for latency, but keep a level-triggered, convergent reconciler for correctness. Poll where the truth is silence and subscribe everywhere else.

**When you write code, ask:** Does every thing I registered have a teardown, and am I learning "it's done" from an event, with a reconciler behind it for the edge I might miss?

> *Lineage:* edge vs level-triggered [Hockin 2017]; self-stabilisation [Dijkstra 1974]; effect cleanup on unmount [React 2019]; strong/weak refs [Apple 2011]

---

## IX. Check-then-act on shared state is a race unless it's atomic or serialised

**If two actors can interleave between your check and your act, the check is a guess.**

`if not exists: create`, `if balance ≥ amount: debit`, "reserve the last seat": every one of these is two operations pretending to be one. This only bites where two actors can _actually_ interleave — concurrent requests, multiple workers, overlapping cron runs. The correct fixes come in three families: **atomicity** (one indivisible step, including optimistic compare-and-swap on a version, then retry), **serialisation** (one owner, or a consistent lock order), or **commutativity** (make the act idempotent so the race does no harm).

- **Databases:** `INSERT... ON CONFLICT` or a unique constraint, not `SELECT` then `INSERT`; `UPDATE... WHERE balance >= amount` checking rows-affected, not read-modify-write.
- **Distributed systems:** A compare-and-swap or a fenced lease, not "read the flag, then take the lease."
- **Frontend/scripting:** Disable on submit or dedupe by request id, or two rapid clicks double-charge.

**When you write code, ask:** Can two actors actually run this between my read and my act, and if so, have I made that window atomic, serialised, or harmless?

> *Lineage:* check-then-act / TOCTOU [McPhee 1974]; atomicity [Härder & Reuter 1983]; compare-and-swap [IBM System/370]; fenced lease [Kleppmann 2016]

---

## X. Make operations idempotent so "do it again" is always safe

**In a world of retries, redelivery, and at-least-once everything, the only safe operation is one that's harmless to repeat.**

Where IX is about _concurrent_ interleaving of one logical attempt, X is about _sequential_ re-delivery of the same attempt: the lost ack, the redelivered message, the double-click, the job re-run after a crash. If "apply once" and "apply twice" don't give the same result, then every retry becomes a corruption. Key your writes by a stable id, make creates upserts, and make the pipeline re-runnable from any point.

- **Backend:** An idempotency key on payment and order creation returns the original result on retry instead of charging twice.
- **Data/infra:** A Terraform run or a batch job you can re-execute to the same end state recovers from a half-finished run by just running it again, with no forensic cleanup.
- **Distributed/messaging:** Consumers dedupe by message id, so at-least-once delivery behaves like exactly-once where it counts.

**Tension:** Idempotency keys, dedupe tables, and reconciliation are real machinery. Don't build it for a read that's genuinely safe to repeat. Spend it where a repeat mutates money, state, or the outside world.

**When you write code, ask:** If this runs twice because something retried, is the result identical to running it once?

> *Lineage:* idempotent [Peirce 1870]; idempotency key [Leach 2017]; at-least-once delivery [Birrell & Nelson 1984]; Two Generals [Gray 1978]

---

## XI. Separate the irreversible decision from its effect

**Make "should we / which ones" a pure, exhaustively-testable function that returns a plan; make the doing a thin wrapper that only executes the plan.**

The catastrophic verbs — delete, kill, charge, send, overwrite, launch — are dangerous mostly because the reasoning is fused right into them. A `delete()` that works out what to delete while it's deleting can't be tested without something actually getting deleted. Split them. A pure `whichRowsToPurge(state) -> ids` can be hammered with ten thousand cases and no side effects at all, and the wrapper that takes those ids and runs `DELETE` is small enough to read in one breath. This seam is also what makes dry-run, four-eyes approval, and undo possible.

- **Backend/billing:** `decideCharge(cart) -> ChargeIntent` is property-tested to death; the gateway call merely realises a fully-formed, idempotent (X) intent.
- **Data engineering:** The job computes the diff as a reviewable manifest, logs it, dry-runs it; a separate trivial step applies the approved plan.
- **Infra/scripting:** `terraform plan` then `apply`; the `find -delete` one-liner that fuses choosing and deleting is how you erase the wrong directory at 2am.

**Tension:** The plan goes stale — a TOCTOU window (IX) — because the plan was computed against a snapshot the effect may no longer match. Close it: pin the plan to a state version and re-check at apply (compare-and-swap on the version), or make the effect conditional on the precondition still holding.

**When you write code, ask:** Can I test this irreversible decision without doing it, is the doing-part obviously correct, and is the plan still valid at the moment it executes?

> *Lineage:* functional core, imperative shell [Bernhardt 2012]; command-query separation [Meyer 1988]; plan/apply [HashiCorp 2014]; property-based testing [Claessen & Hughes 2000]

---

## XII. Finish your obligations before you exit

**Stop accepting new work, drain or hand off in-flight work within a bounded deadline, flush and ack only what is durably done, then exit.**

Shutdown isn't the absence of work. It's the last work you owe, and the one most likely to get skipped. A process that exits with buffered writes unflushed, or messages consumed but not acked, or requests dropped halfway through a handshake, doesn't fail loudly — it quietly loses whatever someone downstream was counting on. The OS reclaims memory, never meaning. Write to a temp path and atomically rename on success, so a half-written file never gets mistaken for a finished one.

- **Backend:** On `SIGTERM`, stop the listener, drain in-flight requests within a grace window, close the pool, _then_ exit.
- **Scripting/data:** The killed script leaves a complete file or nothing: temp-write-then-rename, and a signal trap that removes partials. Commit the stream offset only _after_ the record is durably written.
- **Mobile/embedded:** Flush unsaved state on background or low battery; the OS may kill you without a second warning.

**Tension:** Unbounded graceful drain is its own kind of hang. Bound the drain with a deadline (VI), then force-exit.

**When you write code, ask:** If this were told to stop right now, what has it accepted that would silently vanish, and does my shutdown path complete those obligations within a deadline?

> *Lineage:* graceful drain [Envoy 2017]; atomic temp-then-rename [POSIX]; write-ahead log [Gray 1978]; durability / ACID [Härder & Reuter 1983]; crash-only [Candea & Fox 2003]

---

## XIII. Failure modes must be visible and impossible to swallow

**Make every way this can fail legible to the next reader without running it, and handle failure where the context to decide lives; the sin is the silent swallow.**

When a failure is an invisible exception tunnelling up through ten frames, the reader sitting in any one of those frames can't see what might blow up beneath them, so handling turns into guesswork and the happy path becomes a lie. Make failure visible and impossible to ignore. Use a `Result` or `(value, err)` where you have them, so the tooling nags you to handle the case. Typed exceptions caught at a deliberate boundary count too — as long as there's no bare `except:` or empty `catch`. A swallowed error is a wrong state that has learned to hide.

- **Backend / Go-style:** `(value, err)` forces the caller to confront failure at the call site, where the context to handle it lives.
- **Frontend:** A fetch returning `{ ok } | { error }` lets the component render the error state by design.
- **Scripting/glue:** `set -euo pipefail` so a failed step halts the chain; the default (a failed command ignored while the script charges on) is the trap.

**Tension:** Fail-fast and degrade (XIX) want opposite things. Choose by blast radius: abort where a wrong result silently propagates, degrade where staying up with less is the lesser harm.

**When you write code, ask:** Can the next reader see this call can fail just by reading it, and is there any path where the failure silently disappears?

> *Lineage:* errors-as-values [Pike 2015]; Result/Either [Moggi 1991]; swallowed-error anti-pattern [Howard & LeBlanc 2002]; fail fast [Shore 2004]

---

## XIV. One source of truth; derive the rest

**Every fact has exactly one authoritative owner; everything else is a computed or subscribed view.**

The same fact stored in two places is two facts, and sooner or later one update misses the other. Not if, when. The cache that drifts from the rows it's meant to count, two denormalised columns, two services each holding a writable copy of "the user's plan" — every one of those is a future bug where the system holds two beliefs at once. Pick the owner, derive everything downstream from it, and make the derivation cheap enough that you're never tempted to cache a second copy.

- **Databases:** The normalised table is truth; a materialised view is a derivation the database keeps honest.
- **Frontend:** Server state is the source; the client cache is a _derived_ view with explicit invalidation, not a parallel kingdom of truth you sync by hand.
- **Distributed/config:** One service owns each entity; others hold read replicas or projections clearly marked as derived.

**Tension:** Declared divergence is fine; undeclared is the bug. Caches and read replicas are deliberate, valuable duplications. An optimistic update or an in-progress form draft is _meant_ to be temporarily "wrong." So the rule isn't "never copy." Every copy needs a _named owner_, an _invalidation path_ back to the source, and a _staleness budget_.

**When you write code, ask:** If these two copies disagreed at 3am, which one is right, why does the other exist, and where does it reconcile?

> *Lineage:* single source of truth / DRY [Hunt & Thomas 1999]; client cache as derived view [Linsley 2020]; cache invalidation is hard [Karlton 1996]

---

## XV. Name the boundary, version the contract: strict in, tolerant of the unknown

**Every place control, data, or trust changes hands is an interface; declare it on purpose, and evolve it without breaking consumers you can't force to upgrade.**

A boundary you didn't design is one your bugs designed for you. When a module reaches into another's internals, when a service trusts an undocumented header, when the ORM table shape leaks into the public JSON, you've got an implicit contract nobody can see, test, or change safely. Contracts live in _time_ — clients persist, events sit in queues, and mobile apps you can't force-upgrade keep sending last year's payload. Evolve additively, give every deprecation a window, and settle the strict-vs-tolerant question: **reject what violates an invariant you depend on; ignore what you simply don't understand.**

- **Backend/API:** The public response is a contract pinned by a test that fails the instant a refactor drops a field; add fields, never repurpose them.
- **Distributed/data:** A wire or event schema evolves with tolerant readers and forward/backward compatibility (Avro, Protobuf rules) — a consumer on old code is not a bug, it's Tuesday.
- **Mobile:** The server serves clients three versions back; "everyone updates" is a wish, not a deployment strategy.

**When you write code, ask:** If I shipped this and an old consumer hit it unchanged, would it break, and does this contract reject what it must while ignoring what it merely doesn't recognise?

> *Lineage:* Postel's robustness principle [Postel 1980], reconsidered [Allman 2011]; tolerant reader [Fowler 2011]; Hyrum's Law [Wright 2012]; schema evolution [Kleppmann 2012]

---

## XVI. Least privilege, by construction

**Give every component the narrowest authority that lets it do its job, so a bug or breach is contained by what it was never granted.**

Authority you hand out is authority that can be misused — by an attacker who compromises the component, by a bug that does the wrong thing with full power, or by some future caller who never knew the power was there. This is the runtime sibling of "make over-reach unrepresentable" (III): containment is cheaper than trust. A function that takes only the two fields it touches, rather than the god-object, tells the reader exactly what it can affect.

- **Backend:** The reporting job connects with a read-only role, so a SQL injection in it cannot drop a table it has no grant to drop; scope tokens short and narrow.
- **Cloud/infra:** A function scoped to one bucket can't exfiltrate the others when a dependency is compromised. Broad `*` IAM is the difference between an incident and a catastrophe.
- **Frontend:** An iframe with a tight `sandbox` and a `Content-Security-Policy` gives third-party code exactly the powers you grant and not one more.

**When you write code, ask:** If this component were fully compromised or simply buggy, what's the most it could touch, and does it actually need all of that?

> *Lineage:* least privilege [Saltzer & Schroeder 1975]; capability [Dennis & Van Horn 1966]; OAuth scopes; god-object counterexample [Riel 1996]

---

## XVII. Measure, then make the common case fast, but bound the unbounded without a profiler

**Performance is a falsifiable property of the running system, not a vibe; profile before you trade clarity for speed, except for complexity in caller- or attacker-controlled size, which is a correctness bug you fix on sight.**

The `O(n²)` that's instant on dev data melts at production scale, and the per-row round-trip (the N+1 query, the chatty RPC) is the most common latency-and-cost disaster in software. Your intuition about _where_ the time goes is usually wrong on cold or unfamiliar paths, so measure first. But two carve-outs override "measure first": complexity super-linear in caller-controlled input is a DoS (IV, VII), not a tuning question; and some antipatterns are reliable enough to fix on recognition (N+1, per-row loop over vectorisable op).

- **Databases/backend:** Batch the N+1 `SELECT` into one query with a join or `IN`; the innocent-looking loop is 500 round-trips per request.
- **Data/ML:** Vectorise or push the filter into the engine instead of a per-row Python loop: hours vs seconds.
- **Game/embedded:** Lay out data for cache locality and amortise allocation out of the hot loop.

**Tension:** Every optimisation spends clarity. Buy it only where a profiler proved you must, and keep the cold 95% legible, because that's where the next bug hides. Throughput is money.

**When you write code, ask:** Is this cost in caller-controlled size (then bound it now, no profiler) or a known antipattern (then fix it), or am I rewriting cold, readable code into clever code I never measured?

> *Lineage:* premature optimisation [Knuth 1974]; make the common case fast [Hennessy & Patterson 1990]; N+1 [Fowler 2002]; algorithmic-complexity DoS [Crosby & Wallach 2003]

---

## XVIII. Make it observable, or you are guessing

**Correctness is a property of the running system; emit the signals that prove your invariants held, and instrument the failure modes, not just the happy path.**

You will not debug a partial failure from a stack trace, because often there isn't one: there's a latency cliff, a rising error _rate_, a queue depth creeping up, a retry budget quietly draining, a silent fallback nobody noticed for a week. Observability is the verification layer — the thing that makes every other tenet checkable in production rather than just intended back in review. Queue depth (V, VII), rejection and retry counts (VI, XIX), breaker state (XIX), source-vs-cache drift (XIV), deadline budget remaining (VI). And this is not "log everything," because noise is its own kind of failure.

- **Backend/distributed:** A trace id running through every hop turns "it's slow somewhere" into "it's slow _here_."
- **Data/ML:** Track records-in vs records-out, freshness/lag, and prediction drift — the model didn't throw anything, it just quietly got worse.
- **Frontend/embedded:** Real-user monitoring and client error reporting show you the crash on the device you'll never `ssh` into.

**Tension:** Telemetry is itself an unbounded resource (VII) with a cost and a leak risk: sample it, bound it, and never log the secret.

**When you write code, ask:** When this invariant breaks at 3am, what signal tells me, and is it already being emitted?

> *Lineage:* observability [Bourgon 2017]; three pillars; distributed tracing [Sigelman et al. 2010]; RED [Wilkie 2015], USE [Gregg 2012]; alerts must be actionable [Ewaschuk 2013]

---

## XIX. Degrade in tiers; contain the blast radius

**When a dependency dies, lose a feature, not the system, and make sure one tenant's bad day isn't everyone's.**

This tenet owns the retry lifecycle the others defer to. What separates an incident from an outage is whether the failure stays _contained_. A recommendations service falling over should give you a page without recommendations, not a `500`. Design the fallback before you need it. Containment is the spatial twin: bulkheads, per-tenant quotas, separate pools, and cell isolation make sure a poisoned input or greedy customer can't take down the shared substrate. **Retries in full:** a budget, exponential backoff, _jitter_ so clients that failed together don't retry together into a thundering herd, and a circuit breaker that fails fast to give the downstream room to heal — only safe because the operation is idempotent (X) and the wait was deadlined (VI).

- **Frontend:** An error boundary around a widget shows a fallback for that widget while the rest of the app keeps working, instead of white-screening the whole thing.
- **Distributed systems:** Bulkhead thread pools per dependency; a breaker plus jittered backoff turns a blip into graceful degradation.
- **Data/ML:** If the live feature store is down, serve a cached or default feature vector and a slightly worse prediction instead of erroring the request.

**Tension:** An untested degraded path is just a second bug waiting for the worst moment. Build the tiers you'll actually exercise, and rehearse them.

**When you write code, ask:** When this dependency is down or this tenant goes rogue, what's the smallest thing I can lose, and have I ever actually run that path?

> *Lineage:* circuit breaker, bulkheads, fail fast [Nygard 2007]; graceful degradation [Beyer et al. 2016]; blast radius & cell isolation [AWS 2019]; backoff + jitter [Brooker 2015]

---

## XX. Optimise for reversibility, deletion, and change

**Prefer decisions you can undo; build a seam only when you can name the _second_ concrete thing that will go through it.**

Software is in motion. The code you write will be wrong about _something_, and the only real question is how expensive being wrong turns out to be. Reversibility at deploy time — feature flags, expand-then-contract migrations, canary deploys with auto-rollback, soft deletes — lets you ship into reality, watch (XVIII), and back out again without ceremony. Reversibility at build time — a vendor behind a narrow interface, a feature behind one flag in one folder — lets you swap or delete a piece without an archaeology dig for all its tendrils. The big-bang rewrite and the irreversible one-shot migration aren't bold, they're bets you've forbidden yourself from losing gracefully.

- **Backend/DB:** Expand → backfill → dual-write → switch reads → _then_ drop keeps every intermediate state runnable and rollback-able.
- **Frontend/mobile:** Ship behind a flag and ramp 1% → 100%, so a bad release is a config toggle and not an app-store resubmission.
- **ML/data:** Shadow-deploy the new model on live traffic and promote it on evidence; write to a new partition and swap pointers.

**Tension:** Speculative flexibility is the most expensive clutter there is. Build a seam only when you can name the _second_ real thing. One hypothetical future is not a seam, it's clutter. Give every flag an owner and a sunset, or you'll drown in zombie flags. And reversibility collides with the duty to forget: keep a true hard-delete path for data you're obligated to destroy.

**When you write code, ask:** When this is wrong in a year, is the fix a scalpel or a demolition, can I name the second thing using this seam, and is anything here data I'm obligated to delete?

> *Lineage:* reversible vs irreversible decisions [Bezos 2016]; feature flags [Hodgson 2017]; expand→contract [Sato 2014]; strangler fig [Fowler 2004]; deletion rights [GDPR 2016]

---

## XXI. Simplicity is the budget that funds everything else

**The state you don't have can't be wrong; remove the case before you handle it, and delete more than you add.**

Software is the only material where having more of it makes the rest heavier. Some complexity is essential, it belongs to the problem itself, and you have to carry it. The rest is accidental: the abstraction for a future that never came, the configurability nobody asked for, the "temporary" flag that became a permanent branch. The most reliable way to handle a failure mode is to not have it in the first place. A stateless handler can't have stale state, an idempotent op can't be corrupted by a retry, a deleted config option can't be misconfigured. Reach for _fewer states_ before _more guards_. Subtraction is real progress.

- **Backend:** Three small obvious services beat one "flexible" engine driven by a config DSL that reinvents a programming language badly; rip out the flag once the rollout is done.
- **Frontend:** Local component state beats a global store until shared state actually demands one; delete the unused component — "we might reuse it" is what version control is for.
- **Data/ML:** A SQL query beats a Spark job beats a bespoke framework, until the data size _forces_ the next tier: pay for the tier when the problem bills you, not before.

**Tension:** Simplicity now can mean rigidity later (vs seams of XX). YAGNI is about _features_. It is not about _limits_ (VII) or _failure handling_, where a missing guardrail is just a liability dressed up to look like simplicity.

**When you write code, ask:** Can I delete this state, flag, or branch entirely instead of writing the code that keeps it correct?

> *Lineage:* essential vs accidental complexity [Brooks 1986]; simplicity → reliability [Dijkstra 1975]; YAGNI [Beck 1999]; subtraction is progress [Saint-Exupéry 1939]; components that aren't there [Bell 1978]

---

## XXII. Name to reveal, not to label

**A name is the cheapest documentation and the most-read line of code; encode the one fact a reader gets wrong without it, because a misleading name is worse than none.**

A reader spends more time reading names than any other token, and a precise name lets them skip the body altogether. `retryWithBackoff` tells you more than `handle` does, and `pendingChargesByAccount` tells you more than `data`. A misleading name is worse, because it installs a false model that the reader then debugs against for an hour. Encode the load-bearing fact the type can't already carry: the unit, the ordering, whether there's a side effect.

- **Backend:** `chargeOnceIdempotent(key)` warns you about the semantics; `doCharge()` hides them until the duplicate-billing incident.
- **Data:** `revenue_usd_cents` is unambiguous everywhere it shows up; `amount` invites the unit-mismatch bug.
- **Frontend:** `useDebouncedSearch` tells you when it fires; with `useSearch` the reader has to open the file every single time.

**Tension:** A name that encodes an invariant is, in effect, a duplicate of that invariant (XIV), and the duplicate can drift. So where a _type_ (III) can carry the invariant, let it. Keep name-encoding for facts no type captures: units, ordering, side effects. Don't encode everything — it's precision you want, not length.

**When you write code, ask:** Could a reader predict what this does, its units, and its caveats from the name alone, and is this name a fact no type already carries?

> *Lineage:* intention-revealing names [Martin 2008]; ubiquitous language [Evans 2003]; units-in-names [Simonyi 1999]; precision-not-length [Fowler 1999]

---

## XXIII. Time is an input that lies; measure with a monotonic clock, order with logic

**Wall-clock time is not trustworthy: it steps backwards, skews across machines, and cannot establish causality; treat it as the hostile input (IV) it is.**

Measure every duration, deadline, and timeout against a _monotonic_ clock, because the wall clock jumps backwards on NTP correction and on leap seconds. A deadline measured against the wall clock can fire instantly — or fail to fire at all. And don't establish ordering or causality across machines by comparing timestamps — two events' wall-clock times prove nothing about which one actually happened first. Use logical or causal ordering instead, or a fenced sequence (IX). A TTL or token expiry checked against the wall clock can be shifted by a clock jump, or by an attacker.

- **Distributed systems:** Order events by a logical clock or a fenced sequence, never by `created_at` across hosts; clock skew is a race wearing a timestamp.
- **Billing/security:** A token or lease expiry should be a duration on a monotonic base, not a wall-clock comparison an NTP step or a lying client can move.
- **Embedded/realtime:** A control deadline is elapsed monotonic time; if the RTC resyncs mid-loop, the wall-clock maths corrupts the timing.

**When you write code, ask:** Am I measuring a _duration_ (use a monotonic clock) or asserting an _order_ across machines (use logical ordering), and would a backward clock jump or a lying peer break this?

> *Lineage:* no global 'now' [Sheehy 2015]; happens-before / logical clocks [Lamport 1978]; vector clocks [Fidge & Mattern 1988]; monotonic vs wall clock [POSIX.1j 2000]; TrueTime [Corbett et al. 2012]

---

## XXIV. Make the run reproducible; encode the invariant as a test

**A run you can't reproduce you can't debug, audit, or roll back; and where a type can't carry an invariant, an executable test must.**

"Works on my machine" and "we can't reproduce the model in production" both come from unpinned dependencies, seeds nobody wrote down, and input data never versioned. The defence is structural: lockfiles, pinned toolchains, seeded randomness _recorded alongside the output_, and immutable, versioned inputs to every build and training run. The second mode is the dynamic-language floor for III: where a type can't carry an invariant, an automated test must. It re-runs the rule for everyone, forever, including the call sites that don't exist yet. Property- and fuzz-test the parsers (III, IV); test behaviour at the boundaries (XV) and at the decisions (XI), not the internals.

- **Data/ML:** Pin the environment, snapshot and version the dataset, and record the seed alongside the metrics: a result you can't regenerate is an anecdote.
- **Builds/scripting:** A lockfile and a pinned toolchain make the build deterministic across machines and across months.
- **All domains:** A bug that escaped is a missing test, not just a bad commit, but test the _contract_, not the internals, or the test turns into a tax that punishes refactoring.

**Tension:** Tests coupled to the implementation punish the refactors this manifesto wants to keep cheap (XX). Pin the behaviour at the boundary and at the decision, not the private shape.

**When you write code, ask:** Could someone else regenerate this exact result from pinned inputs, and is this invariant enforced by something that re-runs without me?

> *Lineage:* property-based testing [Claessen & Hughes 2000]; reproducible builds [Reproducible Builds 2013]; tests as spec [Beck 2002]; test the contract [Beck 2019]; 'works on my machine' [Cooney 2007]

---

## XXV. Process is structure when code structure runs out

**The 2am pager-holder this manifesto keeps invoking needs structure too: a named owner and a runbook for every service, flag, cache, and risky migration, and a second pair of eyes by process for the irreversible act.**

Every preceding tenet pushes correctness into the code, but some correctness just can't live there. When the system breaks at 3am, observability (XVIII) tells the on-call _what_ broke; only a runbook tells them _what to do_ about it, and only a named owner tells them _who_ decides when it's something new. The irreversible act (XI) gets a second reviewer enforced by _process_. Every service, feature flag, cache, and risky migration has one owner of record, so "who owns this?" is never the first question of the incident.

- **Backend/distributed:** Each service and on-call rotation has an owner and a runbook of known failure modes and their first responses.
- **Infra/data:** The irreversible migration (XI, XX) needs a named approver before it runs — process enforcing the four-eyes the seam made possible.
- **All domains:** Every flag (XX), cache (XIV), and quota (VII) has an owner and an expiry, so it doesn't turn into a zombie nobody will delete.

**Tension:** Process is overhead. Ceremony on the cheap and reversible is just friction. Keep runbooks and four-eyes for the genuinely irreversible and the genuinely on-call. Bureaucracy for its own sake wears away the trust it was supposed to encode.

**When you write code, ask:** When this breaks and I'm not here, does someone know they own it and know what to do about it, and does the irreversible step force a second human because the process says so?

> *Lineage:* service ownership / you build it you run it [Vogels 2006]; runbook & on-call [Beyer et al. 2016]; four-eyes [Saltzer & Schroeder 1975]; flag owner+expiry [Hodgson 2017]; pit of success [Mariani 2003]

---

## The Through-Line

Every tenet here is one move wearing different clothes. **Push correctness out of human vigilance and into the structure of the system**: types, schemas, ownership, boundaries, atomic steps, deadlines, tests, reproducible runs, and, where the code runs out, process. The illegal state can't be built. The hostile input can't get in. The irreversible act can't fire untested. The clock can't lie without something catching it. Not because everyone remembered, but because the wrong thing cannot be expressed in the first place.

When two tenets pull against each other, go back to the objective: cut down what a tired engineer has to hold in their head, while keeping a bounded blast radius around whatever an attacker or some unlucky caller controls. If the blast radius is wide and the input is someone else's, pay for it now. If it's contained and it's yours, you can defer, but write down why.

**Write for the person who is going to read this at 2am with a pager going off, and who knows less than you know now. Make the right thing the easy thing and the wrong thing hard to even express, and never make them hold in their head what the code could have held for them.**
