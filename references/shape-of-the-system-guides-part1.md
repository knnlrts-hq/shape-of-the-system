# The Shape of the System - Guides (Part 1)

> Source: https://shapeofthesystem.com/guides/index.html

URL: https://shapeofthesystem.com/guides/
Title: How-to: the manifesto, by phase

[`MANIFESTO.md`](https://shapeofthesystem.com/index.html) states 25 domain-general tenets. These guides take those same tenets and project them onto the lifecycle of an issue. They follow it from the moment it arrives, through running in production, and on to the loop that turns what you learn into the next issue, and then to tearing the thing back out again. Each guide keeps the manifesto's form - a bold thesis, the failure it prevents, contrast bullets, the tension it creates, and a question to ask mid-work - and it cites the tenets it draws on by number. What you are after never really changes from one phase to the next, only the clothes it wears: _minimise what a tired engineer must hold in their head to make a correct change, subject to a bounded blast radius for anything an attacker or an unlucky caller controls._

An issue moves through seven phases from arrival to running:

* [**Triage**](https://shapeofthesystem.com/guides/triage.html): decide whether the issue is real, how urgently it moves, and who owns it next, by the evidence and the blast radius rather than the reporter's volume.
* [**Planning**](https://shapeofthesystem.com/guides/planning.html): turn a fuzzy want into a bounded, owned, reversible plan an implementer can execute while ignorant of 99% of what you hold in your head.
* [**Implementing**](https://shapeofthesystem.com/guides/implementing.html): build the change so the illegal state can't be built and the hostile input can't get in, and write the test that pins each move as you make it.
* [**Integrate**](https://shapeofthesystem.com/guides/integrating.html): wire the change into the whole, where the failures live in the join and not in any one part. This is the lifecycle face of the companion [`THE-SHAPE-OF-THE-WHOLE.md`](https://shapeofthesystem.com/the-shape-of-the-whole.html): map the substrate two services secretly share, give the invariant that spans them a home, compose the control loops on purpose, and probe the path end to end before a user does.
* [**Reviewing**](https://shapeofthesystem.com/guides/reviewing.html): a reading order that confirms correctness was pushed into the structure, sorted by blast radius into must-fix and consider.
* [**Verify**](https://shapeofthesystem.com/guides/verify.html): prove the change actually resolves the issue and breaks nothing, in a running system, against the criteria triage and planning set.
* [**Ship & operate**](https://shapeofthesystem.com/guides/operating.html): release it so a mistake is cheap, and keep it healthy once it is live.

Two more phases close the arc:

* [**Retrospective**](https://shapeofthesystem.com/guides/retrospective.html): after an incident or a notable ship, turn what happened into a structural change (a test, an alert, a guardrail, a deleted state), blaming the system rather than the person, and feed the result back to Triage as new work. This is what makes the lifecycle a loop and not a line.
* [**Retire**](https://shapeofthesystem.com/guides/retiring.html): the end of life. Remove a feature, service, flag, table, or dataset so nothing that still depends on it breaks and it stays gone. A removal is itself an issue that runs the whole pipeline; this guide is how to do the destructive part safely.

And one thing that is not a phase but a mode:

* [**Investigate**](https://shapeofthesystem.com/guides/investigate.html): the mode you drop into when an unknown blocks you, in two faces, a forward _spike_ to de-risk an approach you have not built and a backward _debug_ to diagnose a defect that already exists. You enter it from inside planning, implementing, or operating, reduce the one unknown, and return.

The lifecycle is a loop and not a line. Operating throws up new issues, a retrospective takes the worst of them and turns it into structural change and then hands it back to triage, and at some point what you built gets retired. Writing the automated tests sits inside **Implementing**, where you pin each move with a test while the reasoning is still fresh in your head. **Verify** is a separate, later phase, and it proves the change resolves the issue in a running system, which is a different question from "are the units tested".

Sometimes a move in one guide pulls against a move in another. When that happens the way out is the manifesto's, not a slogan: who controls the input, and how wide is the blast radius. Wide and someone else's, you pay now. Contained and yours, you can defer it, but write down why.

The tenets these guides cite are not original to this repo. Each tenet in [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) carries an inline `> *Lineage:*` line crediting its sources, and the full bibliography lives in that file's **Appendix: Sources & Influences**.

---


---

URL: https://shapeofthesystem.com/guides/triage
Title: How to triage

An incoming issue shows up framed by someone who saw a symptom, scored its urgency by how much it hurt them, and now wants your queue rearranged around it. Triage is the gate. It decides whether that report earns any of your time, how soon, and whose. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) turned on triage: admitting and ranking an incoming issue without yet deciding how to fix it. The objective hasn't changed, but it gets restated for this phase: **decide whether an issue is real, how urgently it must move, and who owns it next, spending only as much as the decision needs and no more.** When two of the moves below pull against each other, the thing that settles it is never how loud the reporter was. It's who controls the input and how wide the blast radius is. And none of it is free.

I

## Treat the report as a hostile, unreliable input

The reporter's framing and asserted severity are claims from an untrusted source; re-derive the real problem and bound the claim before you spend on it.

A bug report is data crossing a trust boundary. A human saw a symptom, guessed at a cause, and attached a "critical" they have every reason to inflate. Treat it as hostile until validated ([IV](https://shapeofthesystem.com/index.html#IV)), not because the reporter is lying, but because their framing is unvalidated input, and acting on it unchecked is how you burn a whole day on a problem that was never there. So don't trust what the report says it is. Re-derive what actually happened from the evidence, and bound the claim to what the evidence supports before it earns a slot in the queue.

* **A "data loss" report:** confirm a row actually vanished from the store, not a stale cache or a filtered view, before you page the on-call.
* **An asserted "P0":** re-derive severity from who is affected and how, rather than accepting the priority the reporter typed into the field.
* **A "your service is down":** check whether their request even reached you, not assuming the fault is yours because the symptom surfaced on their screen.

> **Tension:** This pulls against responsiveness. Validating every claim before you react can stall a genuine fire while you sit there asking for repro steps. Bound the _spend_, not the urgency: a cheap sanity check is not a forensic audit, and a report that smells like data corruption gets validated fast and in parallel with raising the alarm, not after it.

> **Ask yourself:** What does the evidence actually show, as opposed to what the reporter asserts, and have I bounded the claim before it costs anyone a slot?

II

## Reproduce before you rank; an unreproducible bug is a rumour

Get a deterministic repro or mark the issue unconfirmed; you cannot size, prioritise, or hand off what you cannot make happen on demand.

Ranking an issue you cannot reproduce is ranking a feeling. A repro is the triage-phase test ([XXIV](https://shapeofthesystem.com/index.html#XXIV)): the executable proof that the problem exists and the yardstick everything downstream measures against. Without one you are guessing at scope, guessing at severity, and handing the next phase a ghost to chase. So either pin the issue to a deterministic sequence that makes it fire every time, or label it unconfirmed and rank it as what it actually is, [a rumour with a screenshot](https://shapeofthesystem.com/glossary.html#g-rumour-with-a-screenshot), not a sized piece of work.

* **A flaky failure:** find the condition that makes it deterministic (the ordering, the timezone, the cold cache), not "it happens sometimes under load".
* **A repro you have:** attach it to the issue as the artefact the next phase inherits, rather than a prose description nobody can replay.
* **An issue you cannot reproduce:** mark it unconfirmed and rank it below anything proven, not slotting an unverified claim above real, demonstrated work.

> **Tension:** This pulls against urgency on the genuinely rare. Some real issues resist reproduction precisely because they are intermittent, and "unconfirmed" must not turn into a bin where serious-but-rare bugs go to die. When the unconfirmed claim is high blast radius (corruption, a security hole), the right move is a bounded investigation to _get_ the repro, not a quiet downgrade.

> **Ask yourself:** Can I make this happen on demand, and if not, have I ranked it as the rumour it currently is rather than the fact it is dressed as?

III

## Rank by blast radius, not by who is shouting

Severity is who and what is affected and how wide; an attacker-controlled or data-corrupting issue outranks a cosmetic one no matter how loudly the cosmetic one is reported.

The queue is a scarce shared resource, and the loudest reporter is not the widest problem. Rank by blast radius ([IV](https://shapeofthesystem.com/index.html#IV), [XIX](https://shapeofthesystem.com/index.html#XIX)). A bug reachable by an attacker-controlled input, or one that silently corrupts data, threatens everyone and leaves damage that outlives the fix, so it outranks a misaligned button that a hundred people noticed and complained about. Volume tells you about attention, not about harm. Let the radius of who and what is affected set the order, and let the manifesto's blast-radius objective break the ties that the shouting would otherwise win.

* **A corruption bug:** the silent data-corruptor that affects a few now and spreads outranks the cosmetic flaw everyone can see, because one compounds and the other only annoys.
* **An attacker-reachable path:** ranked by what a hostile input could do through it, not by whether anyone has complained yet.
* **A loud but contained annoyance:** sized by its actual reach, rather than promoted because the thread is long and the reporter is senior.

> **Tension:** This pulls against the real cost of loud, low-severity pain. A cosmetic issue that blocks a flagship demo or erodes a key account can carry business blast radius that the technical severity misses. Fold that into the radius honestly, as affected-and-how-wide, so "blast radius" never becomes an excuse to ignore who is hurting. But volume on its own still never reorders the queue.

> **Ask yourself:** Who and what does this actually affect and how far does the damage spread, and am I ranking by that radius or by the decibels?

IV

## Triage on the signals you shipped, not on a guess

The metrics, traces, and error rates tell you the real scope and severity; if you cannot tell how many are hit, that blindness is itself an issue to record.

A guessed scope is a number you invented under pressure. You shipped observability so that the question "how many users hit this, how often, since when?" has an answer in the data rather than in the room ([XVIII](https://shapeofthesystem.com/index.html#XVIII)). Triage on that. Let the error rate, the trace, and the affected-tenant count size the issue, because they see the blast radius your intuition cannot. And when the signal is missing, when you genuinely cannot tell how wide this is, that is not a reason to guess. It is an observability gap, and the gap gets filed as its own issue rather than papered over with a confident estimate.

* **A new error:** read the rate and the first-seen timestamp to bound when it started and how fast it is spreading, not eyeballing severity from a single report.
* **A "widespread" claim:** check the affected-user count in the telemetry, rather than trusting an adjective.
* **A scope you cannot measure:** record the missing signal as a gap to close, not inventing a number to fill the priority field.

> **Tension:** This pulls against speed when the dashboards are slow or the query is hard. Don't let a perfect measurement block an obvious page: when the signal clearly shows a fire, act on it, and when it is genuinely absent, an explicit "scope unknown, observability gap filed" is a more honest input to ranking than a fabricated percentage.

> **Ask yourself:** What do the signals say about who and how many are hit, and if they say nothing, have I filed the blindness as its own issue instead of guessing?

V

## Give it one owner of record and a title that reveals the risk

An issue with no single owner is the one nobody acts on; the title must carry the failure mode, not a vague gesture at the symptom.

Process is the structure that catches what slips between people ([XXV](https://shapeofthesystem.com/index.html#XXV)), and an unowned issue is the first thing to slip. Everyone assumes someone else has it, so it sits untouched through the whole incident. Give every triaged issue exactly one owner of record - the single person accountable for its next move - so that "who has this?" is never the first thing anyone asks once the outage is under way. And the title is the most-read line of the issue, so spend it on the load-bearing risk instead of on a label for the symptom ([XXII](https://shapeofthesystem.com/index.html#XXII)). A title that names the failure mode tells a cold reader what is at stake before they have even opened the thing.

* **An owner of record:** one named person accountable for the next step, not a team alias that diffuses into nobody.
* **A revealing title:** "unbounded retry storms a flaky agent" carries the failure mode, unlike "fix reconnect", which hides the risk until someone opens the ticket.
* **A handed-off issue:** ownership transfers explicitly to a named person, rather than being dropped into a shared queue where it ages unclaimed.

> **Tension:** This is about a single accountable owner, not a single worker. Naming one owner of record must not become a bottleneck that blocks the issue when that person is away; the owner is accountable for the next move, which can be reassignment, and the title must reveal the one risk without trying to [encode the whole investigation in a slug](https://shapeofthesystem.com/glossary.html#g-encode-investigation-in-slug).

> **Ask yourself:** If this breaks while I am away, does exactly one person know they own the next move, and could a cold reader predict the risk from the title alone?

VI

## Decide the disposition explicitly, and write down why

Fix-now, schedule, needs-a-spike, or won't-fix is a reversible decision recorded with its reason; the silent "we'll get to it" is [a zombie ticket that rots in the queue](https://shapeofthesystem.com/glossary.html#g-zombie-ticket-rots).

Triage exists to produce a decision, and once a decision is made and recorded it is something you can later reverse on evidence ([XX](https://shapeofthesystem.com/index.html#XX)). So state the disposition outright - fix-now, schedule, needs-a-spike, or won't-fix - and write the reason down next to it. The reason is the thing that lets a future reader reopen the call when the world changes, instead of having to re-argue it from nothing. A non-decision is just a silent swallow ([XIII](https://shapeofthesystem.com/index.html#XIII)). The issue you neither act on nor close becomes a zombie. It isn't alive enough to fix and it isn't dead enough to forget, and it silts up the queue and the next triage along with it.

* **A won't-fix:** closed with the reason recorded, so it can be reopened on new evidence, not left open forever as a guilty maybe.
* **A needs-a-spike:** dispositioned as exactly that with the open question named, rather than parked in an ambiguous "investigating" that never resolves.
* **An explicit fix-now:** ranked and recorded with its justification, unlike the silent "we'll get to it" that commits nobody and decays into a zombie ticket.

> **Tension:** This pulls against the cost of deciding under uncertainty. Forcing a disposition when you genuinely lack the information can fossilise a wrong call; the honest move is then "needs-a-spike" with the unknown named, which is itself an explicit decision, not the false comfort of leaving it open and unranked.

> **Ask yourself:** Has every issue left this gate with an explicit disposition and a recorded reason, or have I left one in the limbo that becomes a zombie?

VII

## Keep triage bounded; it decides whether, not how

Time-box triage and resist debugging or designing the fix inside it; hand the real work to the next phase rather than letting the gate absorb it.

Triage is a queue, and an unbounded queue is the failure that turns up later ([VII](https://shapeofthesystem.com/index.html#VII)). Once triage starts solving issues rather than ranking them it stops draining, the backlog builds up behind it, and the gate turns into the very bottleneck it was supposed to stop. Do the smallest thing that settles whether and how urgently, and take away the temptation to do any more than that ([XXI](https://shapeofthesystem.com/index.html#XXI)). That smallest action is the whole job. The deep debugging, the root-cause hunt, the design of the actual fix - all of that belongs to a later phase that has its own time and its own owner. Time-box it, decide, and pass the real work on with whatever you learned stapled to it.

* **A tempting fix:** route it to the next phase with the repro and signals attached, rather than debugging it to ground inside the triage slot.
* **A time-box:** a bounded budget per issue that forces a disposition, not an open-ended investigation that quietly becomes the work.
* **A genuinely unknowable call:** dispositioned as needs-a-spike and handed off, instead of designing the spike's solution while still inside triage.

> **Tension:** This pulls against the pull to just fix it now. A trivial, obvious, low-radius fix can sometimes be cheaper to land on the spot than to formally hand off, and forcing every such case through the full pipeline is its own waste. Allow that only when the fix is genuinely small and reversible; the moment it needs real debugging or design, it has left triage and must be handed on.

> **Ask yourself:** Have I done the least that settles whether and how urgently, and am I about to hand off the real work, or am I quietly doing the next phase's job inside this one?

## The through-line

Every move here is the manifesto's one move wearing triage's clothes: **push the ranking out of the loudest voice and onto the evidence and the blast radius, so the queue is ordered by what an issue threatens, not by how loudly it was reported.** A report validated as a hostile input, an issue reproduced before anyone ranks it, a queue ordered by who and what gets harmed, severity read off the signals you shipped, one owner and a revealing title, an explicit disposition with its reason next to it, and a gate that stays bounded to whether and not how. The next phase ought to inherit a decision it can trust and act on cold, because by then triage has already proved the issue is real, sized it by what it actually threatens, and named who moves it next.

> **Rank by what the evidence shows and how far the damage spreads, never by how loudly it was reported. Decide whether and how urgently, write down why, give it one owner, and hand the how to the phase that owns it. The issue you neither act on nor close is the one that hurts you later.**

---

URL: https://shapeofthesystem.com/guides/planning
Title: How to plan

A plan gets read far more often than it gets written, and the person executing it knows less than you do right now, and it's committed to before the world stops moving. So build the correctness into the _shape_ of the plan rather than into the planner's memory. Any constraint you keep only in your head is one the implementer is going to rediscover, usually at the worst possible moment. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) pointed at planning itself, which the manifesto calls the process layer (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)) that the code tenets fall back on. The objective hasn't changed, only the wording for this phase: **minimise what the implementer must reconstruct to make the change correctly, subject to bounding the blast radius of the irreversible and cross-team parts of the work.** When two of the moves below pull against each other, you don't resolve it with a slogan. You resolve it by asking who controls the input and how wide the blast radius is. None of it is free.

I

## Bound the unknown before you commit to it

An estimate given before the unknowns are bounded is a number you invented; the underspecified requirement and the cross-team dependency are the hostile inputs of planning.

A plan inherits its correctness from inputs it doesn't control. A stakeholder's half-formed want. An API another team hasn't built yet. A "we'll figure it out". Treat each one as hostile until it's proven otherwise (tenet [IV](https://shapeofthesystem.com/index.html#IV)). Don't trust what the request _asserts_ it needs - re-derive what it actually needs, and bound the size of every unknown before you spend an estimate on it. "It looked fine on the slide" is a value you accepted without re-deriving what it actually needs, and that's exactly how the wrong plan ships.

* **A feature:** a one-line spike to settle the open question, _then_ size the known work vs an estimate that silently prices in a guess nobody flagged.
* **A migration:** confirm the data has the shape you assume before you commit a cutover date, rather than meeting the real null-rate at 2am, mid-cutover.
* **A dependency:** a written contract and a date you verified vs "they said it'd be ready", an authority the other side merely asserted about itself.

> **Tension:** This pulls against simplicity (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)). Don't spike every line into the ground; bound the _unknowns_, not the knowns. The questions worth a spike are the ones where being wrong moves the date or the approach. Settle those, assume the rest, and write down what you assumed.

> **Ask yourself:** What's the worst the unbounded part could turn out to be, and have I bounded it before anyone treats my estimate as a promise?

II

## Anchor every fact to one owner; kill the ambient context

A plan that depends on what was "discussed" depends on a thing the reader cannot reach; show where each constraint comes from.

Globals are invisible state that gets mutated somewhere else, and a plan has them too. The decision made in a meeting. The constraint living in someone's memory. The "as agreed" with no link attached. Each one is an ambient dependency with no override point (tenet [II](https://shapeofthesystem.com/index.html#II)), so the reader has to reconstruct invisible context before they touch anything. Give every fact in the plan exactly one authoritative owner and link it (tenet [XIV](https://shapeofthesystem.com/index.html#XIV)). Everything else in the document is a view of that fact, marked as derived - not a second copy that's going to quietly disagree with the first.

* **A constraint:** "must stay under the 200ms edge budget, see \[perf doc\]" vs "needs to be fast", a fact with no owner and no number.
* **A decision:** a linked design record that says _why_ this approach won vs a conclusion with no trail, re-argued at every standup.
* **A dependency's status:** the tracker is the single truth, not tracker plus Slack plus a spreadsheet, three beliefs about the same work.

> **Tension:** This is paid for in brevity. Linking every fact bloats the plan toward a citation swamp. Anchor the _load-bearing_ facts, the ones a wrong assumption about would change the work, and let locality (tenet [I](https://shapeofthesystem.com/index.html#I)) carry the obvious rest.

> **Ask yourself:** If two versions of this constraint disagreed at 3am, which is authoritative, and can the implementer reach it from the plan alone?

III

## Write "done" once, as the contract

Define the finished state as acceptance criteria at the top, so "is it done?" cannot be re-litigated at review by everyone who forgot.

Validation answers "is this okay?" at review time and then throws the answer away, so the question gets asked again and some people answer it differently. Parse instead (tenet [III](https://shapeofthesystem.com/index.html#III)). Turn the fuzzy want into a narrower, checkable thing _once_: a list of criteria that's the contract between planner, implementer, and reviewer (tenet [XV](https://shapeofthesystem.com/index.html#XV)) and the executable test of done (tenet [XXIV](https://shapeofthesystem.com/index.html#XXIV)). Model the work as one state rather than a soup of booleans. It's `triage | ready | in-progress | blocked | done`, so "shipped but not reviewed" is untypeable instead of being an argument.

* **A feature:** "the button is disabled on submit and the request is deduped by id", a criterion you can check vs "handle double-clicks somehow".
* **A bugfix:** "a regression test reproduces the original report and now passes" vs "fix the crash", done when someone feels it is.
* **A spike:** "produces a decision record with a recommendation and the rejected options". A spike with no defined output is a meeting.

> **Tension:** This cuts the other way against discovery. Some work genuinely can't state its done-criteria up front. Then the criterion _is_ the spike's output (above): name what the spike must produce, and don't let "exploratory" mean "unbounded".

> **Ask yourself:** Could a stranger confirm this is done from the criteria alone, without me in the room, and is every criterion something they can actually check?

IV

## Cap the scope; the uncapped plan is the OOM

Anything whose size the requester or the discovered work controls grows without limit unless you give it a ceiling.

"Improve performance". "Clean up the module". "Support all the cases". Each one is caller-driven growth with no bound on it, which is the planning version of the unbounded queue that fails later in production (tenet [VII](https://shapeofthesystem.com/index.html#VII)). Cap the scope explicitly and split the moment the work crosses the ceiling. And reach for _fewer_ states before you reach for more (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)): the issue you don't open can't go stale, and the flag you don't add can't be misconfigured.

* **A feature:** "ship search over titles; full-text over bodies is a separate issue" vs "add search", which quietly grows to own indexing, ranking, and i18n.
* **A refactor:** a bounded slice with its own done-criteria vs "tidy as we go", the scope that eats every sprint it touches.
* **A backlog:** delete the stale ticket ("we might do it" is what the archive is for), rather than a graveyard nobody dares close.

> **Tension:** This pulls against YAGNI (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)). A scope _ceiling_ is not a missing feature; it's the difference between a plan and a liability. Cap what external input or discovered work can grow; don't pre-limit the genuinely fixed. YAGNI applies to features, not to limits.

> **Ask yourself:** What's the maximum this can grow to, who controls that growth, me or the requester, and where does it split when it crosses the line?

V

## Separate the decision from the doing

Make "which approach, and why" a standalone, reviewable artefact; make the implementation the thin part that merely realises it.

The catastrophic verbs of planning - commit to an architecture, schedule the migration, promise the date - get their danger from being fused to their reasoning. A plan that decides the approach while it executes can never be reviewed without paying to build it, so you end up under-scrutinising the exact decision that most needs proof. Split them (tenet [XI](https://shapeofthesystem.com/index.html#XI)). A design doc or spike is `decideApproach(constraints) -> plan`, a pure thing you can hammer with review and four-eyes at zero cost, and the implementation is the small wrapper that runs an approved plan. This seam is what makes dry-run, sign-off, and a clean rollback possible. They all hook in right here.

* **An architecture:** a written design with the alternatives and the tradeoff, reviewed before a line is cut vs an approach that only exists once it's half-built and expensive to change.
* **A migration:** a reviewable manifest of exactly what moves, dry-run first vs fusing the decision and the `apply` into one irreversible step (tenet [XI](https://shapeofthesystem.com/index.html#XI)).
* **A risky change:** a named approver signs the plan before it runs (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)), not an approach waved through by whoever happened to merge it.

> **Tension:** The split lets the plan go stale (a TOCTOU window, tenet [IX](https://shapeofthesystem.com/index.html#IX)); the world moves between deciding and doing. Pin the plan to the assumptions it was computed against and re-check them at kickoff. Things change between sign-off and kickoff. The API shipped with a different shape, the requirement shifted under you, the team reorganised. So kickoff has to re-confirm the assumptions the plan leans on before it runs, otherwise you go and execute a decision that the facts have already overtaken. Only skip the seam where the change is cheap and you can undo it - a design doc for a one-line fix you can roll back is just ceremony.

> **Ask yourself:** Can I review this decision to death _without_ having built it, and will the assumptions it rests on still hold when the doing starts?

VI

## Sequence for reversibility; refuse the big bang

Order the work so every increment is independently shippable and revertible; the irreversible one-shot is a bet you've forbidden yourself from losing gracefully.

The plan is going to be wrong about something. The only thing in question is how much that wrongness costs. Sequence for cheap retreat (tenet [XX](https://shapeofthesystem.com/index.html#XX)): expand to contract, behind a flag, ramped, with each step leaving a state you can run and roll back. The big-bang rewrite and the drop-and-rename cutover aren't bold. They're plans with no losing move in them, and at some point you are going to need a losing move. Getting reversibility right at plan time is the thing that lets you ship into reality, watch (tenet [XVIII](https://shapeofthesystem.com/index.html#XVIII)), and back out again without an archaeology dig.

* **A feature:** flag-gated, ramped 1% to 100%, so a bad release is a config toggle, not a launch you can only undo by shipping again.
* **A schema change:** expand, backfill, dual-write, switch reads, _then_ drop, every intermediate state runnable vs the one-transaction cutover that's a cliff.
* **A model swap:** shadow on live traffic and promote on evidence, write to a new partition and swap pointers, not overwriting the only thing that could have saved you.

> **Tension:** This trades against simplicity (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)) and the duty to forget. Every seam and flag is clutter until something uses it, so add one only when you can name the _second_ real thing that will go through it, with an owner and a sunset. And reversibility runs into deletion duty: keep increments rollback-able, but decide retention per data class in the plan instead of defaulting to keep-forever.

> **Ask yourself:** When this is wrong in a year, is the fix a scalpel or a demolition, and can I name the second thing that will use any seam I'm adding?

VII

## Name the failure modes and the degraded path in the plan, not the incident

State up front how this can fail and what it costs, and for every risky dependency name the fallback; an unlisted risk is a wrong state that learned to hide.

When a risk stays invisible right up until it fires, the plan is a happy-path lie and the implementer ends up inheriting failure modes that nobody decided how to handle. Make them legible _in the plan_ (tenet [XIII](https://shapeofthesystem.com/index.html#XIII)). List how it breaks, and for each dependency that can die, decide now whether the system drops a feature or drops the milestone (tenet [XIX](https://shapeofthesystem.com/index.html#XIX)). What separates an incident from an outage is whether the fallback got designed before anyone needed it.

* **A dependency:** "if the recommender is down, render the page without it", a tier decided in advance, not discovering there's no fallback during the outage.
* **A migration:** the rollback procedure written _beside_ the forward plan, not "we'll figure out rollback if we need it", at the worst possible moment.
* **A tenant-facing feature:** the per-tenant quota named in the plan, not one greedy customer taking down the shared substrate nobody bulkheaded.

> **Tension:** This pulls against simplicity (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)). Not every risk earns a designed fallback, and an untested degraded path is just a second bug waiting for the worst moment to show up. Plan the tiers you'll actually build and rehearse. For the rest, name the risk and accept it out loud rather than hiding it.

> **Ask yourself:** When the riskiest part of this fails, what is the smallest thing we lose, and did I decide that here, or am I leaving it for the pager?

VIII

## Give every artefact an owner and an expiry; title it to reveal

Every issue, flag, and epic has one owner of record and a sunset, and its title encodes the one fact a reader gets wrong without it.

Process is structure for when code structure runs out (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)). The unowned ticket is the one nobody dares touch during the incident, and the flag with no expiry is the zombie branch that springs back a year later. Give each artefact a single owner so "who owns this?" is never the first question of the outage, and a sunset so the plan doesn't silt up with scaffolding that nobody is ever going to delete (tenet [XX](https://shapeofthesystem.com/index.html#XX)). And spend the title - the most-read line of the whole plan - to reveal the load-bearing fact rather than to label (tenet [XXII](https://shapeofthesystem.com/index.html#XXII)).

* **An issue:** "Bound retry loop in ACP reconnect (unbounded, storms a flaky agent)", title carries the risk, not "fix reconnect", which hides it until the incident.
* **A flag:** an owner and a removal date attached the day it's created, not a permanent branch nobody remembers the purpose of.
* **A cache or quota:** a named owner and a staleness budget in the plan, not a derived copy with no invalidation path back to the truth (tenet [XIV](https://shapeofthesystem.com/index.html#XIV)).

> **Tension:** This is about precision, not length. A title that encodes the invariant can drift away from it, so don't cram every fact in (`migrate-db-with-rollback-and-flag-and-backfill`). Reveal the one fact a reader gets wrong and let the linked plan carry the rest (tenet [I](https://shapeofthesystem.com/index.html#I)).

> **Ask yourself:** Does every issue, flag, and epic here name one owner and a sunset, so no one has to ask "who owns this?" mid-incident, and could a reader predict the work and its risk from the title alone?

## The through-line

Every move here is the manifesto's one move wearing planning's clothes: **push correctness out of the planner's vigilance and into the shape of the plan**, bounded unknowns, owned facts, a contract for done, a capped scope, a decision split from its effect, a reversible sequence, named failure modes, and an owner for everything. The person who picks this up should be able to do the right thing while ignorant of 99% of what you held in your head, and not because they remembered to ask. Because the plan already told them, and the wrong path was never something they could express in the first place.

> **Write the plan for the person who will pick it up cold while a deadline burns, knowing less than you know now. Make the right next step the obvious one, make the irreversible one hard to take by accident, and never make them reconstruct what the plan could have carried for them.**

---

URL: https://shapeofthesystem.com/guides/implementing
Title: How to implement

Code gets read far more than it gets written, and it gets changed more often than it gets read, and then it runs out in a world that fails partially, at the worst possible moment, while you're asleep. Implementing is the phase where [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) stops being advice and turns into the actual diff, so you want correctness built into the _shape_ of what you write rather than into whoever happens to be paying attention next time round. The objective here is the manifesto's, taken straight: **minimise what a tired engineer must hold in their head to make a correct change, subject to keeping the blast radius bounded for anything an attacker or an unlucky caller controls.** Most of the moves below buy you the first part. The ones that add code to contain failure are paying for the second. When the two pull against each other, sort it out by working out who controls the input and how wide the blast radius goes. None of it is free. And this is also where most of the code-level tenets finally turn into a diff, which is why this phase runs longer than the gate phases on either side of it.

I

## Re-check the plan against the world before you build

The plan was computed against a snapshot the world may no longer match; confirm its assumptions still hold at the first line, not the last.

A plan handed off to implementation is a compare-and-swap sitting there waiting to fail. The schema it assumed, the API it was aimed at, the invariant it leaned on - any of those might have moved since it was written (tenet [XI](https://shapeofthesystem.com/index.html#XI)'s TOCTOU). Re-read the assumptions the plan wrote down and check them against the code as it actually is _now_, before you commit to the shape. Applying a stale plan with your eyes shut is the exact race the plan got split up to avoid. Trust what the code says now and not what the plan recorded back then. "It was true last sprint" isn't the same thing as "it is true".

* **A schema assumption:** read the migration state before writing the query the plan assumed, not coding against the shape from the design doc, now two migrations stale.
* **A dependency contract:** check the version actually deployed, not trusting the interface the plan named, since renamed.
* **A flag's state:** confirm what the flag currently gates, not assuming the rollout the plan described already finished.

> **Tension:** This pulls against momentum. Re-deriving the whole plan at implementation time is waste, and it's a refusal to start. Re-check only the _load-bearing_ assumptions, the ones whose being wrong would change the approach, and carry on with the rest.

> **Ask yourself:** Which assumption would quietly corrupt this work if it had changed since the plan was written, and have I actually looked, or am I just trusting the snapshot?

II

## Parse at the door; make the illegal state unrepresentable

Turn unstructured input into a typed, constrained value once at the boundary, so the bad shape can't be built or passed inward, and a well-formed value can still be hostile.

Validation keeps re-asking "is this okay?" at thirty-nine call sites and then the fortieth one forgets. Parsing answers "what is this, exactly?" once and hands back a narrower thing whose validity is carried in how it's represented ([III](https://shapeofthesystem.com/index.html#III)). Cross the boundary by changing the type (`UnvalidatedInput` to `ValidatedInput`) so the raw form physically can't reach the database call. Then guard whatever the type can't encode ([IV](https://shapeofthesystem.com/index.html#IV)): cap the size before you allocate anything, re-derive identity from the verified token instead of whatever the payload claims, and bound the array lengths an attacker got to pick. Model the UI as a discriminated union so "spinner _and_ stale data" is untypeable, rather than three booleans that between them encode five nonsense states.

* **Backend:** parse the request body into a typed value at the handler, bounded in size first, not passing the raw map inward and re-checking fields everywhere.
* **Frontend:** `loading | error | loaded(data)` as one state vs three booleans that can encode "loaded and erroring".
* **Storage:** a `NOT NULL`, a `CHECK`, a unique index. The schema refuses the bad row for every writer, including the migration and the `psql` prompt.

> **Tension:** This cuts against locality and re-validation ([I](https://shapeofthesystem.com/index.html#I), [IV](https://shapeofthesystem.com/index.html#IV)). Re-parsing at every internal hop is clutter, and it's a latency tax that reduces no threat. Parse once at each _real_ boundary, the process edge, the deserialisation point, the privilege change, and carry the parsed type inward, so internal callers trust the type and not the wire.

> **Ask yourself:** Past this line, is it structurally impossible to be holding the raw, unchecked form, or am I just adding one more check that someone downstream can skip?

III

## Keep the reasoning local; give every ambient dependency one seam

A reader should verify this code from itself and its declared inputs; every clock, RNG, and client it touches reaches it through exactly one override point.

When understanding one function needs you to know the call order of three others, plus a flag set in some constructor, plus a global that gets mutated somewhere else, you haven't written a function. You've written a puzzle spread out across the repo ([I](https://shapeofthesystem.com/index.html#I)). Derive behaviour from the props and the arguments, not from action-at-a-distance. And the ambient dependencies (`now()`, `random()`, the HTTP client, the environment) each need one declared seam a test can reach ([II](https://shapeofthesystem.com/index.html#II)), or else the same inputs give you different outputs and reproducing anything needs a séance. A _controlled_ clock is fine. An uncontrolled `Date.now()` four frames down with no override is the flake you'll be chasing for days.

* **Backend:** a handler reading request-scoped, explicitly-passed config vs one reaching into a process-global mutated by middleware.
* **Frontend:** a component deriving everything from props and local state vs one whose behaviour depends on a `useEffect` three files away mutating shared context.
* **Testing seam:** a function reachable via an injected `clock` and `httpClient` is reproducible, vs a hardcoded `Date.now()` and a module-level client buried deep.

> **Tension:** This trades against single source of truth ([XIV](https://shapeofthesystem.com/index.html#XIV)) and DRY. Inlining everything just to stay self-contained will eventually duplicate the authoritative definition of some fact, and then the copies drift. Keep the _control flow and invariants_ local, but let _named, owned_ shared facts live elsewhere behind an explicit dependency. Copy the stuff that's only coincidentally similar; unify only what genuinely has to change together.

> **Ask yourself:** To talk myself into believing this is correct, how far from this screen do I have to look, and could a test pin this behaviour down through a single declared override?

IV

## Name to reveal, not to label

A name is the cheapest documentation and the most-read token you write; encode the one fact a reader gets wrong without it, because a misleading name is worse than none.

The reader meets the name before they ever get to the body, and a precise one lets them skip the body altogether: `retryWithBackoff` tells you more than `handle`, and `pendingChargesByAccount` more than `data` ([XXII](https://shapeofthesystem.com/index.html#XXII)). A misleading name is worse than no name, because it installs a false model that the next reader then debugs against for an hour. So encode the load-bearing fact the type can't already carry - the unit, the ordering, whether there's a side effect - and stop there.

* **Backend:** `chargeOnceIdempotent(key)` warns of the semantics vs `doCharge()`, which hides them until the duplicate-billing incident.
* **Data:** `revenue_usd_cents` is unambiguous everywhere vs `amount`, which invites the unit-mismatch bug that ships a 100x error.
* **Frontend:** `useDebouncedSearch` says when it fires vs `useSearch`, which makes the reader open the file every time.

> **Tension:** A name is a second copy of the invariant it encodes ([XIV](https://shapeofthesystem.com/index.html#XIV)), and a copy can drift: rename `chargeOnceIdempotent` everywhere the day idempotency gets dropped, or else the name now lies, which is the precise failure it was warning about in the first place. Let the type ([III](https://shapeofthesystem.com/index.html#III)) carry the invariant wherever it can, and keep the name for facts no type captures: units, ordering, whether there's a side effect. And don't go encoding everything; `getUserByIdWithRetryAndCacheFromPrimaryReplica` reveals nothing by trying to reveal the lot. Precision, not length.

> **Ask yourself:** Could a reader predict what this does, its units, and its caveats from the name on its own, and is this name carrying a fact no type already carries?

V

## Keep the responsive path clear, and deadline every wait you don't control

A path that owes a deadline must never wait inline on work whose completion depends on a party you don't control, and every cross-boundary wait has a cutoff.

A request handler, a UI thread, a frame budget - each one owes a heartbeat to some user's eye or a watchdog, and the moment it synchronously calls a slow network, or a lock held by who-knows-what, its responsiveness is now hostage to a stranger's worst day ([V](https://shapeofthesystem.com/index.html#V)). Get that work off the responsive path and make it observable. `async/await` and a pending state, or a job queue and a `202`, or an off-thread load the frame reads if it's ready. And a cross-boundary call with no timeout is a bet you're going to lose ([VI](https://shapeofthesystem.com/index.html#VI)), because a hung dependency with no deadline doesn't fail. It spreads. It eats your threads, then your caller's threads, and one slow database melts the whole fleet.

* **Frontend:** hand a heavy parse to a worker and render pending, not a synchronous `fetch` that freezes scroll and input.
* **Backend:** enqueue the third-party call, return `202`, surface "queue full" as `503`, rather than tying tail latency to their bad day until the pool starves.
* **The long-job exception:** a six-hour batch gets progress, heartbeat, and cancellation, _not_ a wall-clock deadline that murders correct work at hour five.

> **Tension:** The deadline has to actually cancel, and then there's the data-dependent case. A timeout that doesn't cancel and propagate just orphans the slow work, and it might fire off a duplicate, so it's only safe when the op is cancellable or idempotent ([X](https://shapeofthesystem.com/index.html#X)). And in-process work whose cost scales with input you don't bound - say a client-side sort over user data - _is_ an uncontrolled-latency path even though it's "yours". Measure it at realistic scale.

> **Ask yourself:** On this responsive path, am I waiting on anything whose worst-case latency I don't control, and if it never comes back, does my system look dead or just degraded?

VI

## Measure on a monotonic clock; order with logic, not the wall clock

Wall-clock time is a hostile input: it steps backwards, skews across machines, and cannot establish which event came first; measure durations monotonically and order with logic.

The deadlines you just set, and any ordering you lean on, will break if you trust the wall clock ([XXIII](https://shapeofthesystem.com/index.html#XXIII)). Measure each duration, deadline, and timeout from a _monotonic_ source, because the wall clock jumps backwards on an NTP correction or a leap second, and a deadline measured against it can fire instantly or never fire at all. Don't decide which of two events happened first by comparing timestamps across machines - their clocks disagree. Use a logical clock or a fenced sequence ([IX](https://shapeofthesystem.com/index.html#IX)). And a TTL or token expiry checked against the wall clock can be shifted by a clock jump, or by a client that's lying to you.

* **Durations:** elapsed time read from a monotonic clock vs `end - start` on the wall clock, which goes negative the moment NTP steps it back.
* **Ordering:** a logical clock or a fenced sequence across hosts, not a `created_at` comparison that clock skew silently reorders.
* **Expiry:** a lease measured on a monotonic base, not a wall-clock deadline an NTP step or a lying peer can shift.

> **Tension:** The wall clock isn't useless. It's the only thing that answers "what time is it for a human?" Use it to show a timestamp and to fire at a calendar moment. Just don't ever measure an interval with it or settle an order with it, because those are the two things it can't be trusted to do.

> **Ask yourself:** Am I measuring a _duration_ (use a monotonic clock) or asserting an _order_ across machines (use logical ordering), and would a backward clock jump or a lying peer break this?

VII

## Bound what callers can create; own and release what you acquire

Every resource a caller can ask for in a loop gets a ceiling, and everything you acquire has exactly one owner that releases it on every exit path, including error and panic.

Connections, threads, queue depth, retries, recursion, payload size - anything a caller can ask for over and over is an OOM or a DoS waiting to be set off, whether by an attacker or by your own retry storm ([VII](https://shapeofthesystem.com/index.html#VII)). Give caller-driven and time-unbounded growth a ceiling. The twelve months of the year don't need one. And everything _you_ acquire - a task, a timer, a subprocess, a subscription, a file handle, a lock - is an orphan-in-waiting until something releases it on every path out ([VIII](https://shapeofthesystem.com/index.html#VIII)). The runtime reclaims memory and nothing else, never external resources, so use the scoping construct where there is one (`with`, `defer`, RAII) and release by hand only where there isn't.

* **Backend:** a fixed pool with wait-or-reject degrades into `503`s, unlike unbounded thread creation per request turning a spike into a death spiral.
* **Frontend:** a listener registered on mount and torn down on unmount, not the missing cleanup that leaks the screen the user already left.
* **Data:** cap batch size and parallelism, rather than one skewed key OOMing the cluster.

> **Tension:** This pulls against YAGNI ([XXI](https://shapeofthesystem.com/index.html#XXI)). Not every list needs a configurable max today, and premature limits turn into wrong limits that page you at 3am. Sort it out by who controls the growth: caller-, input-, or time-driven growth always gets a ceiling, and a fixed set doesn't. The owner rule, though, isn't negotiable the way the ceiling is.

> **Ask yourself:** What's the maximum this can grow to, who controls that, and on every exit path, including the panic, what releases what I acquired?

VIII

## Measure before you optimise, but fix caller-controlled complexity on sight

Performance is a property you measure, not a vibe, so profile before you trade clarity for speed; the exception is super-linear cost in caller- or attacker-controlled size, which is a correctness bug you fix without a profiler.

Most performance work is "measure first, then make the common case fast", and the cold 95% should stay legible, because that's where the next bug is hiding ([XVII](https://shapeofthesystem.com/index.html#XVII)). But there are two things you fix on recognition while you're writing them, no profiler needed. First, complexity that's super-linear in input a caller or attacker controls isn't a performance question at all, it's the DoS of ([IV](https://shapeofthesystem.com/index.html#IV)) and ([VII](https://shapeofthesystem.com/index.html#VII)), and "dev data was fine" is exactly how it ships. Second, the reliable antipatterns - the N+1 query, the per-row loop over a vectorisable op, the per-frame allocation in the hot loop.

* **Databases:** batch the N+1 into one query with a join or `IN`, not the innocent-looking loop that is 500 round-trips per request.
* **Data/ML:** vectorise or push the filter into the engine vs a per-row Python loop, hours vs seconds, dollars vs cents.
* **Caller-controlled size:** bound or rewrite the super-linear path on input an attacker sizes, not waiting for a profiler that only ever sees friendly dev data.

> **Tension:** This pulls against simplicity and the reader ([I](https://shapeofthesystem.com/index.html#I), [XXI](https://shapeofthesystem.com/index.html#XXI)). Every optimisation spends clarity, so buy it only where a profiler proved you had to, and leave the cold path readable. The carve-out is deliberately narrow: only caller-controlled complexity and the handful of known antipatterns are fix-on-sight, and everything else waits for a measurement.

> **Ask yourself:** Is this cost in caller-controlled size (bound it now, no profiler) or a known antipattern (fix it), or am I about to rewrite cold, readable code into clever code I never measured?

IX

## Make the mutation race-safe and replay-safe

If two actors can interleave between your check and your act, the check is a guess; and in a world of retries, the only safe operation is one that's harmless to repeat.

`if not exists: create`, `if balance ≥ amount: debit` - each of these is two operations pretending to be one, and where concurrent requests or overlapping runs can interleave, the window is invisible in review and devastating in production ([IX](https://shapeofthesystem.com/index.html#IX)). Fix it visibly. There's atomicity (`INSERT... ON CONFLICT`, compare-and-swap on a version), or serialisation (one owner, a consistent lock order), or commutativity (make the act idempotent so the race does no harm). And separately from all that, the lost ack and the redelivered message both mean the same attempt shows up twice, so key your writes by a stable id and make creates upserts ([X](https://shapeofthesystem.com/index.html#X)). That way retries, crash recovery, and at-least-once messaging are safe instead of corrupting.

* **Databases:** `UPDATE... WHERE balance >= amount` checking rows-affected vs read-modify-write across two statements.
* **Frontend:** disable on submit and dedupe by request id, not two rapid clicks double-charging.
* **Messaging:** consumers dedupe by message id, so at-least-once behaves like exactly-once where it counts.

> **Tension:** Idempotency keys and dedupe tables are real machinery with storage and expiry, so don't build them for a read that genuinely is safe to repeat. And "it's single-threaded" is the assumption that turns out wrong more often than any other once you're at scale. Pay for the machinery only where a repeat or an interleave actually touches money, or state, or the outside world.

> **Ask yourself:** Can two actors actually run this between my read and my act, and if this runs twice because something retried, does it come out the same as running it once?

X

## Make failure visible; never let it be swallowed

Make every way this can fail legible to the next reader without running it, and handle failure where the context to decide lives; the sin is the silent swallow, not the keyword.

When a failure tunnels up as an invisible exception through ten frames, the reader of any one frame can't see what might blow up beneath them, and the happy path is just a lie ([XIII](https://shapeofthesystem.com/index.html#XIII)). Make failure visible and impossible to ignore in whatever your language makes idiomatic - a `Result` or `(value, err)` that the tooling nags you to handle, a typed exception caught at one deliberate boundary, an error code in embedded - but never a bare `except:` or an empty `catch`. A swallowed error is just a wrong state that's learned how to hide. Then you pick your stance by blast radius. A glue script halts loudly on the first bad step, because if it carries on it corrupts everything downstream. A long-running service degrades ([XIX](https://shapeofthesystem.com/index.html#XIX)) instead, because halting it is an outage.

* **Backend:** `(value, err)` forces the caller to confront failure at the site where the context to handle it lives.
* **Frontend:** a fetch returning `{ ok } | { error }` renders the error state by design, not an unhandled rejection vanishing into the console.
* **Scripting:** `set -euo pipefail` so a failed step halts the chain, not the default that charges on, corrupting the next step.

> **Tension:** Fail-fast pulls against degrade ([XIX](https://shapeofthesystem.com/index.html#XIX)). Thread errors through everywhere and you drown the happy path, so let them propagate with as little ceremony as you can (`?`, one catch boundary) to where the decision context lives. Abort where a wrong result silently propagates. Degrade where staying up with less is the lesser harm.

> **Ask yourself:** Can the next reader see this call can fail just by reading it, and is there any path where the failure quietly disappears?

XI

## Emit the signal while you write the code, or there is nothing to observe

Correctness is a property of the running system; emit the signals that prove your invariants held, and instrument the failure modes, not just the happy path.

A partial failure hardly ever leaves a stack trace. What it leaves is a latency cliff, a rising error _rate_, a queue creeping up, a retry budget draining away, a fallback that nobody noticed for a week ([XVIII](https://shapeofthesystem.com/index.html#XVIII)). The signals that catch those things aren't added in production. They're written here, while you write the code. So as each piece goes in, emit what will later prove it worked, or show how it didn't: a trace id through every hop, counters on the rejection and retry paths, the breaker state, source-vs-cache drift, the deadline budget remaining, a bounded counter for missed frames. Instrument the failure path you just wrote, not only the happy one, because what you don't emit now can't be observed later, and you can't debug what you can't see.

* **Backend:** a trace id propagated through every hop and a counter on the rejection path vs a log line on success only, which goes quiet exactly when things break.
* **Frontend/embedded:** real-user monitoring and a bounded counter for missed deadlines, not a crash on a device you will never `ssh` into and never hear about.
* **Data/ML:** emit records-in against records-out, and freshness, because the model never throws, it just quietly gets worse as the world moves.

> **Tension:** Telemetry is itself an unbounded resource ([VII](https://shapeofthesystem.com/index.html#VII)) with a cost and a leak risk, so sample it, bound what you keep, and never log the secret. "Log everything" is its own kind of failure - the one signal you actually need gets drowned in the noise of the ones you didn't. Emit what proves an invariant, not whatever happened to be in scope.

> **Ask yourself:** When an invariant here breaks at 3am, what signal will say so, and am I emitting it now while I write the code, or only wishing later that I had?

XII

## Hold one source of truth; grant the least privilege

Every fact has one authoritative owner and the rest is derived; every component gets the narrowest authority that does its job, so a bug or breach is contained by what it was never granted.

The same fact in two places is really two facts, and they'll disagree the moment one update misses the other: the cache that drifts away from its rows, two services each holding a writable copy of "the user's plan" ([XIV](https://shapeofthesystem.com/index.html#XIV)). Pick the owner, derive the rest, and mark every deliberate copy with an invalidation path and a staleness budget. And hand out only the authority a component actually needs ([XVI](https://shapeofthesystem.com/index.html#XVI)), which is the runtime sibling of making over-reach unrepresentable. A function that takes the two fields it touches, rather than the god-object, tells the reader exactly what it can affect.

* **State:** server state is the source; the client cache is a _derived_ view with explicit invalidation vs a parallel kingdom of truth synced by hand.
* **Privilege:** the reporting job connects read-only, so an injection in it can't drop a table it has no grant to drop.
* **Tokens:** a scope narrow and short-lived vs a broad, long-lived credential that one leak turns into the keys to everything.

> **Tension:** Declared divergence is fine, it's the undeclared kind that's the bug ([XIV](https://shapeofthesystem.com/index.html#XIV)). Caches, replicas, and optimistic UI are valuable, deliberate duplications, and each one needs a named owner, an invalidation path, and a reconciliation point. An undeclared copy is a bug. A declared, invalidated, reconciled one is engineering.

> **Ask yourself:** If these two copies disagreed at 3am, which is right and where does it reconcile, and what could this component touch if it were fully compromised?

XIII

## Remove the state before you guard it

The most reliable handling of a failure mode is to not have it; reach for fewer states before more guards, and delete more than you add.

Software is the only material where more of it makes the rest heavier ([XXI](https://shapeofthesystem.com/index.html#XXI)). Some complexity belongs to the problem and you've got to carry it. The rest is yours, imposed by you: the abstraction for a future that never came, the "temporary" flag that turned into a permanent branch. Before you write the guard, ask whether the state can just not exist at all. A stateless handler can't go stale, an idempotent op can't be corrupted by a retry, a deleted config option can't be misconfigured. The dead branch you leave behind is the one that springs back to life in an incident.

* **Backend:** three small obvious services vs one "flexible" engine driven by a config DSL that reinvents a programming language badly.
* **Frontend:** local component state until shared state actually demands a store; delete the unused component and its CSS, because "we might reuse it" is what version control is for.
* **Lifecycle:** rip out the flag the day the rollout completes, not a permanent branch nobody remembers the purpose of.

> **Tension:** Simplicity collides with the seams of reversibility ([XX](https://shapeofthesystem.com/index.html#XX)) and with single source of truth ([XIV](https://shapeofthesystem.com/index.html#XIV)), because the simplest local choice can end up duplicating. The tiebreaker is the objective: minimise what the next human has to hold in their head. And YAGNI applies to features, not to limits ([VII](https://shapeofthesystem.com/index.html#VII)) or failure handling. A missing guardrail isn't simplicity, it's a liability.

> **Ask yourself:** Can I delete this state, flag, or branch entirely, instead of writing the code that keeps it correct?

XIV

## Write the test as you build it

A test is the structural enforcer that re-runs the rule for everyone forever; write it alongside the code, pinning the contract and the decision, not the internals.

Every move above has a test sitting inside it, and the cheapest time to write that test is right now, while the code and the reasons behind it are still in your head and haven't slipped off into some later phase that then has to dig them back out ([XXIV](https://shapeofthesystem.com/index.html#XXIV)). Pin the promise the code makes at its boundary ([XV](https://shapeofthesystem.com/index.html#XV)) and the irreversible decision you split out ([XI](https://shapeofthesystem.com/index.html#XI)), which you built pure for exactly this reason, so it swallows ten thousand cases and has zero side effects. Get at the behaviour through the seam you just put in ([II](https://shapeofthesystem.com/index.html#II)), throw the worst value you can think of at the parser you wrote ([III](https://shapeofthesystem.com/index.html#III), [IV](https://shapeofthesystem.com/index.html#IV)), and cover the failure path too, not just the happy one ([XIII](https://shapeofthesystem.com/index.html#XIII)). A bug that got out is a missing test. But pin the contract and not the private shape, or the test turns into a tax that punishes whoever refactors next.

* **The decision:** property-test `whichRowsToPurge(state)` to death vs driving the live `DELETE` to find out what it would have done.
* **The seam:** assert the behaviour through the injected `clock` and `httpClient`, not a `sleep` and a real network call that flakes on a bad day.
* **The boundary:** fuzz the parser with the oversized and malformed input, not only the example from the docs that was always going to pass.

> **Tension:** This is test-authoring, not verification. Writing the test belongs here, in the build, while the reasoning is fresh; proving the change actually resolves the issue end-to-end is a separate phase (see the verify guide). And pin behaviour, not internals ([XXIV](https://shapeofthesystem.com/index.html#XXIV)): coverage of private lines is the tax that punishes the very refactors this house style wants cheap.

> **Ask yourself:** Did I write the test that pins this behaviour while I built it, and does it assert the contract and the decision rather than the shape the next refactor will rightly change?

XV

## Finish your obligations before you exit

Stop accepting new work, drain or hand off in-flight work within a bounded deadline, flush and ack only what is durably done, then exit.

Shutdown isn't the absence of work. It's the last bit of work you owe, and it's the bit people skip most ([XII](https://shapeofthesystem.com/index.html#XII)). A process that exits with buffered writes still unflushed, or messages it consumed but never acked, or requests dropped halfway through a handshake, doesn't fail in any loud way. It quietly loses whatever someone downstream was counting on, and the way you find out is a data discrepancy that nobody can explain later. The OS reclaims the memory, but it never reclaims the _meaning_. The floor here, and this holds even for a one-shot script: leave a _complete_ output or leave _none_, write to a temp path and atomically rename once it's worked, trap the signal so you can clean up the partials. And because you might get killed abruptly anyway, the durability contract has to live somewhere else as well - a WAL, at-least-once redelivery, idempotent writes ([X](https://shapeofthesystem.com/index.html#X)) - so that the abrupt exit is something the design already survives.

* **Backend:** on `SIGTERM`, stop the listener, drain in-flight within a grace window, close the pool, _then_ exit. A rolling deploy drops zero requests.
* **Scripting:** temp-write-then-rename and a signal trap; commit the stream offset only _after_ the record is durably written, because ack-before-persist eats data on restart.
* **Mobile:** flush unsaved state and queued analytics on background. The OS may kill you without a second warning.

> **Tension:** This is paid for against the hang ([VI](https://shapeofthesystem.com/index.html#VI)). An unbounded graceful drain that waits forever for a stuck request is no better than dropping it. Bound the drain with a deadline, then force-exit.

> **Ask yourself:** If this were told to stop right now, what has it accepted that would silently vanish, and does my shutdown path complete those obligations within a deadline?

## The through-line

Every move here is the manifesto's one move wearing the diff's clothes: **push correctness out of the maintainer's vigilance and into the structure of the code**, the parsed type, the local function, the bounded resource, the atomic step, the deadline, the single owner, the visible failure, the kept promise. Write it so the next person can make a correct change while staying ignorant of 99% of the system. Not because they went and read every other file, but because the illegal state can't be built in the first place, the hostile input can't get in, and the wrong thing just cannot be expressed.

> **Write for the person who will read this at 2am with a pager going off, knowing less than you know now. Make the right thing the easy thing, make the wrong thing hard to express, and never make them hold in their head what the code could have held for them.**

---

URL: https://shapeofthesystem.com/guides/integrating
Title: How to integrate

You spent the implementing phase making one part correct on its own, and you could, because a part is small enough to hold in one head. Integration is where that part joins a whole, and a whole is not simply more parts. It has properties of its own, shared fate, feedback, rules that span everything, a health unlike that of any piece, and none of them lives inside the thing you built. Here [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) meets its companion [`THE-SHAPE-OF-THE-WHOLE.md`](https://shapeofthesystem.com/the-shape-of-the-whole.html): the manifesto is the book of the part, build each piece so a tired person can reason about it alone; the companion is the book of the whole, the failures that belong to the composition and to no component. Integration is the hinge between them, the phase where local correctness stops being enough and you must fit your part to a whole whose rules it cannot see from inside. The objective is the parent's, in the join's clothes: **minimise what a tired engineer must hold in their head to fit this part into the whole, subject to a bounded blast radius for the shared parts and for anything an attacker or an unlucky caller controls.** Every move below takes a lever the manifesto gave you inside your part and points it at a property the companion says the whole owns and no part does. It runs both ways: the whole can break your part, and the instant you connect it, your part can break the whole. None of it is free.

I

## Learn the whole before you wire into it

A part cannot see the system it is joining, so before you add your edge, go and learn what the whole already shares, depends on, and fails together through.

The first move is to study the whole you are about to become part of, before you write a line that touches it. Your part will sit on a foundation it did not choose: the same name resolver, the same config store, the same identity provider, the same region, the same handful of services that everything quietly leans on. Anything sitting under both your part and the rest is a single thing whose bad day is now everyone's bad day at once, and it is the dependency no diagram shows, because nobody added it on purpose. (This is the companion's first law: that two things are independent is a claim about the whole you have to check, never a property you get for free.) A new dependency can resolve through the same DNS another service already leans on, or hide a boot cycle three deep, one service waiting on config waiting on the registry waiting back on the first, that deadlocks the whole system from a cold start and never shows in daylight, because the cache is never empty. An hour with the traces and the infrastructure code draws the real graph you are joining.

* **A cold start:** read a cold-boot trace for the cycle that only deadlocks the system with an empty cache, rather than trusting a start-up order that has merely happened to hold so far.
* **A common dependency:** list what your part and the rest genuinely share, pools, zones, secrets, control planes, before you trust that a box drawn on its own actually stands on its own.
* **An upstream table:** find out whether the table you are about to read already feeds half the platform, so you learn its blast radius before you add yourself to the list of things that fall when it changes.

> **Tension:** A map of the whole is itself a thing that rots, and a year-old diagram is worse than none, because it is the one you reach for in the incident it no longer fits (tenets [XIV](https://shapeofthesystem.com/index.html#XIV), [XX](https://shapeofthesystem.com/index.html#XX)). So derive the picture from traces and the infrastructure code instead of drawing it by hand, learn only the shared pieces whose joint loss would genuinely hurt, and write down which corners of the whole you left dark.

> **Ask yourself:** What does the system I am joining already share underneath, and have I actually looked, or am I assuming my part lands somewhere clean?

II

## Pin your part's one boundary onto the whole

The contract at your edge is the one piece of the whole your part actually controls, so write it down and parse what crosses it into a checked value, and an ambiguity at this seam cannot slip inward to surface as someone else's corruption deep in the whole.

Most of the whole is out of your hands; the boundary where your part meets it is not. That seam is the one thing you own outright, so make it exact. State the contract somewhere both teams can read and a test can enforce, and parse what comes across into a typed, checked value at the first line on your side (tenets [XV](https://shapeofthesystem.com/index.html#XV), [III](https://shapeofthesystem.com/index.html#III)). A boundary running on "we both roughly know the shape" drifts the day either side renames a field, and the drift does not surface at the seam; it surfaces as a corrupt row three services deep into the whole, far from the change that caused it. If one side reads an amount as minor units while the other, for one currency, sends major units, and nothing written down says which, a hundredfold error crosses the seam and then spreads wherever that figure travels. Be generous about the shapes you accept inside the contract and exact about the ones you emit, so your part is never the source of an ambiguity the rest of the whole inherits.

* **A breaking change:** a consumer-driven contract test that breaks your build the moment you change something a caller relies on, rather than a schema doc that quietly drifts from the wire and is right about nothing.
* **A client response:** parse the response into a typed model at the boundary and render an explicit error on the shape you did not expect, instead of threading a raw object inward to crash six components deep.
* **A column contract:** pin the column types and units in a schema the producer and consumer both build against, rather than two jobs agreeing by habit until one of them changes and the skew rides downstream into every table built on it.

> **Tension:** Generosity and exactness pull against each other, and a parser that swallows anything becomes the ambiguity it was meant to remove. Accept the variations the contract genuinely allows and reject the rest loudly at the door, because a reader that silently coerces a bad value into a plausible one is just a swallowed error (tenet [XIII](https://shapeofthesystem.com/index.html#XIII)) with good manners.

> **Ask yourself:** If the far side sends a shape I did not plan for, does my part reject it at the boundary with a clear message, or pass it inward to fail somewhere a reader can't trace back to here?

III

## Bound what the whole can do to your part

The whole will have a bad day on a schedule you do not control, so put a deadline on every wait, cap and scatter your retries, break the circuit, and keep a way to run without the piece that failed.

Now defend your part against the whole, because the whole is large and something in it is always failing. Every call you add hands a thread of your part's fate to a piece you do not run, so wire it so that piece's bad day stays its own: a deadline on the wait, retries that are capped and jittered rather than tight, a breaker that trips when the far piece is plainly down, and a decided fallback so your part degrades instead of dying when something it leans on goes away (tenets [VI](https://shapeofthesystem.com/index.html#VI), [VII](https://shapeofthesystem.com/index.html#VII), [XIX](https://shapeofthesystem.com/index.html#XIX)). Skip it and a slowdown in one corner of the whole becomes an outage in your part: it waits without limit, retries hard, and a part that was perfectly fine goes down with the piece it was calling.

* **A blocking call:** a deadline that frees the thread the instant the budget is spent, not an open wait that lets one slow corner of the system pin your whole pool.
* **An absent service:** render without the piece that is missing, a degraded view chosen in advance, rather than a blank screen because one call into the whole came back empty.
* **A dependency outage:** a breaker and a fallback for the dependency that is down, so your part keeps serving what it still can instead of failing whole alongside it.

> **Tension:** A part that flinches at the whole's every hiccup never does its job, and a deadline too tight or a breaker too twitchy throws away work that would have completed. Set the bounds off the latency you actually observe across that edge, not off nerves, and make every fallback announce that it fired (tenet [XVIII](https://shapeofthesystem.com/index.html#XVIII)), because a degraded path nobody can see is only a quieter way to fail.

> **Ask yourself:** When a piece my part leans on gets slow or vanishes, does my part shrink to what it can still do, or does it fall over and drag its own callers down with it?

IV

## Bound what your part can do to the whole

The moment you connect it, your part is a force on the whole, so bound what it emits and consumes, and make sure its worst behaviour can only take down your part, never the system.

Defence is half of it, and the half people forget. Your part is not only exposed to the whole; it now acts on the whole, and a new part is precisely how a stable system gets tipped over. Retry hard into a struggling dependency and your part is the retry storm that holds it down (the companion's second law, the loop that keeps itself going on the load it makes, only now you are the one who started it). Become the thing everyone finds it handy to call and you are the new shared foundation whose outage takes the lot (the first law, pointed outward this time). Take an unbounded share of a shared pool, a connection limit, a rate budget, and your part quietly starves features that have nothing to do with it. So bound your part's footprint on the whole: cap what you emit, back off the moment you are asked to, hold to your share of shared resources, and shed your own excess at your own door (tenets [VII](https://shapeofthesystem.com/index.html#VII), [V](https://shapeofthesystem.com/index.html#V), [XIX](https://shapeofthesystem.com/index.html#XIX)), so that when your part misbehaves the damage stops at your part and does not spread into the system. Unbounded retries do both jobs at once: they hammer a recovering dependency back into the ground and drain the shared pool until unrelated features go dark, none of which had anything to do with your part.

* **A retry policy:** capped, jittered retries behind a breaker, so a wobble on the far side cannot become a stampede that your part drives into it.
* **A resource budget:** a quota on the shared pool your part draws from, so your part's busy hour cannot starve every other tenant of the same resource.
* **A popular endpoint:** if everyone now calls your part, cap its fan-in and keep its absence survivable for callers, so the endpoint everyone finds handy cannot harden into the shared foundation whose outage takes them all down.

> **Tension:** Bounding your own footprint costs you throughput and feels like tying your own hands, and a part too timid about its effect underdelivers on a calm day. But the asymmetry is the whole point: a part that underperforms is a nuisance, while a part that can take down the system is a hazard (the parent's tie-break, who controls the input and how far the damage spreads). Spend the restraint where your part could plausibly be the trigger or the shared load, and nowhere it could not.

> **Ask yourself:** On its worst day, can my part only fail itself, or can it reach out and bring down the whole, by hammering, by hoarding, or by being the thing everyone now depends on?

V

## Give the rule the whole needs, and no part owns, a home

Some rule has to hold across three or more parts of the whole and no single part can see far enough to keep it, so decide out loud where it lives, and pay for coordination only where breaking it costs more than the coupling does.

With your part wired in, a rule now spans it and others that none of them, alone, can keep: a payment captured at most once across your service, the provider, and the webhook that confirms it; an order that is never both shipped and refunded across the three workflows that touch it. This is the rule the whole depends on and no part owns, and left unsaid it holds only as long as every part happens to behave, which is the swallowed error written at the size of the system. (The companion's third law is the long account of why this is the hardest class of bug there is: a rule over three or more parties, invisible from inside any single one.) So make it a decision you write down: pick the rule's home and put a name on it. A coordinator that makes the call in one place, a single owner of the fact, a saga that runs the steps in order and carries an undo for each, a quorum, or an honest sweep that runs afterwards, finds the drift across the parts, and repairs it. A rule like "capture at most once" that lives nowhere in particular holds right up to the morning a retry crosses a redelivered message and a customer is charged twice.

* **A one-time action:** "captured at most once" wants one owner, a fenced lease, or an idempotency key every party honours, never each node trusting its own local view.
* **A multi-service workflow:** "create the order, charge the card, reserve the stock" is one rule wearing three services, so run it as a saga with a compensating refund and release, not a distributed transaction strung across all three.
* **A replicated fact:** "these stores all agree" wants one writer and a reconciliation job that names the drift out loud, rather than several writers and a hope.

> **Tension:** Coordination is the most expensive thing you can add here and the easiest to over-buy. A coordinator is a fresh single point of failure and a new shared dependency, straight back to move I; a consensus group gives up availability the instant the network splits. So spend the heavy machinery only on money, on safety, and on the steps you genuinely cannot repeat (tenets [XIV](https://shapeofthesystem.com/index.html#XIV), [X](https://shapeofthesystem.com/index.html#X)), and let the rest run eventually consistent with a sweep behind it.

> **Ask yourself:** Which rule does the whole rely on that no single part can see, where does it live today, in a home or in a hope, and what does keeping it cost set against what breaking it costs?

VI

## Compose your control loops with the ones the whole already runs

Your part brings feedback loops to a whole that already has its own, and loops each stable alone can drive the whole into oscillation together, so know what each reads and writes, keep them off the same timescale, and give one authority over any lever they share.

Your part has control loops, a retry policy, a cache that fills and drains, perhaps an autoscaler, and the whole you are joining is already full of them, rate limiters, shedders, scalers, breakers, every one tuned and proven on its own. Connect yours to theirs and the behaviour that emerges belongs to the whole and to no controller in it: each reacts correctly to a signal another is busy moving, and the system hunts instead of settling. (The companion's fourth law is the control-theory account of why stable-alone tells you almost nothing about stable-together.) A new retry loop meeting an edge whose far side already enforces a rate limit can slide in and out of phase with it, so the join flaps while each side, measured alone, looks perfectly steady. So before you turn it on, name the loops your part adds and the ones already running, write down which signal each reads and which it moves, keep two that pull the same lever on different timescales so the fast one settles before the slow one stirs, and where they must share a lever, give one the final say and make the other defer.

* **A scaling loop:** an autoscaler and a load shedder reading the same latency, one adding capacity while the other rejects traffic, each undoing the other's correction unless one is told to wait.
* **A breaker loop:** a retry policy and a circuit breaker tuned in separate rooms, so the breaker ends up opening and closing in a rhythm the retries themselves are driving.
* **A client loop:** a client backoff and a server rate limit whose windows fall into step, so the join swings back and forth while both sides insist they are behaving.

> **Tension:** Damping a loop costs you speed, and a loop slow enough that it can never oscillate is also too slow to catch a real fault. Worse, designing the loops together pulls against the independent deployment that made them separate controllers in the first place. There is no free version: model the coupled pair where the loops demonstrably touch, and leave the rest alone, because most of them never meet.

> **Ask yourself:** When my new loop and the ones already in the whole all react to the same signal at once, does the system settle, or have I only checked that each loop behaves on its own?

VII

## Join in the dark, then ramp into the whole

Your part will be wrong about something on first contact with the whole, so connect it switched off, with a fallback for its absence, and ramp the traffic across; every edge you add is a promise you have to keep at the whole's worst moment.

Everything so far was design. This is how you let the design meet the real whole without betting the whole on it. Land it dark: ship the new dependency disabled behind a flag, make your part fall back cleanly when the far side is absent, and walk the traffic from a trickle to all of it, with the path back in place before the first real request crosses (tenets [XX](https://shapeofthesystem.com/index.html#XX), [XIX](https://shapeofthesystem.com/index.html#XIX), and the flag and canary of the operating guide). Cut it in for everyone at once and the first bad assumption meets full production traffic with no toggle to reach for, only a hotfix to survive while it burns across the whole. [Wiring it in dark](https://shapeofthesystem.com/glossary.html#g-wire-it-in-dark) would have caught the same fault at one per cent of traffic, an incident instead of a system-wide outage. An edge with no fallback is [a vow to be perfect at the exact moment the other side is at its worst](https://shapeofthesystem.com/glossary.html#g-vow-to-be-perfect-at-worst-moment), and that is the one moment nothing is.

* **A risky cutover:** the new dependency behind a flag, defaulting to the old path while it is off or unhealthy and ramped one per cent to a hundred, rather than a hard cut you can only undo by shipping again.
* **A new client call:** render the page without the new service when it is missing, a degraded view you decided on in advance, not a blank screen because one new call came back empty.
* **A new pipeline:** run the new pipeline alongside the old and compare the outputs before you switch reads over, instead of trusting the join on its first contact with real data.

> **Tension:** Every flag and every fallback path is clutter the day the ramp is done (tenet [XXI](https://shapeofthesystem.com/index.html#XXI)), so add the seam only when the edge is genuinely risky or wide, and give it a date to die the day you add it. A flag on a trivial, reversible change is ceremony, not safety, and a fallback you never exercise is just a second bug lying in wait for the worst moment (tenet [XXIV](https://shapeofthesystem.com/index.html#XXIV)).

> **Ask yourself:** If this edge is wrong at full traffic, is the fix a toggle I flip in seconds, and when the far side is down, does my part degrade or simply stop?

VIII

## Prove the whole still works, not just your part

A green check on every part is not a working whole, so before you call it integrated, send a real request, and a real fault, the entire way along the path that now runs through your part.

Your part passing its own tests proves the part. It says nothing about the whole, because the failures you are now exposed to live between the parts, in the route, not the nodes. So exercise the whole path the way a user does, end to end, against a deadline rather than a heartbeat. Per-part health will not stand in for it: every box can read green, up, answering, calm on its own dashboard, while the request that has to cross all of them quietly times out in the middle. (The companion calls this gray failure: bad enough to break the journey, too mild to trip any single check along it.) You cannot add green parts up into a working whole: each service can add a sliver of tail latency that is harmless alone and fatal once it stacks across the route your new hop has lengthened, every check still green. [The demo had worked; the integration had not](https://shapeofthesystem.com/glossary.html#g-demo-worked-integration-didnt), because nobody had sent a request the whole way. So trace the path edge to edge against a budget, and provoke the join on purpose with a fault you inject in daylight, rather than meeting the same fault at three in the morning.

* **A request path:** an end-to-end trace against a deadline that shows the latency adding up across the new hop, rather than a row of green checks each calling its own node fine.
* **A health probe:** a synthetic request that walks the full route and catches the node passing its liveness probe while it drops one packet in twenty, which no dashboard of healthy instances will show you.
* **A pipeline result:** an end-to-end check that the joined output is actually right, because what was correct was the stages agreeing, and no single stage was watching the agreement.

> **Tension:** Whole-path probes and fault injection are themselves load, and themselves risk (tenets [XVIII](https://shapeofthesystem.com/index.html#XVIII), [VII](https://shapeofthesystem.com/index.html#VII)). A game day is a controlled outage and synthetic traffic is real traffic the system has to carry. So run the drills you will actually act on, on the routes whose failure would genuinely hurt, and bound the probe budget like anything else a caller can grow without limit.

> **Ask yourself:** Does every part report green while the route across them is red, and have I actually pushed a request, and a fault, the whole way through the system my part now sits in?

IX

## Own the new whole you have made

[The adapter that quietly became load-bearing](https://shapeofthesystem.com/glossary.html#g-adapter-became-load-bearing), and the dependency nobody owns, are the 3am problem, because adding a part changes the whole, and someone has to own the whole you changed; so give every edge a name and a sunset the day you add it.

You did not just connect a part; you changed the whole, and the new whole has a shape someone now has to answer for. Process is the structure you fall back on once code structure runs out (tenet [XXV](https://shapeofthesystem.com/index.html#XXV)), so as you hand it over, give the edge one owner of record and a date to be reviewed or removed (tenet [XX](https://shapeofthesystem.com/index.html#XX)). An edge with no owner is the one where "whose is this?" is the first frantic question of the incident, and a contract test with no owner goes flaky, gets skipped in CI, and ends up guarding nothing. A throwaway shim, written to bridge a migration, ends up still load-bearing in the whole eighteen months on, its contract test long since muted because it flaked and the name attached to it had left. So make the test that guards the boundary part of what the owner keeps green, so the seam your part opened into the whole never decays back into folklore.

* **A temporary shim:** an adapter that ships with a named owner and a removal date, not a "temporary" shim that hardens into permanent infrastructure no one will touch.
* **A dependency edge:** a dependency edge recorded with its owner and the reason it exists, rather than a call added in a hurry that nobody can later explain or safely cut.
* **A contract test:** a contract test kept green and owned, instead of one skipped after it flaked, leaving the agreement across the stores enforced by nothing at all.

> **Tension:** This is accountability, not paperwork. An expiry on an edge that genuinely has to stay is a false alarm you learn to ignore, and that trains you to ignore the real ones. So set sunsets that mean something, and for the edge that really is permanent, make "owned by X, reviewed each quarter" the decision you wrote down rather than the silence you defaulted into.

> **Ask yourself:** For every edge this change adds to the whole, can I name its owner, its expiry, and the test that still guards its contract, or is it a shim that has quietly gone load-bearing?

## The through-line

Every move here is the manifesto's one move raised to the level of the whole: you take the levers it gave you inside your part, the contract, the bound, the owner, the loop, the flag, the probe, and aim each at a property the companion says no part owns, shared fate, a rule across many parts, the stability of coupled loops, the health of the route. You push those properties out of memory and out of nobody's component and into the structure of the composition, so they hold whether or not anyone remembers them, and you do it both ways at once, guarding your part from the whole and the whole from your part.

> **Write for the engineer who reaches this seam at 2am with the pager going off, knowing their own part but not the whole it joins. Make the shape of the whole something they can read rather than reconstruct, and never make them hold the entire system in their head to make one safe change, because the failures of a composition belong to no one until the night they belong to everyone.**

---

URL: https://shapeofthesystem.com/guides/reviewing
Title: How to review

A review is the last cheap moment you get to move correctness out of the author's head and into the shape of the code, before the diff turns into the thing somebody maintains at 2am who knows less than the author does right now. So review for _structure_, not taste. A change is good when the wrong thing it could have done is no longer something you can even express in the code, and not because it reads nicely. This is [`MANIFESTO.md`](https://shapeofthesystem.com/index.html) turned into a reading order, and what it's trying to do is the rubric. **Does this change minimise what a tired engineer has to hold in their head, while keeping a bounded blast radius for anything an attacker or an unlucky caller controls?** Each lens below tells you what you're hunting for and which tenet it serves. When two findings pull against each other, sort it out by who controls the input and how wide the blast radius gets, and split every finding into must-fix and consider before you post it. None of it is free.

I

## Read for locality first

Ask how far from the changed lines you had to look to convince yourself they're correct; the answer is the change's largest tax.

Action-at-a-distance is the heaviest cost there is on changing code later, so it's the first thing to go looking for ([I](https://shapeofthesystem.com/index.html#I)). If convincing yourself the diff is correct meant you had to open the constructor, and the caller, and a global that gets mutated somewhere else, then that distance is the finding, and the next person to touch this pays it all over again. Flag behaviour that depends on context you can't see, and call out the change that derives everything from inputs it actually declares.

* **Frontend:** a component reading props and local state passes, unlike one whose behaviour turns on a `useEffect` three files away mutating shared context.
* **Backend:** a handler taking request-scoped config passes, unlike one reaching into a process-global the middleware mutated.
* **The tell:** you had to open four files to approve a ten-line change. That distance _is_ the finding.

> **Tension:** This pulls against DRY. Don't demand every helper be inlined to be local; a named, owned shared fact living elsewhere with an explicit dependency is correct ([XIV](https://shapeofthesystem.com/index.html#XIV)). The finding is _hidden_ distance, not _declared_ distance.

> **Ask yourself:** To approve this, how far from the diff did I have to look, and is that distance the design, or an accident the author can remove?

II

## Audit every boundary the change touches

Find each place control, data, or trust changes hands, and check it parses once, bounds size before allocating, re-verifies authority, and won't break an old consumer.

A boundary the author didn't design is one their bugs went and designed for them. At every crossing, so a request body, a queue message, a deserialisation point, a public response, confirm the input gets parsed into a typed value once ([III](https://shapeofthesystem.com/index.html#III)) and that the value, even once it's well-formed, still got treated as hostile ([IV](https://shapeofthesystem.com/index.html#IV)). Size capped before allocation. Identity re-derived from the verified token and not from whatever the payload claims. Array lengths bounded. Then check the contract evolves safely ([XV](https://shapeofthesystem.com/index.html#XV)). It has to reject what violates an invariant it depends on, but ignore the field it merely doesn't recognise, and an old client hitting it unchanged must not break.

* **API:** the public response is pinned by a test that fails when a refactor drops a field, unlike the ORM shape leaking straight into the JSON.
* **Supply chain:** the new dependency is pinned and checksummed. A typosquat or poisoned transitive dep is a boundary crossing ([IV](https://shapeofthesystem.com/index.html#IV)), not a convenience.
* **The tell:** a `userId` read from the request body and trusted, a privilege escalation the type can't catch.

> **Tension:** This cuts the other way against locality ([I](https://shapeofthesystem.com/index.html#I), [IV](https://shapeofthesystem.com/index.html#IV)). Don't demand re-validation at every internal hop; that's clutter and a latency tax. Insist on the parse at each _real_ crossing, and on the parsed type carried inward. Internal callers trust the type, not the wire.

> **Ask yourself:** What is the worst single value, or the worst package, the other side could send here, and did the author bound it and re-verify authority before acting?

III

## Hunt the silent swallow

The empty `catch`, the ignored error return, the bare `except:`: find the path where a failure disappears, because that is a wrong state that has learned to hide.

The most dangerous thing in any diff is the failure you can't see, because there's no stack trace for an error that already got swallowed ([XIII](https://shapeofthesystem.com/index.html#XIII)). Scan for handling that just throws the failure away: a caught exception with an empty body, an `err` that gets assigned and then never checked, a promise with no rejection path, a fallback that hides the fault it papered over. Failure has to be visible and impossible to ignore in whatever idiom the language gives you, and where it _is_ handled, it needs to be handled where the context to actually decide lives, not soaked up three frames too early.

* **Go-style:** every `(value, err)` has the `err` confronted at the call site, unlike an `_` that drops it.
* **Scripting:** `set -euo pipefail` halts the chain, unlike a failed command ignored while the script charges on, corrupting the next step.
* **The tell:** a `try` that wraps fifty lines and catches everything into one log-and-continue.

> **Tension:** This is the fail-fast versus degrade balance ([XIX](https://shapeofthesystem.com/index.html#XIX)). Not every caught error is a bug; a service _should_ degrade rather than crash. The finding is the _silent_ swallow, failure absorbed with no signal and no decision, not a deliberate, logged, observable fallback.

> **Ask yourself:** Is there any path in this diff where a failure vanishes with no error surfaced, no signal emitted, and no decision made?

IV

## Find the unbounded thing the caller controls

Look for anything whose size or count an attacker or an unlucky caller sets and the code does not cap. That's a DoS and an OOM, fixable on sight without a profiler.

Most of "measure before optimising" holds up, but there's a carve-out the reviewer has to enforce. Complexity that goes super-linear in caller-controlled or attacker-controlled input isn't a performance question at all, it's a correctness bug and not a tuning question ([XVII](https://shapeofthesystem.com/index.html#XVII)), because the size is caller- or attacker-controlled ([IV](https://shapeofthesystem.com/index.html#IV)) and the ceiling is ([VII](https://shapeofthesystem.com/index.html#VII))'s to set. Find the unbounded allocation that scales off a request field, the array with no length cap, the recursion with no depth limit, the retry with no ceiling. "Dev data was fine" is exactly how it ships. And catch the reliable antipatterns where no profile is needed: the N+1 round-trip, the per-row loop over an op you could vectorise, the per-frame allocation.

* **Databases:** the innocent loop issuing 500 `SELECT`s per request: batch it into one query; no profiler required.
* **Backend:** a buffer sized from an unbounded request field, the 2 GB body that parses fine and kills the heap.
* **The tell:** a limit that exists for the year's twelve months but not for the user-supplied list.

> **Tension:** This is paid for in measure-first ([XVII](https://shapeofthesystem.com/index.html#XVII)). Don't let this lens become a licence to demand clever rewrites of cold, readable code nobody profiled; that spends clarity for nothing. It governs only caller-controlled blowups and known antipatterns; the cold 95% stays legible.

> **Ask yourself:** Is any cost here proportional to a size the caller controls with no ceiling, and is it a known antipattern I can ask them to fix without a benchmark?

V

## Find the check-then-act window and the unsafe replay

Where shared state is read then written, ask whether two actors can interleave; where an operation can be retried, ask whether running it twice corrupts.

The race stays invisible in review unless you go and look for it, but it's devastating once it's in production ([IX](https://shapeofthesystem.com/index.html#IX)). For every `if exists / then create`, every `if balance / then debit`, every "reserve the last one", ask whether concurrent requests, or multiple workers, or overlapping runs can slip in between the check and the act, and if they can, demand atomicity, or serialisation, or an act that's commutative, and chosen where you can see it. Separately, in a world where acks get lost and things get redelivered, check the mutation is keyed by a stable id so a retry hands back the original result instead of charging twice ([X](https://shapeofthesystem.com/index.html#X)). And flag time that's being used as if you could trust it: a wall-clock deadline that can step backwards under an NTP correction, or an ordering that compares timestamps across hosts ([XXIII](https://shapeofthesystem.com/index.html#XXIII)). "It's single-threaded" is the assumption that's wrong most often once you're at scale.

* **Databases:** `INSERT... ON CONFLICT` or a unique constraint, unlike `SELECT` then `INSERT` with a window between.
* **Payments:** an idempotency key returns the original result on retry, unlike a second charge.
* **The tell:** a "processing" flag two overlapping cron runs both read as false.

> **Tension:** This is waste in single-run code. In genuinely single-actor, single-run code there is no window, so the heavy machinery is just waste. Spend it where two actors can _actually_ interleave, or where a repeat touches money, state, or the outside world, and stay sceptical of "can't happen here".

> **Ask yourself:** Can two actors actually run this between the read and the act, and if a retry replays this exact operation, is the result identical to running it once?

VI

## Trace every acquire to its release, and every registration to its teardown

For each resource the change acquires and each listener it registers, find the line that frees it on every exit path, including error and panic, or it's an orphan.

Memory gets reclaimed for you. External resources never do ([VII](https://shapeofthesystem.com/index.html#VII), [VIII](https://shapeofthesystem.com/index.html#VIII)). So walk each task, timer, subprocess, subscription, file handle, and lock the diff acquires, and confirm that exactly one owner releases it on _every_ path out - the happy return, the early error, the panic. Shutdown is an exit path too, and it's easy to miss: confirm in-flight obligations are drained, buffers flushed, and messages acked before the process goes, rather than left abandoned mid-flight ([XII](https://shapeofthesystem.com/index.html#XII)). Then check that each listener registered on setup is torn down on teardown, because otherwise it fires callbacks into a thing that no longer exists. And check that completion is learned from the event where one is guaranteed, with a reconciler sitting behind it for the edge a crash or disconnect emits no event for.

* **Frontend:** the diff adds an `addEventListener`/`subscribe` with no matching remove in the same hunk, the missing cleanup keeping a dead component alive and updating.
* **Backend:** `defer`/`try-finally`/RAII releasing the pool slot on the error path too, unlike a handle leaked when the function returns early.
* **The tell:** a subscription with no corresponding teardown anywhere in the diff.

> **Tension:** Events are sharp but lossy ([VIII](https://shapeofthesystem.com/index.html#VIII)). Don't demand a poll where an event is guaranteed delivered; subscribe, for the latency. But where completion is _absence_ - a crash, a hang - insist on a level-triggered reconciler, because a missed edge across a boundary wedges forever.

> **Ask yourself:** Does every resource this acquires get released on every exit path, and does every registration have a teardown, with a reconciler behind any edge that might be missed?

VII

## Judge the blast radius and the reversibility

Ask what this change can touch if it's wrong or compromised ([XVI](https://shapeofthesystem.com/index.html#XVI)), whether failure stays contained ([XIX](https://shapeofthesystem.com/index.html#XIX)), whether undoing it in a year is a scalpel or a demolition ([XX](https://shapeofthesystem.com/index.html#XX)), and whether you would even see the invariant break ([XVIII](https://shapeofthesystem.com/index.html#XVIII)).

Two diffs can be equally correct today and worlds apart in what they cost when wrong. Check least privilege ([XVI](https://shapeofthesystem.com/index.html#XVI)): if this component were fully compromised, or simply buggy, what's the most it could touch, and does it actually need all of that? Check containment ([XIX](https://shapeofthesystem.com/index.html#XIX)): when its dependency dies, does it lose a feature or the whole system, and is one tenant's bad day walled off from the rest? Check reversibility ([XX](https://shapeofthesystem.com/index.html#XX)): is it shipped behind a flag it can retreat through, sequenced expand-then-contract, or is it a one-shot cutover with no losing move? And is the change observable enough to know when its invariant breaks ([XVIII](https://shapeofthesystem.com/index.html#XVIII))?

* **Privilege:** the job scoped to one bucket, unlike a broad `*` grant that turns a compromised dep into an exfiltration.
* **Reversibility:** expand, backfill, switch, _then_ drop, unlike the drop-and-rename in one transaction, a cliff.
* **The tell:** a new flag with no owner and no expiry, a future zombie ([XX](https://shapeofthesystem.com/index.html#XX)).

> **Tension:** This trades against simplicity ([XXI](https://shapeofthesystem.com/index.html#XXI)). Fallbacks, bulkheads, and seams are real complexity, and an untested degraded path is just a second bug. Demand the tier or the seam only where the blast radius justifies it and someone will actually exercise it, not speculative flexibility for a future that may never come.

> **Ask yourself:** If this were fully compromised or simply wrong, what's the most it touches, does failure stay contained, and is the eventual undo a scalpel or a demolition?

VIII

## Demand the test of the contract

A change to behaviour with no test that pins it is correctness living in the author's head; require a test of the contract, the boundary and the decision, not the private shape.

A bug that escaped is a missing test, not just a bad commit ([XXIV](https://shapeofthesystem.com/index.html#XXIV)), so where the diff fixes a bug or adds a behaviour, ask for the executable check that re-runs the rule for everyone forever, including call sites that don't exist yet. But insist that it pins the _contract_ - the boundary ([XV](https://shapeofthesystem.com/index.html#XV)) and the decision ([XI](https://shapeofthesystem.com/index.html#XI)) - not the private shape, or the test turns into a tax that punishes the very refactors this house style wants cheap.

* **Backend:** a test that fails the instant a refactor drops a public field, unlike a test asserting a private helper's internals, which punishes cleanup.
* **Bugfix:** a regression test that reproduces the original report, unlike "fixed it, trust me".
* **The tell:** a behaviour change with a green build and no new or changed test.

> **Tension:** This pulls against refactor cost ([XXIV](https://shapeofthesystem.com/index.html#XXIV), [XX](https://shapeofthesystem.com/index.html#XX)). Tests coupled to implementation tax the refactors the house style wants cheap. Require behaviour pinned at the boundary and the decision, not the internals. A missing test is a real finding, but so is a brittle one.

> **Ask yourself:** Is this new behaviour enforced by something that re-runs without the author, and does the test pin the contract and the decision rather than the private shape?

## The through-line

Every lens here is the manifesto's one move read backwards. **Verify that correctness was pushed out of the author's vigilance and into the structure**: the local function, the parsed boundary, the visible failure, the bounded resource, the released handle, the contained blast radius, the contract pinned by a test. The review's job isn't to admire the diff. It's to confirm the wrong thing can no longer be expressed in it, and where it still can, to say so in the order of blast radius, not the order you happened to notice things.

> **Review for the person who will maintain this at 2am with a pager going off, knowing less than the author knows now. Block what an attacker or an unlucky caller could turn into a catastrophe; for the rest, name the cost and let it ship, and never wave a slogan where the tiebreaker is who controls the input.**
