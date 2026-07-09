# The Shape of the System - Guides (Part 2)

> Source: https://shapeofthesystem.com/guides/index.html


---

URL: https://shapeofthesystem.com/guides/verify
Title: How to verify

Verification gets read as a claim and then trusted as a fact. You make it once and everyone who ships on top of you believes it. So prove the change in the _running system_ and not in the diff you happen to be proud of. A fix you only confirmed by re-reading your own code is [a hope wearing a green tick](https://shapeofthesystem.com/glossary.html#g-hope-wearing-green-tick). This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) turned back on verification itself, which is the dynamic confirmation that the change did what the issue asked and didn't break something else. Writing a test asserted the rule. This phase actually exercises the real behaviour. The objective hasn't changed, but for this phase it reads: **prove the change resolves the issue and breaks nothing in a running system, subject to bounding the blast radius of the irreversible and the production-facing parts of what you are about to release.** When two of the moves below pull against each other, the answer is never some slogan. It comes down to who controls the input and how wide the blast radius is. None of it is free.

I

## Reproduce the original report, then prove it gone

The bug's reproduction is the acceptance check: it must fail before the fix and pass after, or "fixed it" is trust-me.

A fix you assert without a before-and-after is a claim about a system you never watched. The test that re-runs the rule (tenet [XXIV](https://shapeofthesystem.com/index.html#XXIV)) only means anything once you've actually seen it go red on the broken build and green on the fixed one. So reproduce the report exactly as it was filed, against the code from before your change, and confirm it fails for the reason the issue gives and not some neighbouring symptom. Then apply the fix and watch that same reproduction pass. [A green check that was never red proves nothing](https://shapeofthesystem.com/glossary.html#g-green-check-never-red) about the bug. All it proves is that the check doesn't touch it.

* **A crash:** the exact payload from the report drops the process on the old build and returns cleanly on the new, not a check you wrote to match the patch.
* **A data bug:** the corrupting input quarantined now, the same input you confirmed corrupted the frame before, rather than a fresh fixture that would have passed regardless.
* **A regression:** the reproduction run against the parent commit first to prove it fails there, unlike a check added beside the fix that has never seen the broken state.

> **Tension:** This pulls against the fast confirmation. Reproducing some bugs is expensive (a specific tenant's data, a load condition, a timing window), and you will want to skip straight to "the patch looks right". Pay the reproduction cost where the bug actually lived; for the genuinely unreproducible, name what you could not reproduce rather than pretending the patch alone is proof.

> **Ask yourself:** Did I watch this reproduction fail on the unfixed code and pass on the fixed code, or am I trusting that a check I wrote to match my own diff means the bug is gone?

II

## Verify against the contract and the acceptance criteria, not the diff

Check what the issue asked and what the plan promised, and re-check the irreversible decision, not merely that the code you wrote runs.

The diff tells you what you changed. It can't tell you whether what you changed is what anyone actually wanted. So verify against the contract the boundary promised (tenet [XV](https://shapeofthesystem.com/index.html#XV)) and the acceptance criteria the plan wrote down as done. Walk each criterion and confirm the deployed build satisfies it, and re-exercise the irreversible decision by driving the decision function with the cases that decide it (tenet [XI](https://shapeofthesystem.com/index.html#XI)), not just the one you happened to fix. Confirming the code runs only confirms you wrote some code. Confirming it meets the criteria confirms you wrote the _right_ code.

* **A feature:** every acceptance criterion exercised on staging and ticked off, not a demo of the one happy flow you built last.
* **A decision seam:** `decideCharge(cart)` driven with the cases that flip its outcome and the result inspected, rather than confirming the wrapper merely executed without throwing.
* **A contract change:** the response shape checked against what callers were promised, unlike a diff that compiles while silently dropping a field a downstream team depends on.

> **Tension:** This is paid for in time against shipping. Walking every criterion and decision case is slower than eyeballing the diff. Spend the full walk on the load-bearing criteria and the irreversible decision; let the trivially-correct change carry a lighter check rather than ceremony for a one-line label fix.

> **Ask yourself:** Have I confirmed the running system meets what the issue asked and the plan promised, or only that the code I wrote executes without error?

III

## Throw the worst input at the boundary, for real

Drive the over-cap body, the malformed value, the hostile payload through the running boundary, and confirm it rejects and bounds, not merely that it accepts the happy example.

Past the boundary everything trusts the parsed type, so verification has to use that boundary the way an attacker will (tenets [III](https://shapeofthesystem.com/index.html#III), [IV](https://shapeofthesystem.com/index.html#IV)) rather than the way the demo does. Send the oversized body, the array length picked to exhaust the heap, the field that lies about identity, the row whose null-rate breaks the schema, and then watch the real parser reject it and bound the cost before it allocates anything. A boundary you only confirmed on the example from the issue is a boundary confirmed on the one input that was never going to cause trouble in the first place.

* **A request boundary:** the over-cap body rejected before allocation and identity re-derived, confirmed against the live handler, not a payload `userId` it trusted in the happy run.
* **A data boundary:** the bad-null-rate row quarantined in the running pipeline, rather than `NaN`\-poisoning a frame three weeks downstream where no one will trace it back.
* **A hostile payload:** the malformed shape driven through the actual parser and observed to fail closed, unlike a verification that only ever fed it the valid example.

> **Tension:** This trades against the internal trust boundary (tenet [IV](https://shapeofthesystem.com/index.html#IV)). Don't go hunting for hostile inputs to drive through every in-process call; that is effort spent where there is no threat. Concentrate the adversarial verification at the real crossings, the process edge and the deserialisation point, where the input is genuinely controlled by someone you don't trust.

> **Ask yourself:** Have I driven the worst input the other side could actually send through the running boundary and watched it reject and bound, or only confirmed it accepts the example that was always going to pass?

IV

## Exercise the failure and degraded paths, not just the happy one

Drive the fallback, the error state, and the breaker open at runtime; the degraded tier you never exercised is a second bug waiting for the incident.

The happy path never needed verifying. It's the failure handling that's the real problem, the code that runs maybe once a year, under load, when nobody's watching. Verification that only ever saw the dependency healthy hasn't seen the part that decides whether an incident is a lost feature or a lost service. So kill the dependency for real, force the timeout, trip the breaker, and confirm the system degrades the way the plan said it would (tenet [XIX](https://shapeofthesystem.com/index.html#XIX)), surfacing the error where you can see it instead of swallowing it (tenet [XIII](https://shapeofthesystem.com/index.html#XIII)). A fallback you exercise for the first time during the outage is a fallback you're discovering, not one you verified.

* **A dependency outage:** the recommender killed and the page confirmed to render without it, not a verification that only ever ran with the dependency up.
* **An error surface:** the error state driven and observed to surface visibly and be recorded, rather than a swallowed exception that turns into a silent 200 nobody questions.
* **A breaker:** the breaker tripped open on the deployed build and the cached value served, unlike a confirmation that only ever walked the path where everything answered.
* **A blocked responsive path:** with the slow dependency stalled, the handler returns a pending state and stays responsive (tenet [V](https://shapeofthesystem.com/index.html#V)), not freezing the one thread a user is watching.

> **Tension:** This is paid for in effort ([XIX](https://shapeofthesystem.com/index.html#XIX)). You cannot drive every failure permutation in verification, and trying drowns the release. Exercise the degraded tiers you actually built and will lean on in the incident; for the failure modes the design chose not to handle, the manifesto's answer is to not have them ([XXI](https://shapeofthesystem.com/index.html#XXI)), not to drive them into submission here.

> **Ask yourself:** When the dependency is down or the input is bad, have I driven the failure and watched the fallback run in the running system, or have I only ever verified it healthy?

V

## Confirm replay-safety and teardown actually hold

Run it twice and interleave it, then kill it mid-flight, and assert the world mutated once, nothing leaked, and a complete output or none.

Idempotency and race-freedom and clean teardown are all claims about what happens when you repeat something, run it at the same time, or cut it off partway through, and the only honest way to check is to actually go and _cause_ all three against the live handler ([X](https://shapeofthesystem.com/index.html#X), [IX](https://shapeofthesystem.com/index.html#IX), [VIII](https://shapeofthesystem.com/index.html#VIII), [XII](https://shapeofthesystem.com/index.html#XII)). So fire the operation twice with the same key and check that it mutated once and gave you back the original result. Drive two actors into the window and check that one of them wins and it wins cleanly. Then signal the process while it is still working and check that it drained inside its deadline and left behind either a complete output or nothing at all, with no listener still firing off somewhere and no handle still being held. Call a system "idempotent" or "race-safe" and run it once, in sequence, all the way to the end, and you have left its three hardest claims sitting there unchecked.

* **A retried operation:** the same idempotency key fired twice on staging, one charge confirmed and the original result returned, not a single clean run trusted to stand in for the replay.
* **A shared-state race:** two clients driven into the window on the last seat, one confirmed to win and the other rejected cleanly, rather than a sequential run that never met itself.
* **An interrupted run:** the process signalled mid-write and the output confirmed complete or absent, unlike a happy-path finish that never saw the truncated file masquerading as done.

> **Tension:** This cuts the other way against single-run reality ([IX](https://shapeofthesystem.com/index.html#IX), [X](https://shapeofthesystem.com/index.html#X)). In code that really is single-actor and single-run there is no window and there is no replay, and [manufacturing concurrency to verify it is theatre](https://shapeofthesystem.com/glossary.html#g-manufacturing-concurrency-theatre). Spend the replay and the interleave on the operations that touch money or state or the outside world, and put the teardown check where a leak or a half-write would actually get out without anyone noticing.

> **Ask yourself:** Have I run this twice, interleaved it, and killed it mid-flight against the running system, or am I trusting that it is safe under repetition, concurrency, and interruption because nothing went wrong the once?

VI

## Verify at the scale the caller can reach

Exercise the cost-bearing path at production-like size and assert a bound, a query count or a latency budget, not on friendly dev data.

Performance is a claim about how something behaves at size, and a verification run on dev data has none of that size in it ([XVII](https://shapeofthesystem.com/index.html#XVII)). The `O(n²)` that comes back instantly on ten rows falls apart at ten million, and the N+1 query stays invisible right up until the table grows, so checking that the answer is correct on toy data tells you nothing about whether you can afford it in production. Drive the cost-bearing path at a scale the caller could really reach. Feed the endpoint the array length the contract actually allows. Run the query against a table the size production is going to hit, and assert a _bound_ and not just a correct result. What you want is to meet the latency cliff during verification instead of meeting it later on the pager.

* **An N+1 path:** the query count confirmed flat as the row count grows, against a production-sized table, not a ten-row fixture that proves only correctness.
* **A caller-controlled size:** the parser or sort driven with the largest input the contract permits and confirmed within budget, unlike a friendly fixture that says nothing about the 2 GB body the boundary accepts.
* **A pipeline:** the job run on a production-scale sample and its runtime and memory envelope confirmed, rather than learning the per-row cost is hours only after launch.

> **Tension:** This pulls against the cheap, repeatable verification. A full-scale run is slow and awkward and it has no business running on every push, so keep it as a deliberate tier that you own and trigger before the change goes wide. Where you can, verify the cheap proxy instead - the query count, or the algorithmic bound - rather than a wall-clock number that swings around depending on whatever else the runner happens to be doing.

> **Ask yourself:** Does any path here cost more as the caller's input grows, and have I confirmed that growth against a bound at production-like size, or only ever exercised it on friendly dev data?

VII

## Verify in a prod-like environment, watching the signals you shipped

Confirm the change on staging or canary with real config and observability on; "works on my machine" is not verified, and the seams you built are what let you drive it.

A change verified only on your laptop has been verified against config and data and dependencies that production does not share ([XVIII](https://shapeofthesystem.com/index.html#XVIII), [II](https://shapeofthesystem.com/index.html#II)). So go and confirm it where it is actually going to run, on staging or behind a canary, with the real configuration and the observability you shipped switched on, and read the signals while you drive it. The metric moves. The log line shows up. The trace comes through on the path you were expecting. The seams you built for testability are the same thing that lets you reach in and drive the behaviour here, and the instrumentation is what lets you see whether it held. "Works on my machine" is a statement about one machine, and it is not the machine your users are sitting in front of.

* **A release:** the change confirmed on a canary with production config and the dashboards watched, not a local run against a dev database and a mocked dependency.
* **An observability check:** the metric and the trace you shipped confirmed to move as the change is exercised, rather than assuming the instrumentation works because the code that emits it compiled.
* **A config-sensitive change:** the behaviour driven through its override against the real environment's settings, unlike a laptop run where a default silently stood in for the production value.

> **Tension:** This pulls against the fast local loop. Standing up a prod-like environment and sitting there watching it is a lot slower than just running the thing locally, and not every change has earned a canary. Spend the prod-like verification on the change whose blast radius reaches users. For a change that is reversible and low-reach, a lighter environment is the proportionate thing rather than ceremony.

> **Ask yourself:** Have I confirmed this in an environment that shares production's config and dependencies, watching the signals I shipped, or am I extrapolating from the one machine that is not in production?

VIII

## Make the verification reproducible, and keep the regression forever

Pin inputs, seed, and environment so the pass regenerates, and turn the escaped bug's reproduction into a permanent check, not a one-off manual look.

A pass you cannot regenerate is just an anecdote, and the manual confirmation you did the once protects nobody tomorrow ([XXIV](https://shapeofthesystem.com/index.html#XXIV)). So pin the inputs, write down the seed, and fix the environment so the verification regenerates the same result on another machine and again in six months' time, measuring durations on a monotonic clock and never trusting wall-clock ordering across machines ([XXIII](https://shapeofthesystem.com/index.html#XXIII)). Then promote the reproduction. The bug that got out turns into a permanent regression check that re-runs the rule for call sites nobody has written yet, instead of being a one-off look you did by hand and then threw away. [A verification that lives only in your terminal history](https://shapeofthesystem.com/glossary.html#g-verification-in-terminal-history) is one the next change will quietly undo.

* **A reproducible pass:** the inputs, seed, and environment pinned so the verification regenerates exactly, unlike "it passed when I ran it", which is not a guarantee anyone else can reach.
* **A permanent regression:** the escaped bug's reproduction kept forever as an automated check, rather than a manual confirmation that protected this release and nothing after it.
* **A data verification:** the dataset versioned and the seed recorded with the result, not a metric you cannot regenerate because the data drifted beneath you.

> **Tension:** This is itself state ([XXIV](https://shapeofthesystem.com/index.html#XXIV)). Pinned environments drift, snapshots cost you storage, and kept reproductions pile up. Own that infrastructure and expire it the way you expire any other state ([XX](https://shapeofthesystem.com/index.html#XX)). Keep the reproductions that make a real escaped bug actionable forever, but do not turn every transitive detail of a verification run into a museum.

> **Ask yourself:** Could someone else regenerate this exact pass from pinned inputs and a recorded seed, and did the bug that escaped leave behind a permanent check, or only a manual look I will not do again?

## The through-line

Every move here is the manifesto's one move turned on the running system: **push the proof of correctness out of the author's confidence in their own diff and into the behaviour of the running system**. You reproduce the bug and watch it fail and then pass, you walk the contract and the criteria, you drive the worst input through, you exercise the failure path, you force the replay and the teardown, you meet the scale, you watch the prod-like signals, and you make the verification regenerate itself. A green tick on its own proves nothing. What you want is the dynamic proof that the issue really is resolved, that the hostile input really is bounded, and that nothing else broke, all of it seen in a system running the way production does rather than asserted from code you happened to be sure of.

> **Verify for the on-call engineer who will trust this release at 2am with a pager going off, knowing less than you know now. Prove the bug gone where it lived, drive the failure path before the incident does, and never let a green tick carry a claim a running system could have confirmed.**

---

URL: https://shapeofthesystem.com/guides/operating
Title: How to ship and operate

A release is the point where a change stops being yours and becomes everyone's, and after that it runs by the clock and the load rather than by whether you happen to be watching. So the retreat has to be built into the _shape_ of the rollout instead of living in what the operator remembers to do. Any safety you keep only in your head is one nobody can reach at 3am. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) pointed at shipping and operating, the moment where the code tenets meet real traffic and the process layer (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)) is all that's left holding things up. The objective hasn't changed, but for this phase it reads like this: **release the change so a mistake is cheap to undo, and keep it healthy once it's live, subject to bounding the blast radius of the irreversible and the shared parts of the system.** When two of the moves below pull against each other, you don't settle it with a slogan. You settle it on who controls the input and how wide the blast radius is. None of it is free.

I

## Ship reversibly, behind a flag, ramped and canaried

A release you can only undo by shipping again is a cliff; the one you can toggle off is a step you can take back.

The deploy is going to be wrong about something. The only thing in question is what being wrong costs you. So sequence the release for a cheap retreat (tenet [XX](https://shapeofthesystem.com/index.html#XX)): expand-contract so old and new run side by side, a flag so the change stays off until you say so, a canary that hits real traffic before anything else does, and then a ramp from 1% to 100% with the rollback path already in place before that first percent goes out. An instant cutover isn't bold. It's a release that has no losing move, and at some point you are going to need a losing move.

* **A feature:** flag-gated and ramped 1% to 100%, so a bad release is a toggle, not a launch you can only undo by shipping a hotfix.
* **A schema change:** expand, backfill, dual-write, switch reads, _then_ drop, every intermediate state runnable, rather than the one-transaction cutover that is a cliff.
* **A binary rollout:** canary on a slice of the fleet and watch vs flipping the whole fleet at once and discovering the regression with every user at the same time.

> **Tension:** This trades against simplicity (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)). Every flag and every dual-write path is just clutter the moment the ramp is done, so only add the seam when the change is actually risky or wide, and the day you add it, give it a date to die. A flag on a one-line fix you can trivially reverse is ceremony, not safety.

> **Ask yourself:** If this release is wrong at 100%, is the fix a toggle I can flip in seconds, or a build-and-deploy I have to survive while it burns?

II

## Promote on evidence from the signals you shipped

Promote the ramp when the data you instrumented says it is safe, not when the hunch or the calendar says so.

A ramp you advance on a feeling is a ramp you advance blind, and the calendar doesn't know the first thing about your error rate. The change went out with the signals that make it legible (tenet [XVIII](https://shapeofthesystem.com/index.html#XVIII)): error rate, saturation, latency, and the canary's own metrics measured against its control. Read those before each promotion and let the data decide the next step, so "it's been an hour, push it to 50%" turns into "the canary's error rate matches control, promote". The signal you didn't ship is the regression you promote straight past.

* **A canary:** promote when its metrics track the control group vs promoting on elapsed time, a clock that cannot see the spike you are about to widen.
* **A ramp step:** gate 10% to 50% on a green error and saturation budget vs a hunch that "it looks fine", a feeling with no number behind it.
* **A rollback trigger:** an alert wired to the metric that auto-halts the ramp, not a human noticing the dashboard went red an hour after it did.

> **Tension:** This pulls against speed. Waiting for a clean signal at every step slows down a release that is probably fine, and a metric with too short a window is just noise you'll end up overreacting to. Gate on the signals that genuinely move with this change, give them a window long enough to mean something, and don't build [instrument theatre you will never read](https://shapeofthesystem.com/glossary.html#g-instrument-theatre-never-read).

> **Ask yourself:** What signal would tell me this ramp is going wrong, did I ship it, and am I promoting because that signal is green or because I am impatient?

III

## Separate the decision to release from the act, and force a second human on the irreversible

Make the rollout a reviewed, dry-run plan; put four eyes on the destructive step, with the backout written beside it.

The catastrophic verbs of operating, cut the release, run the migration, delete the data, get their danger from being welded to the moment someone decides to run them. A release that decides and acts in a single keystroke can't be reviewed without paying to run it. So split them (tenet [XI](https://shapeofthesystem.com/index.html#XI)): the rollout plan is the thing you review, dry-run it first, and the `apply` is the thin step that just executes a plan that's already approved. For the irreversible step, the destructive migration or the data delete, process enforces the four-eyes that the seam made possible (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)), with the backout procedure written down right next to the forward one.

* **A rollout:** a reviewed plan dry-run against staging, _then_ applied vs typing the deploy command live and finding out what it does in production.
* **A destructive migration:** a named second approver signs before the `DROP` runs, not one engineer alone deciding the irreversible at 2am.
* **A data delete:** the restore path written and tested beside the delete, rather than "we have backups somewhere" discovered to be untrue after the rows are gone.

> **Tension:** The split lets the plan go stale between sign-off and apply (a TOCTOU window, tenet [IX](https://shapeofthesystem.com/index.html#IX)), because the fleet keeps moving while the plan sits in review. Pin the plan to the state it was reviewed against and re-check the canary and ramp position from Sections I and II at apply time, so a plan approved at 1% doesn't apply itself blind to a fleet that has moved on since. Skip the seam only where the act is cheap and reversible. A sign-off gate on a flag toggle you can flip instantly is friction, not control.

> **Ask yourself:** Can this release be reviewed to death _without_ running it, and for the step I cannot take back, has a second human signed and is the backout written down?

IV

## Degrade in tiers; contain the blast radius

The degraded path you never rehearsed is the one that fails when the dependency finally dies; wire the tiers to live signals and let on-call see which tier dropped.

A system that treats every dependency as load-bearing fails whole the first time any one of them so much as blinks, and the fallback you wrote but never actually ran fails right along with it. Decide the tiers ahead of time (tenet [XIX](https://shapeofthesystem.com/index.html#XIX)): when the recommender dies the page still renders without it, and when a non-critical store is slow the request drops the nice-to-have and serves the core. Wire each tier to the live signals from Section II so it trips on a metric that's actually moving instead of a guess, and emit which tier degraded so on-call gets the answer straight from observability rather than having to reverse-engineer it. What separates an incident from an outage is whether the degraded path was built and rehearsed before anyone needed it.

* **A dependency:** render the page without the recommender when it is down, a fallback decided in advance, not a 500 because one optional call timed out.
* **A noisy tenant:** a per-tenant quota that throttles the one greedy customer vs a shared pool where their spike starves everyone else's requests.
* **A slow backend:** serve cached or partial results behind a bulkhead vs letting one saturated dependency consume every worker thread and take the service down with it.

> **Tension:** A degraded path you never test or rehearse is just a second bug waiting for the worst moment to fire (tenet [XXIV](https://shapeofthesystem.com/index.html#XXIV)). A fallback with no test and no game-day is code you are trusting blind, and it will misbehave at exactly the wrong time, right when the dependency it's meant to cover for goes down. Build and rehearse the tiers for the failures that actually happen, and write each fallback's behaviour down as a test. For the rest, accept the risk out loud rather than hiding it behind a fallback nobody has ever exercised.

> **Ask yourself:** When the riskiest dependency fails right now, what is the smallest thing we lose, and can one tenant's bad day reach a second tenant?

V

## Bound the load you create on others

Retry with backoff and jitter, break the circuit, and put a deadline on every cross-boundary wait, so a blip never becomes a retry storm.

A client that retries hard and waits forever takes a downstream blip and turns it into an outage it did to itself. The failing dependency comes back up to a thundering herd and falls over again. So bound the load you create (tenet [VII](https://shapeofthesystem.com/index.html#VII)), and then own the retry lifecycle (tenet [XIX](https://shapeofthesystem.com/index.html#XIX)): retries with exponential backoff and jitter, so the fleet does not all retry at the same instant, and a circuit breaker that stops you hammering a dependency that is already down. Every cross-boundary call needs a deadline too, or a slow dependency just pins your threads with nothing to show for it (tenet [VI](https://shapeofthesystem.com/index.html#VI)). [An unbounded retry is the queue that melts the fleet, only it is wearing a helpful name](https://shapeofthesystem.com/glossary.html#g-unbounded-retry-helpful-name).

* **A failed call:** retry with capped exponential backoff and jitter vs a tight retry loop that becomes a DDoS against a dependency that is merely slow.
* **A dependency that is down:** a circuit breaker that fails fast and sheds load, rather than every request piling onto a backend that cannot answer.
* **A cross-boundary wait:** a deadline that frees the thread when the budget is spent vs an unbounded wait that holds resources until the whole pool is exhausted.
* **Inbound overload:** shed work whose deadline will expire before you can serve it and return an explicit "full" as a 503 (tenet [V](https://shapeofthesystem.com/index.html#V)), not a deep buffer that just delays the rejection.

> **Tension:** This trades against completeness. A deadline that is too tight fails requests that would have succeeded, and a circuit breaker can trip on a transient blip and shed load you could have served. Set the budgets from the latency you actually observe, not a guess, and tune the breaker so it opens on real failure, not noise.

> **Ask yourself:** If the dependency I call gets slow or flaps, does my client back off and give up gracefully, or do I amplify the failure back at it until the fleet melts?

VI

## Finish in-flight work before the instance exits

On shutdown, stop taking new work, drain the in-flight within a bounded grace window, and ack only what is durable, so a rolling deploy drops zero requests.

An instance that exits the moment it is told to just drops whatever it was holding, and if a rolling deploy does that to one instance after another it ends up shedding requests all day. Treat shutdown as a resource you have to release cleanly (tenet [XII](https://shapeofthesystem.com/index.html#XII)): on the signal, stop accepting new work, let the in-flight requests finish inside a bounded grace window, flush buffers and ack only what has really been written down, then exit. The deploy that drops requests is the one that [mistook "process gone" for "work done"](https://shapeofthesystem.com/glossary.html#g-process-gone-vs-work-done).

* **A rolling deploy:** drain connections within the grace window, then exit, so a graceful restart is invisible to callers vs a hard kill that 500s every in-flight request.
* **A queue consumer:** finish and ack the message in hand before exiting, rather than dropping it half-processed and relying on redelivery to paper over the gap.
* **A buffered writer:** flush to durable storage and confirm before acking vs acking on enqueue and losing the buffer when the instance dies mid-flush.

> **Tension:** This trades against shutdown speed. A grace window long enough to drain everything is a window an autoscaler or orchestrator may not grant, and a wedged request can hold the whole instance open. Bound the drain: finish what you can inside the window, then force-exit, because a deploy that hangs forever waiting to be polite is its own outage.

> **Ask yourself:** When this instance gets the shutdown signal mid-request, does the caller ever see a dropped connection, and is anything acked that was not actually made durable?

VII

## Every flag, cache, quota, and migration has an owner and an expiry

The zombie flag nobody removes and the unowned service nobody dares touch are the 3am problem; give each a named owner and a sunset.

Process is the structure you fall back on when the code structure runs out (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)). A flag with no expiry is the zombie branch that springs back a year later, and a cache with no owner is the stale copy whose invalidation path nobody can remember any more (tenet [XIV](https://shapeofthesystem.com/index.html#XIV)). So give every operational artefact one owner of record, and then "who owns this?" is never the first question of the incident. Give it a sunset too, or the running system silts up with scaffolding nobody dares delete (tenet [XX](https://shapeofthesystem.com/index.html#XX)). The flag you keep forever is the one that fires when you have forgotten what it does.

* **A flag:** an owner and a removal date attached the day it ships, removed when the ramp completes vs a permanent branch nobody remembers the purpose of.
* **A cache or quota:** a named owner and a staleness budget not a derived copy with no invalidation path back to the truth and nobody accountable for it (tenet [XIV](https://shapeofthesystem.com/index.html#XIV)).
* **A migration's leftovers:** the dual-write path and old column scheduled for deletion, not dead scaffolding left running because no one owns tearing it down.

> **Tension:** This is about accountability, not bureaucracy. An expiry on a flag that genuinely must stay is a false alarm you will learn to ignore, which trains you to ignore the real ones. Set sunsets that mean something, and for the long-lived flag make "permanent, owned by X, reviewed quarterly" the explicit decision rather than the silent default.

> **Ask yourself:** For every flag, cache, quota, and migration still running, can I name its owner and its removal date, or is it scaffolding that has quietly become load-bearing?

VIII

## When it breaks at 3am, the runbook and the owner decide, not improvisation

Observability says what broke, the runbook says what to do about the known failure mode, the named owner decides when it is novel.

When an incident gets handled by improvisation, the outcome just depends on who happened to be paged. Make the response legible before you need it. The signals you shipped (tenet [XVIII](https://shapeofthesystem.com/index.html#XVIII)) tell you what broke and where, and the runbook turns each known failure mode into a procedure that was decided in advance rather than invented fresh under pressure, and the named owner (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)) is who decides when the failure is one nobody wrote down. The 3am improvisation is [the planning you didn't do, arriving with interest](https://shapeofthesystem.com/glossary.html#g-planning-arriving-with-interest).

* **A known failure mode:** the runbook says exactly which lever to pull vs an on-call engineer reverse-engineering the system under pressure at 3am.
* **A blind spot:** the dashboard points at the saturated dependency, not a guess at what changed because nothing was instrumented to say.
* **A novel failure:** the named owner decides and the team is paged in, rather than whoever is awake improvising a fix to a system they do not own.

> **Tension:** This pulls against the cost of writing it all down. A runbook for a failure that never happens is dead documentation that rots and misleads, and you cannot write a runbook for the genuinely novel. Write procedures for the failure modes you have actually seen or can clearly foresee; for the rest, invest in the observability and the clear ownership that let a human reason it out live.

> **Ask yourself:** When this pages someone at 3am who is not me, do the signals show what broke and does the runbook say what to do, or are they improvising on a system they have never owned?

## The through-line

Every move here is the manifesto's one move wearing the release's clothes: **push safety out of the operator's vigilance and into the shape of the rollout and the running system**. A reversible ramp, promotion gated on evidence, a decision split off from the act, tiered degradation, bounded load, clean shutdown, an owner and an expiry for everything, and a runbook for the dark. The on-call engineer should be able to do the right thing while ignorant of 99% of what you knew when you shipped. Not because they remembered the trick, but because the rollout already carried it and the unsafe path was a toggle away from undone.

> **Build the release for whoever gets paged at 3am with less in their head than you have right now. The safe step should be the one that's obvious. The thing you can't undo should be hard to do by accident, and you should never leave them improvising something the rollout could have just done for them.**

---

URL: https://shapeofthesystem.com/guides/retrospective
Title: How to run a retrospective

A retrospective happens after the fire is out. The people in the room already half-remember why it went wrong, and the system they are talking about will hit this same class of failure again unless something structural changes. So build the fix into the _shape_ of the system rather than into everyone's resolve to be more careful next time. Any lesson you leave sitting in human memory is one the next engineer ends up rediscovering at the worst possible moment. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) turned on the last phase of the loop, the phase that makes the lifecycle a loop instead of a line, because its output flows back to Triage as new work. The objective hasn't changed, but here it is restated for closing the loop: **minimise what the next engineer must hold in their head to avoid this class of failure, by moving the lesson out of memory and into the structure, and keep the blame on the system, not the people.** When two of the moves below pull against each other, you don't settle it with a slogan. You settle it by asking who controls the input and how wide the blast radius is. None of it is free.

I

## Reproduce the failure before you explain it

A cause you have not reproduced is a story you are telling yourself; rebuild the failure from the signals before you reason about why it happened.

A retro run on memory tends to drift toward [the most confident voice in the room rather than the most correct one](https://shapeofthesystem.com/glossary.html#g-most-confident-not-most-correct). So reconstruct the run instead of recounting it (tenet [XXIV](https://shapeofthesystem.com/index.html#XXIV)). Pull the timeline together from logs, traces and metrics, and then drive the system back into the failing state using those signals. The invariant you are about to assert - say, "a null tenant id slipped past the parser" - is only a hypothesis until a reproduction confirms it. Encode that reproduction as the thing every later fix has to satisfy, so the next person can re-run your reasoning instead of having to trust your recollection.

* **An escaped bug:** a failing test built from the exact inputs in the logs vs "we think it was the retry path", a guess no one can re-run.
* **A latency incident:** the trace and the saturated resource that pinned it, rather than "the database felt slow", a feeling with no artefact behind it.
* **A data corruption:** the offending record replayed through the real code path, not a whiteboard arrow from someone's memory of the on-call night.

> **Tension:** This pulls against the cost of the meeting and against simplicity (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)). A perfect reproduction of a rare race can cost more than the fix itself, so bound the effort to whatever pins the _cause_. And where you genuinely cannot reproduce it, write down the smallest piece of evidence that tells your hypothesis apart from its rivals rather than promoting a guess to a finding.

> **Ask yourself:** Have I rebuilt this failure from the signals, or am I about to assign a cause I can only assert, and could the next engineer re-run my reasoning without me in the room?

II

## Ask what the system let happen, not who did it

A competent person made a reasonable call given what they could see; the finding is the structure that made the wrong thing easy and the right thing hard.

The manifesto's premise is that correctness lives in the shape of the system and not in human vigilance, and the retro is where that premise gets tested under pressure. When process is the only thing left holding a boundary, it has to be [blameless by construction](https://shapeofthesystem.com/glossary.html#g-blameless-by-construction) (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)). Go looking for the person who erred and all you teach everyone is to hide the next one, which is how the signal goes dark. So re-aim the question at the structure. The deploy that took down production was reachable by one unguarded command, and the finding is the missing guard, not the hand on the keyboard.

* **A misconfiguration:** "the flag had no validation and a silent default" vs "they set it wrong", a verdict on a person that fixes nothing in the system.
* **A skipped step:** the runbook step that was easy to miss because nothing enforced it, rather than "they forgot", which leaves the same trap armed for the next on-call.
* **A bad deploy:** the absent canary that would have caught it, not the engineer who shipped on a Friday under a structure that allowed it.

> **Tension:** This pulls against accountability, and the two get confused all the time. Blameless does not mean consequence-free for the system. Name the structural gap sharply and own it, but don't let "the structure failed" turn into a place where a real ownership question can hide. The person is not the cause. The unowned gap still needs an owner, named and dated like every other follow-up below.

> **Ask yourself:** If the most careful engineer on the team had been at the keyboard, would the structure still have let this through, and is my finding about the system or about a person?

III

## Find where the signal was missing or silent

The failure that fired with no alert and the error that was swallowed are the real finding; the blind spot becomes a new signal.

A retro is partly an audit of your own observability, because every incident is also a report on what you couldn't see (tenet [XVIII](https://shapeofthesystem.com/index.html#XVIII)). Ask what would have caught this an hour sooner and you'll usually land on a spot where the system was guessing instead of knowing. Worse is the error that was caught and then swallowed (tenet [XIII](https://shapeofthesystem.com/index.html#XIII)), a failure mode that someone made invisible on purpose, so the system carried on serving wrong answers with a calm face. What you want out of this isn't "watch more carefully". It's a specific alert, or a removed `catch`, that makes the next instance impossible to miss.

* **A silent failure:** a new alert on the metric that moved first vs "we'll keep an eye on it", a promise of vigilance with no structure behind it.
* **A swallowed error:** delete the bare `except` that ate the exception so it surfaces and pages, rather than a log line no dashboard reads and no one is paged on.
* **A slow burn:** an SLO and a threshold that fires while there is still time to act, not a graph someone might notice after the customers do.

> **Tension:** This pulls hard against alert fatigue and against simplicity (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)). An alert that cries during every deploy just trains the team to mute it, and then you've [spent signal and bought noise](https://shapeofthesystem.com/glossary.html#g-spend-signal-bought-noise). Add the alert that distinguishes _this_ failure with a low false-positive rate, tie it to an owner who has to act, and delete two stale alerts for every one you add.

> **Ask yourself:** What single signal would have turned this incident from a surprise into a routine page, and is any failure mode here still being swallowed where no one will see it?

IV

## Convert the lesson into something that re-runs without you

The escaped bug becomes a permanent regression test and the near-miss an assertion; a lesson that lives only in memory or a slide is one you will relearn.

The reproduction you built to pin the cause isn't worth much until it is wired into the run so it fires on its own, forever, with nobody having to remember to check (tenet [XXIV](https://shapeofthesystem.com/index.html#XXIV)). A finding written in prose decays at the speed of attention. That same finding encoded as a test that fails in CI is a guardrail that outlives the meeting, the team, and the memory of the incident. So turn each confirmed cause into the cheapest mechanism that re-runs itself. The failing input becomes a regression test, and the violated invariant becomes an assertion that trips in staging long before it would ever reach production.

* **An escaped bug:** the reproduction promoted to a CI test that fails until fixed and stays forever vs an action item "be careful with null tenants", which no machine enforces.
* **A near-miss:** an assertion on the invariant that nearly broke, rather than a slide bullet that ages out of everyone's memory by the next sprint.
* **A config drift:** a check in the pipeline that rejects the bad shape at merge, not a wiki note that the next engineer never finds.

> **Tension:** This pulls against the cost of brittle tests ([XXI](https://shapeofthesystem.com/index.html#XXI), [XXIV](https://shapeofthesystem.com/index.html#XXIV)). A test pinned to some incidental detail breaks on every unrelated change, and then someone deletes it in frustration and the lesson goes with it. So assert on the _invariant_ that failed and not the surface of one particular run, and the guard survives refactors and carries on protecting the thing it was built to protect.

> **Ask yourself:** Will this lesson fire on its own the next time someone gets it wrong, or does it lean on a human remembering a meeting they weren't even in?

V

## Prefer removing the failure mode to adding a guard

The most reliable fix deletes the state that made the failure possible; the flag that cannot be misconfigured because it no longer exists beats any check you could add.

After an incident the reflex is to add things. A new validation, a new runbook step, another review gate. But every guard is more surface you have to maintain, and a guard can be forgotten or bypassed or set up wrong all by itself. Reach for subtraction first ([XXI](https://shapeofthesystem.com/index.html#XXI)), which means removing the state before you go and guard it. The configuration that caused the outage can't be set wrong if there's no longer a knob to set, and the irreversible path can't be taken by accident once it's deleted and replaced with a reversible one ([XX](https://shapeofthesystem.com/index.html#XX)). A failure mode you've removed needs no test, no alert, no vigilance at all. It's just gone.

* **A misconfigured flag:** delete the flag and hard-wire the one correct behaviour vs adding validation to a knob that shouldn't exist, a guard you now own forever.
* **A dangerous operation:** make it reversible, soft-delete then purge on a TTL, so the mistake is recoverable, rather than guarding an irreversible action that one slip still triggers.
* **A redundant code path:** remove the second way of doing the thing, not documenting which of the two is safe and trusting everyone to remember.

> **Tension:** This collides with the cost and risk of removal, and with reversibility ([XX](https://shapeofthesystem.com/index.html#XX)). Deleting a state is itself a change that can break some consumer you forgot about, so even the safe deletion still has to follow expand and contract: prove nothing depends on the state, sunset it through a deprecation window, then remove. Subtraction is the goal here. It isn't a licence to rip things out on incident-day adrenaline.

> **Ask yourself:** Can I delete the state that made this possible instead of guarding it, and if I have to keep it, why does it need to exist at all?

VI

## Give every follow-up one owner and an expiry, or it is theatre

An unowned, undated action list changes nothing; each follow-up is a tracked issue with a named owner and a date, or it did not survive the meeting.

A retro that ends on a slide of good intentions is [process with no structure behind it](https://shapeofthesystem.com/glossary.html#g-process-no-structure), and process is exactly what has to carry the load once code structure runs out ([XXV](https://shapeofthesystem.com/index.html#XXV)). An action item with no owner is the ticket nobody dares pick up. An item with no date is the one that slips behind every shiny new feature until the next incident reopens it. So attach a single owner of record and an expiry to each follow-up the moment it gets named ([XX](https://shapeofthesystem.com/index.html#XX)), and then "who is doing this, and by when?" gets answered in the room rather than relitigated at the next retro about the same failure.

* **A fix:** a tracked issue with one named owner and a due date vs "we should add a test", [a sentence with no one on the hook and no clock running](https://shapeofthesystem.com/glossary.html#g-no-one-on-hook-no-clock).
* **A guardrail:** an issue with an owner and a sunset on any temporary mitigation, rather than a permanent workaround that quietly becomes load-bearing.
* **An accepted risk:** a dated decision record naming who accepted it and when to revisit, not a silent shrug that reads as "fixed" to everyone who wasn't there.

> **Tension:** This pulls against the urge to fix everything, which is its own way of fixing nothing. Twenty owned action items with no slack is a list that ships none of them. Prioritise the few that close _this class_ of failure, give those real owners and dates, and then explicitly drop the rest instead of parking them in a backlog that rots ([XXI](https://shapeofthesystem.com/index.html#XXI)).

> **Ask yourself:** Does every follow-up here name one owner and one date, and if this exact incident recurs in six months, will I find the work tracked or just the good intention?

VII

## Feed the loop back; the output is issues, not a document

The deliverable is triage-ready work handed to the front of the lifecycle, plus an updated runbook; the written report is the by-product.

A retro whose only artefact is a write-up has [turned the loop back into a line](https://shapeofthesystem.com/glossary.html#g-loop-back-into-line), because the lesson terminates in a document instead of flowing into the next cycle ([XXV](https://shapeofthesystem.com/index.html#XXV)). The real output is structural change queued as work. A regression test, a new alert, a deleted flag, a deprecation, and each one of those is a tracked issue that re-enters Triage with an owner and some sense of its blast radius, ready to be planned and shipped like any other change. You update the runbook in the same breath, because the next on-call inherits your understanding through the procedure, not through having sat in the meeting. The report is there to explain the issues. It doesn't replace them.

* **A fix:** a triage-ready issue with a reproduction and acceptance criteria vs a paragraph in a doc that describes the fix but never becomes work.
* **A guardrail:** a new alert or test entering the lifecycle as scoped work, rather than a recommendation that lives and dies in the retro's minutes.
* **A runbook gap:** the procedure updated so the next responder acts faster, not a lesson that stayed in the heads of the people who were on the call.

> **Tension:** This pulls against the genuine value of the narrative and against premature closure. The story of what happened is worth writing once, as the single source the issues link back to ([XIV](https://shapeofthesystem.com/index.html#XIV)), but don't let polishing the document stand in for filing the work, and don't close the loop before the issues that prevent recurrence have actually been triaged. The by-product must not outrank the deliverable.

> **Ask yourself:** When this retro ends, does the front of the lifecycle have new, owned, triage-ready work and an updated runbook, or does it have only a document that no future cycle will execute?

## The through-line

Every move here is the manifesto's one move wearing the retrospective's clothes: **push the lesson out of human memory and into the structure of the system**. A reproduced cause, a finding aimed at the system rather than the person, a missing signal made loud, a lesson wired into a test that re-runs without you, a failure mode deleted instead of guarded, every follow-up owned and dated, and the whole thing fed back as work into the front of the loop. The next engineer should avoid this entire class of failure while knowing nothing about the incident that taught it, not because they read the report, but because the test fails, the alert fires, the flag is gone, and the runbook already tells them.

> **Write the fix for the person who will hit this class of failure next year, who never attended the retro and never will. Make the test catch it before they do, make the dangerous state impossible to reach, and never make them relearn in production a lesson the structure could have held for them.**

---

URL: https://shapeofthesystem.com/guides/retiring
Title: How to retire

A removal is the one change you can't have another go at. The feature got read far more than it was ever written, it's depended on by more callers than the author ever knew about, and you're pulling it out in a world that [keeps calling the old number long after you hung up](https://shapeofthesystem.com/glossary.html#g-calling-old-number). So put the proof of safety into the signals and into reversible steps. Don't lean on the engineer's conviction that nothing uses it. Any dependency you only believe is gone is one some caller will find again the moment the lights go out. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) turned on the far end of the lifecycle, where a removal is itself an issue that runs the whole pipeline, and this guide is how you do the destructive part without getting hurt. The objective hasn't changed, but here it is again for this phase: **minimise what a tired engineer must hold in their head to remove this safely, subject to bounding the blast radius of the irreversible deletion and of anything that still depends on it.** When two of the moves below pull against each other, you don't settle it with a slogan. You settle it on who controls the input and how wide the blast radius is. None of it is free.

I

## Prove nothing still depends on it before you remove it

Removal is gated on a fact you establish from signals, not a feeling; "I think nothing uses it" is a hostile claim until the telemetry agrees.

The thing you're about to delete has callers you've never met. A cron job in some other team's repo, a dashboard query, a client three releases behind. "Nothing uses this" is a claim about a world you don't control, so treat it as hostile until you've proven otherwise ([IV](https://shapeofthesystem.com/index.html#IV)) and make it observable instead of guessing ([XVIII](https://shapeofthesystem.com/index.html#XVIII)). Add a log line or a counter at the entry point, then watch live traffic across a whole business cycle - month-end, the quarterly batch, the seasonal spike - and grep the dependency graph for references, and only once you've done all that is removal a decision backed by a signal rather than a hope. [The reference you didn't search for is the page at 2am.](https://shapeofthesystem.com/glossary.html#g-reference-page-at-2am)

* **A code path:** an access counter that has read zero across a full cycle, and a graph search that finds no callers vs "I searched the main repo", [a sample that misses every other consumer](https://shapeofthesystem.com/glossary.html#g-sample-misses-every-other-consumer).
* **An API endpoint:** access logs that name every caller still hitting it vs the assumption that the deprecation email was read and acted on.
* **A table:** query telemetry and foreign-key references that show it cold vs a schema you eyeballed once and declared unused.

> **Tension:** This pulls against the cost of instrumenting and waiting ([XXI](https://shapeofthesystem.com/index.html#XXI), [XVII](https://shapeofthesystem.com/index.html#XVII)). You can't watch forever, and a rarely-used path may stay quiet for a quarter and then fire. Size the observation window to the real usage cycle, not the calendar you'd prefer. For a genuinely high-traffic surface a week of zero is proof. For a year-end job it isn't.

> **Ask yourself:** What signal, over what window, would convince a stranger that nothing depends on this, and have I actually got it, or am I about to delete on faith?

II

## Deprecate additively, with a window, for consumers you cannot force to upgrade

Mark it deprecated and keep serving the old contract through a published sunset window; the hard cut against clients three versions back is the breakage.

A contract has two sides and you only own one of them. The consumers you can't reach - old mobile builds, partner integrations, the script someone wrote in 2019 - are the ones that break loudest when you pull your side without warning. Name the boundary and version the contract ([XV](https://shapeofthesystem.com/index.html#XV)). Announce the deprecation, return a sunset header or a warning, and keep the old behaviour answerable through a window that's long enough for the slowest consumer you have to support to migrate. Optimise the whole thing for reversibility ([XX](https://shapeofthesystem.com/index.html#XX)) by making the deprecation a state you can extend rather than [a date you detonate](https://shapeofthesystem.com/glossary.html#g-date-you-detonate). Strict with new callers, tolerant of the old ones still draining away.

* **A public API:** a `Deprecation` and `Sunset` header plus a dated removal in the changelog vs a 410 shipped the day you decided, breaking every client that never saw the memo.
* **A config key:** read the old name and the new one through the window, logging each use of the old vs renaming it and letting every unupdated deployment crash on boot.
* **A library function:** a deprecation annotation and a major-version removal vs deleting the symbol in a patch release that downstream pinned to.

> **Tension:** This trades against the duty to forget and against simplicity ([XX](https://shapeofthesystem.com/index.html#XX), [XXI](https://shapeofthesystem.com/index.html#XXI)). A sunset window is dead weight you carry, and an indefinite one is just [the old thing with an apology attached](https://shapeofthesystem.com/glossary.html#g-old-thing-apology-attached). Put a real date and an owner on the window, instrument who is still using the old contract, and cut once the telemetry from section I says the stragglers are gone, not a day later.

> **Ask yourself:** Who is the slowest consumer I'm obliged to carry, when does their window actually close, and is the deprecation a state I can extend or a cliff I've already committed to?

III

## Contract in reverse, the mirror of expand-then-contract

Switch reads off it, stop writing to it, let it go cold, then drop; every intermediate state stays runnable and reversible, never the drop-and-rename cliff.

The expansion that brought this thing in was sequenced so you could back out cheaply, and its removal deserves the same discipline ([XX](https://shapeofthesystem.com/index.html#XX)). A removal done in one transaction is a bet you've forbidden yourself from losing. If the drop is wrong there's no toggle back, only a restore from backup in the middle of an incident. Run the contraction as steps that each leave a working, revertible system. Divert reads to the replacement and confirm parity, stop new writes and watch the thing stop changing, let it sit cold long enough to [trust the silence](https://shapeofthesystem.com/glossary.html#g-trust-the-silence), and only then drop. Each step is a config change you can undo, not a migration you can only get out of by writing another one.

* **A column:** stop reading it, then stop writing it, then drop after it has been cold and observed vs a single migration that reads-renames-drops and strands every in-flight transaction.
* **A service:** drain traffic to the replacement, idle the old fleet but keep it bootable, then decommission vs powering it off and discovering the one caller that mattered.
* **A feature flag's losing branch:** route 100% to the keep side, bake, then delete the dead branch vs ripping out both branches and the flag in one commit.

> **Tension:** This pulls against simplicity ([XXI](https://shapeofthesystem.com/index.html#XXI)) and the cost of carrying two states at once. Each intermediate state is clutter, and a half-finished contraction left to rot is its own zombie. Sequence the steps tightly with a named owner driving them to completion, so "cold and observed" is a checked gate with a date, not a project that stalls at step two forever.

> **Ask yourself:** When the drop turns out to be wrong, is the recovery a config toggle or a restore-from-backup, and is every step between here and gone independently revertible?

IV

## Separate the decision to delete from the deletion

A reviewable removal plan, what goes, what is checked, the backout, then a second human on the irreversible drop; the fused find-and-delete one-liner erases the wrong thing at 2am.

Drop, truncate, and `rm -rf` are the catastrophic verbs of this phase, and the danger comes from fusing the decision to the effect ([XI](https://shapeofthesystem.com/index.html#XI)). A command that decides what to delete and deletes it in one breath can't be reviewed without paying for the mistake, so the very step that most needs scrutiny gets none. Split them. The removal plan is a pure artefact - the list of exactly what goes, the signals that gate it, the backout procedure - and you can review it to death at zero cost. The execution is the thin, approved step that runs it. Put a second pair of eyes on the irreversible drop ([XXV](https://shapeofthesystem.com/index.html#XXV)), because it's humans, not the runbook, that create the safety at the edge of the cliff.

* **A production table:** a reviewed plan naming the table, the backup taken, and the restore command, signed by a second engineer vs a `DROP TABLE` typed live from memory.
* **A bucket of files:** a dry-run that lists what the deletion would touch, checked before the real run vs a glob in a shell that matches one directory too many.
* **A batch of records:** a generated manifest of ids reviewed before execution vs a `DELETE` whose `WHERE` clause nobody read against the data it would actually hit.

> **Tension:** This trades against speed and against simplicity ([XXI](https://shapeofthesystem.com/index.html#XXI)). Four-eyes on every deletion is friction, and most deletions are trivial anyway. So scale the ceremony to the blast radius: a dead local branch needs no review at all, but dropping the orders table needs a named approver, a dry-run, and a backout. Decide the threshold by what is irreversible and how wide it reaches, not by how busy you happen to feel.

> **Ask yourself:** Could the person running this drop review the decision without being able to cause the damage by reviewing it, and for anything irreversible and wide, who is the second human and what is the backout?

V

## Kill the source of truth, not a copy, and leave nothing orphaned

When you remove the owner of a fact, remove or re-home its derivations and drain the in-flight obligations first; the cache or consumer that outlives its source is the bug.

A fact in a system has one owner, and then a trail of derivations, caches, search indexes, read replicas, materialised views, all of which exist only to serve it ([XIV](https://shapeofthesystem.com/index.html#XIV)). Delete the owner and leave the derivations behind, and now you have got a confident copy of a thing that no longer exists, [answering queries with a ghost](https://shapeofthesystem.com/glossary.html#g-answering-queries-with-ghost). So removal has to trace the trail. Remove or re-home every derivation, and before the source goes dark, drain what it still owes ([XII](https://shapeofthesystem.com/index.html#XII)): the queued jobs that will dereference it, the open handles, the requests still in flight mid-transaction ([VII](https://shapeofthesystem.com/index.html#VII)). Release what the thing acquired and finish off its obligations before you let it exit, otherwise the orphan becomes the incident.

* **A user record:** purge or re-key the cache, the search index, and the audit derivations that pointed at it vs deleting the row and serving a stale name from a cache for a month.
* **A queue's producer:** stop enqueuing, let the consumers drain the backlog to empty, then remove both vs killing the producer and leaving messages no one will ever process.
* **A primary store:** repoint or tear down the read replicas and the export pipeline that fed off it vs decommissioning the primary and leaving a replica serving reads forever.

> **Tension:** This pulls against the bounded window ([VI](https://shapeofthesystem.com/index.html#VI)) and against just getting the thing gone. Draining in-flight obligations can take longer than you want it to, and a drain with no deadline is really a decommission that never finishes. Give the drain a deadline ([VI](https://shapeofthesystem.com/index.html#VI)): wait for the backlog to clear inside a bounded window, then escalate the stragglers explicitly rather than blocking the removal on a queue that will not empty.

> **Ask yourself:** What derivations and consumers point at this fact, have I re-homed or removed every one, and has the in-flight work it still owes drained to empty within a deadline?

VI

## Honour the duty to forget; destroy the data you must

Soft-delete for recoverability, but data you are obliged to destroy needs a true hard-delete path and an encoded retention policy; "keep forever" is breach surface and legal liability.

Not all removal is meant to be reversible, and confusing the two classes is its own kind of bug. Most deletions want a soft-delete and a grace period so a mistake stays recoverable ([XX](https://shapeofthesystem.com/index.html#XX)). But some data you are _obliged_ to destroy, once past a retention limit, or on a deletion right being exercised, or when the lawful basis ends, and for that class "soft-deleted but still on disk" is not deleted at all. It is hostile data you are now liable for ([IV](https://shapeofthesystem.com/index.html#IV)), widening the blast radius of any breach and the surface of any subpoena. So encode the retention policy as a TTL the system enforces, hold the minimum that the law and the purpose require ([XVI](https://shapeofthesystem.com/index.html#XVI)), and build a real hard-delete path that actually reaches the backups and the derived copies, not just the live row.

* **An expired record:** a TTL the store enforces and a hard-delete that sweeps backups vs a `deleted_at` flag that leaves the personal data sitting in every snapshot indefinitely.
* **A deletion request:** a pipeline that erases the row, the derivations, and the exports within the promised window vs a soft-delete that satisfies the UI and breaches the obligation.
* **A retired dataset:** a classified, time-boxed destruction with the policy in code vs [an "archive" that quietly becomes a permanent copy nobody is allowed to forget](https://shapeofthesystem.com/glossary.html#g-archive-permanent-copy).

> **Tension:** Hard-delete and recoverability are flatly opposed, and getting the choice wrong either loses data you needed or keeps data you were obliged to destroy. Resolve it by data class, decided up front in the removal plan and not at the keyboard. Recoverable internal state gets a soft-delete and a grace period. Regulated or rights-bearing data gets a hard-delete path and an enforced TTL. Default neither to keep-forever nor to shred-on-sight.

> **Ask yourself:** Which class is this data, recoverable or duty-bound-to-destroy, and for the duty-bound part does the hard-delete actually reach the backups and the derived copies, or just the row the UI shows?

VII

## Delete the code, the config, the flag, and the docs together; subtraction is the win

A half-removal that leaves dead code, a zombie flag, or a stale doc is worse than none; the state you do not have cannot be wrong.

The whole point of retiring a thing is to make the system smaller, and the deepest win in the whole manifesto is that the state you remove can never be misconfigured, never drift, never lie ([XXI](https://shapeofthesystem.com/index.html#XXI)). A removal that deletes the feature but leaves its dead code, its now-meaningless flag, its config keys, and a doc that still describes it has not shrunk the system at all. It has added a trap. The next reader runs into a flag that does nothing, a function no caller reaches, a runbook for a service that is already gone, and a name or a doc describing a thing that no longer exists is worse than silence, because it actively misleads ([XXII](https://shapeofthesystem.com/index.html#XXII)). So finish the subtraction. Pull the code, the config, the flag, and the documentation in the same change, so [nothing left behind names the absence](https://shapeofthesystem.com/glossary.html#g-nothing-left-behind).

* **A retired feature:** the handler, its flag, its config, its tests, and its doc section all gone in one removal vs a dead code path guarded by a flag that is wired to nothing.
* **A removed setting:** the key deleted from the schema, the defaults, and the deployment manifests vs a config value every environment still sets and nobody reads.
* **A decommissioned service:** its runbook, its dashboards, and its on-call rotation retired with it vs a page in the wiki that sends the next incident toward a host that no longer answers.

> **Tension:** This pulls against the reversibility you built into sections II and III. Deleting code, config, and docs in one stroke is the opposite of the cautious cold-then-drop sequence, and doing it too early removes the rollback you might still need. So order it. Keep the seams while the thing is still draining and being watched, and do the full subtraction only once it is provably cold, so the cleanup follows the proof rather than racing it.

> **Ask yourself:** After this change, is there any code, flag, config, or doc left that still names the thing I removed, and would the next reader be misled into thinking it still exists?

VIII

## Confirm it is gone, and stays gone

[Watch for the resurrection](https://shapeofthesystem.com/glossary.html#g-watch-for-resurrection): the caller that reappears, the flag re-added, the table a migration recreates; an alert or a test that fails if the retired thing comes back is what keeps it retired.

A thing isn't retired the moment you delete it. It's retired when it stays gone, and the usual fate of something you removed is that it comes back. A revert restores the flag. A copied migration recreates the table. A new feature reintroduces the endpoint because nobody knew it had been killed on purpose. So push the proof past the deletion ([XVIII](https://shapeofthesystem.com/index.html#XVIII)): alert if traffic shows up at the supposedly-dead endpoint, fail the build if the forbidden symbol comes back, and encode the absence as an invariant that a test enforces ([XXIV](https://shapeofthesystem.com/index.html#XXIV)) so the removal can be reproduced and defends itself. A removal nobody can verify stayed done is one that quietly undoes itself.

* **A killed endpoint:** an alert that fires on any request to the retired route, catching the client or the revert that brought it back vs assuming silence means success.
* **A deleted table:** a migration test that fails if the schema recreates it vs a teammate's branch quietly reintroducing it three sprints later.
* **A removed flag:** a lint rule or a test that rejects the flag name reappearing vs the zombie flag springing back in a copied config block.

> **Tension:** This trades against simplicity and the cost of carrying guards forever ([XXI](https://shapeofthesystem.com/index.html#XXI)). An alert and a test that defend an absence are themselves state you now maintain, and a removal-guard outliving the risk it guarded is exactly the kind of cruft this phase exists to delete. Keep the guard while resurrection is a live risk, give it an owner and a sunset, and retire the guard too once the thing could not plausibly return.

> **Ask yourself:** If this comes back next quarter, by revert or by a migration that recreates it, what fails loudly, and have I encoded the absence as a check rather than trusting that everyone remembers it was deliberate?

## The through-line

Every move here is the manifesto's one move dressed up for retirement: **push correctness out of human vigilance and into the structure of the system**. At the end of the lifecycle that means pushing the proof that this is safe to remove out of "I think nothing uses it" and into the signals and the reversible steps, so the thing goes and stays gone without dragging anything else out with it. Gated on telemetry, deprecated with a window, contracted in reverse, the decision split off from the irreversible drop, no derivation orphaned, the duty to forget honoured, the code and config and flag and docs all subtracted together, and an alert that fires if it ever comes back. The next engineer should be able to trust that this is gone without holding in their head why it was safe to remove. Not because they remembered to check, but because the signals proved it, the steps were reversible until the last one, and the path back was never left lying around to take by accident.

> **Remove the thing for the engineer who will meet its absence cold, long after you've forgotten it existed. Make the deletion something the signals earned, not something you believed; make the irreversible drop hard to take by accident and impossible to take alone; and leave nothing behind that names the thing you killed or quietly brings it back to life.**

---

URL: https://shapeofthesystem.com/guides/investigate
Title: How to investigate

An investigation gets opened when something you do not yet understand has you blocked. The person running it has less context than the bug does, and it closes only once the unknown has shrunk enough that you can act. So spend the inquiry and not your luck. Drive at the answer with some method, rather than hoping that staring harder at it will work. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) turned on investigation - not a tidy stage you pass through but a mode you drop into mid-flight, and it has two faces. The forward face is the SPIKE, where you de-risk an approach you have not built yet. The backward face is the DEBUG, where you diagnose a defect that already exists. The objective is the same as ever, just restated for this phase: **reduce the single unknown that is blocking you for the least spend that produces a trustworthy answer, subject to bounding how far the investigation itself can dig before it owes a result.** When two of the moves below pull against each other, no slogan resolves it. What resolves it is which unknown is load-bearing, and how wide the blast radius would be if you acted on a guess and got it wrong. None of this is free.

I

## Name the one question, and time-box the answer

An investigation with no stated question and no clock is a rabbit hole that bills by the hour; bound the spend before you open the dig.

A spike that "explores the options" and a debug that "looks into the flakiness" both have the same defect, which is that there is no stated condition bounding the spend ([VII](https://shapeofthesystem.com/index.html#VII)). Turn the vague unease into one question you can actually check, and then put a clock on it, because otherwise an investigation is a queue of hypotheses that just grows and grows until something caps it ([VII](https://shapeofthesystem.com/index.html#VII)). Work out up front what you are willing to spend, and also what you will do if the box closes with the question still open - escalate, ship the workaround, accept the risk. The clock is not a failure. It is the move you planned in advance so that a two-hour question does not quietly eat a fortnight.

* **A spike:** "can this API hold 2k writes/sec under our payload, answered in a day" vs "evaluate the datastore", an open-ended survey with no finish line.
* **A debug:** "why does this one job return null for tenant 7", not "investigate the data issues", a brief that quietly grows to own every oddity in the table.
* **A box expiring:** a written "spent the budget, here's what we know and what we'd try next", rather than the silent slide into a week nobody decided to spend.

> **Tension:** This pulls against the duty to prove, not guess ([XXIV](https://shapeofthesystem.com/index.html#XXIV)). A clock can cut an investigation off one step before the answer, and a too-tight box rewards the plausible guess over the proven one. Size the box to the blast radius of being wrong: a reversible spike gets a short clock, a root-cause for a payments corruption gets the time it actually needs. Bound the spend, do not starve the proof.

> **Ask yourself:** What is the single question whose answer unblocks me, and what will I do the moment the clock runs out with it still open?

II

## Reproduce it deterministically first

You cannot fix or de-risk what you cannot summon on demand; an intermittent reproduction is half the investigation, so spend on pinning the inputs before you spend on theories.

The reproduction is the test you do not have yet ([XXIV](https://shapeofthesystem.com/index.html#XXIV)), and until it runs deterministically every result downstream of it is just [noise dressed as a finding](https://shapeofthesystem.com/glossary.html#g-noise-dressed-as-finding). Pin the inputs, the seed, the clock, the environment, the data fixture. Strip the variables out until the failure either appears or vanishes when you tell it to. A flaky repro is not a smaller version of a solid one - it is a different problem and a harder one, because every hypothesis you test against it inherits its randomness, so you can never really tell a fix from a coincidence.

* **A debug:** a captured request, fixed seed, and frozen clock that fail every run vs "it happens sometimes in prod", a report you cannot interrogate.
* **A spike:** a load harness with a pinned payload and a fixed concurrency, not a hand-run that was fast "the couple of times I tried it" under no real contention.
* **An intermittent failure:** narrow the surface until the intermittent becomes reliable (it is concurrency, or a clock, or an ordering, tenet [IX](https://shapeofthesystem.com/index.html#IX)), rather than testing fixes against a coin flip and trusting the flips that agreed with you.

> **Tension:** This trades against the time-box ([VII](https://shapeofthesystem.com/index.html#VII)). Chasing a fully deterministic repro can itself consume the whole box, and some failures are irreducibly statistical. Then make the _rate_ the measurement: pin everything you can, quantify the residual ("fails 3% under this load"), and treat that number as the thing your fix must move, rather than demanding a determinism the system does not have.

> **Ask yourself:** Can I make this failure appear and disappear on command, and if not, exactly which input am I still failing to control?

III

## Form a falsifiable hypothesis; bisect, don't flail

Decide what would prove you wrong before you look, then halve the search space each step; the scattershot fix that "might help" is [a guess wearing a lab coat](https://shapeofthesystem.com/glossary.html#g-guess-wearing-lab-coat).

A hypothesis you cannot falsify is not a theory, it is just a hope, and [hope does not](https://shapeofthesystem.com/glossary.html#g-hope-does-not-converge) converge ([XXIV](https://shapeofthesystem.com/index.html#XXIV)). State the prediction sharply enough that a single observation can kill it ("if it's the cache, clearing it fixes the repro from move II"), and then design the next step to cut the remaining unknown in half rather than to confirm what you already think. Bisection is binary search over causes. Every probe should rule out half the space, so that a hundred suspects fall in seven steps instead of a hundred lucky pokes.

* **A regression:** `git bisect` over the suspect range to land on the one commit vs reading every diff since the last good release, hoping the cause looks guilty.
* **A spike's risk:** "the unknown is whether the queue survives a 10x burst; test that one thing first", not building the whole prototype and discovering the risk last.
* **A layered system:** halve it, confirm the bad value at the service boundary before opening the database, rather than changing three layers at once and learning nothing from a fix that worked.

> **Tension:** This pulls against the cheap fix ([XXI](https://shapeofthesystem.com/index.html#XXI)). Sometimes the one-line "just clear the cache" resolves the symptom faster than the bisect resolves the cause, and for a reversible, low-blast-radius issue that can be the right trade. But log that you treated the symptom and left the cause unproven, so it is a recorded debt ([XXV](https://shapeofthesystem.com/index.html#XXV)), not a mystery that returns next quarter wearing a new face.

> **Ask yourself:** What single observation would prove my current theory wrong, and does my next step halve the search space or merely flatter my hunch?

IV

## Cash in the observability you built

Investigation is where the signals you emitted earlier pay their rent; read the trace, the metric, and the swallowed error before you add a single new probe, and treat every blind spot as a logging gap to fix.

The structured log, the trace id, the metric you instrumented were all a deposit against exactly this moment ([XVIII](https://shapeofthesystem.com/index.html#XVIII)), so spend them before you start guessing. Follow the request across the boundary by its correlation id, read the error you actually caught instead of the one you imagined catching, and let the signal you already have narrow the search for free ([XIII](https://shapeofthesystem.com/index.html#XIII)). Where the trail goes dark, that darkness is a finding in itself. It is a place the system failed to make its own behaviour legible, and the fix carries forward as a probe you added, not as a mystery you happened to squint past this once.

* **A debug:** pull the trace for the failing request id and read where the latency actually went vs reasoning about where it "should" be slow from the architecture diagram.
* **A swallowed error:** find the `catch` that logged nothing and the exception it ate (the wrong state that learned to hide, tenet [XIII](https://shapeofthesystem.com/index.html#XIII)), not inferring the failure from its distant downstream symptom.
* **A blind spot:** add the missing log or span the moment you wish you had it, so the next investigation reads the answer rather than rediscovering this same dead end.

> **Tension:** This trades against the duty to stay quiet in steady state ([XVIII](https://shapeofthesystem.com/index.html#XVIII)). Under pressure the instinct is to bolt debug logging on everywhere and ship it, and you end up leaving the system noisier than you found it. Put the probe where the trail actually went dark. Give it the same owner and the same level discipline you'd give any other signal, and once the diagnosis lands, take the scaffolding logs back out.

> **Ask yourself:** What does the telemetry I already emit tell me before I add anything, and where it tells me nothing, is that the bug hiding or my instrumentation missing?

V

## Distrust the narrative and the wall clock

"It started Tuesday" and "nothing changed" are unreliable inputs; trust a reproduction and a measurement over the story, and never order events by wall-clock timestamps.

The human account of when and why a failure began is a hostile input ([IV](https://shapeofthesystem.com/index.html#IV)). Memory compresses. "Nothing changed" really means "nothing I noticed", and the reported start date is the day someone _looked_, not the day it broke. Build the timeline back up from artefacts you can verify - the deploy log, the commit graph, the first bad row - rather than from the recollection that happens to feel confident. And don't trust the clock either. Wall-clock timestamps across machines skew and leap and reorder, so any sequence you build out of them is a [race condition in your reasoning](https://shapeofthesystem.com/glossary.html#g-race-condition-in-reasoning) ([XXIII](https://shapeofthesystem.com/index.html#XXIII)) rather than a fact.

* **A "sudden" outage:** the metric that shows the slow climb began a fortnight ago vs the story that it "started this morning", which only dates the complaint.
* **A "nothing changed" claim:** the config diff or dependency bump that did change, not the honest belief of someone who did not touch the part that moved.
* **An ordering across services:** reconstruct cause from a logical sequence (a trace, a monotonic counter, a causal token) vs sorting two servers' log lines by their disagreeing clocks ([XXIII](https://shapeofthesystem.com/index.html#XXIII), [IX](https://shapeofthesystem.com/index.html#IX)).

> **Tension:** This pulls against listening to your reporter ([IV](https://shapeofthesystem.com/index.html#IV)). The narrative is an untrustworthy _fact_ but it makes an excellent _lead_. "It started Tuesday" is wrong as a timestamp and gold as a hint about which deploy to bisect first. So mine the story for where to point the verification, and then let the artefact decide what actually happened - never the recollection.

> **Ask yourself:** Which "facts" in this report are someone's memory rather than a measured artefact, and have I ordered the events by causality or by clocks that lie?

VI

## Spike forward, then throw the spike away

The deliverable of a spike is knowledge, not code; if the prototype must survive, it stops being a spike and has to be parsed and owned like anything else that ships.

A spike buys you an answer to one question by cutting every corner that doesn't bear on that question - no error handling, no edge cases, no tests, hard-coded everything. That's the right thing to do, and it's exactly why the code becomes a liability the moment the answer is in hand. The honest end of a spike is to delete the code and keep the finding ([XX](https://shapeofthesystem.com/index.html#XX)). The dishonest end is the demo that "works", which quietly slides into production while keeping all its spike-grade shortcuts, so the unparsed input ([III](https://shapeofthesystem.com/index.html#III)) and the unowned module ([VII](https://shapeofthesystem.com/index.html#VII)) are now load-bearing under traffic nobody ever hardened it for.

* **A throwaway probe:** "the answer is yes, here is the decision record, the branch is deleted", not a `wip-spike` branch that drifts into `main` six weeks later.
* **A prototype that must live:** stop calling it a spike and re-cut it properly, parsing inputs and owning lifecycles, rather than shipping the corner-cutting unchanged.
* **A captured finding:** a recommendation with the numbers and the rejected options vs a Slack "yeah it'll work", a conclusion no one can audit or revisit.

> **Tension:** This trades against the sunk cost of working code ([XX](https://shapeofthesystem.com/index.html#XX)). The spike runs, and deleting a thing that works feels like waste, and that's exactly the pressure that turns prototypes into unowned production. Keep whatever is cheap to rebuild from the recorded finding and throw the rest away. The code's only job was to teach you something, and it already has.

> **Ask yourself:** Is what survives this spike a documented answer, and if any code is surviving with it, am I prepared to parse and own it as real, or am I just refusing to delete it?

VII

## The output is a diagnosis and a failing test, not a fix

Separate finding the cause from fixing it; hand the next phase a proven root cause and a red test, and record what you ruled out so no one re-runs the dig you just finished.

The investigation ends when the unknown is reduced, and that's a different act from repairing it ([XI](https://shapeofthesystem.com/index.html#XI)). Run the two together and you're tempted by the fix that makes the symptom vanish without ever proving the cause - the change that works for a reason you never pinned down and then breaks again on its own schedule. So close with two artefacts instead: a root cause you can demonstrate, and a failing test that captures the defect ([XXIV](https://shapeofthesystem.com/index.html#XXIV)), so the fix has a finish line and the bug can't ever return unobserved. Then write down the dead ends, the hypotheses you killed and how you killed them, so the diagnosis is an owned, citable fact ([XIV](https://shapeofthesystem.com/index.html#XIV)) and not [folklore the next person re-derives from scratch](https://shapeofthesystem.com/glossary.html#g-folklore-rederived) ([XXV](https://shapeofthesystem.com/index.html#XXV)).

* **A debug handoff:** "root cause is the unbounded retry, here's the red test that reproduces it", not "I changed a few things and it seems better now", a fix with no proof and no guard.
* **A spike handoff:** the decision record with the bounded answer and its evidence vs "I think it'll scale", an opinion the next person must re-investigate from zero.
* **A ruled-out list:** "it is not the cache, not the clock, not the index, here's how each was eliminated", so the path is a citable record ([XIV](https://shapeofthesystem.com/index.html#XIV)), not a maze re-walked next quarter.

> **Tension:** This pulls against momentum ([XI](https://shapeofthesystem.com/index.html#XI)). When the cause is finally in view the fix is sitting right there, and the urge to fuse the two and ship is strong, especially mid-incident. For a reversible, low-blast-radius change that can be the right call. For anything else the red test isn't negotiable, because a fix with no failing test is just a diagnosis you've decided to forget the moment it passes.

> **Ask yourself:** Can I prove the cause rather than just having quieted the symptom, and have I left behind a red test and a list of what I ruled out, so no one investigates this twice?

## The through-line

Every move here is the manifesto's one move wearing investigation's clothes: **push what you learn out of your head and into the structure the system carries, a reproduction, a failing test, a recorded diagnosis, so no one pays for this dig again.** You get there by reducing the one load-bearing unknown with method, forward as a spike or backward as a debug: a bounded question, a deterministic repro, a falsifiable hypothesis bisected to ground, the telemetry cashed in, the narrative distrusted, the spike thrown away, and a diagnosis handed on with a red test and a ruled-out list. The forward spike and the backward debug are the same discipline pointed in opposite directions, and they both end the same way: not with a hunch that worked, but with an answer the next person can trust without rebuilding it.

> **Investigate for the person who will hit this same wall after you, knowing only what you leave written. Spend the inquiry on the one unknown that blocks you, prove the answer rather than guessing it lucky, and hand on a diagnosis and a failing test so the wall is never hit blind twice.**
