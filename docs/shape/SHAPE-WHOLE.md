# The Shape of the Whole

> Companion to the 25 tenets. These five laws address failures that live in the _composition_ of components — failures no single component owns. Read the tenets first; Roman numerals point to the parent.

There are two ways to ask whether a system will hold. One starts from the part and works up: make each piece correct on its own, get the contract right at every boundary, and trust that well-built parts add up to a sound whole. That is the 25 tenets, local by design. The other starts from the whole and works down: assume something always gives, and the work is bounding what it takes with it. These five laws are that second approach. They address the failures that live in the composition and in no single part.

The objective doesn't change: **minimise what a tired engineer must hold in their head to make a correct change, subject to keeping the blast radius bounded.** The move doesn't change either: push correctness out of vigilance and into structure. What changes is the _type_ of structure — here it's a dependency graph, a capacity model, a consistency contract. Externalise, don't memorise.

---

## I. Draw the graph: independence is a claim, not a default

**The components you call independent fail together through the substrate you forgot they share; map it, or the outage maps it for you.**

Two services on separate hosts, written in different languages, owned by different teams, will _feel_ independent right up until both resolve the same DNS, or read the same config service, or trust the same certificate, or sit in the same availability zone — and then the one thing underneath takes them both down in the same instant. Independence is not the resting state of a distributed system. It is a property you engineer and then _verify_. Common-mode failure is the bill for assuming it came for free.

The graph hides another shape too: the _cycle_ — A needs B needs C needs A, invisible from inside any one service, a deadlock the moment they all boot cold or contend for one pool under load. The graph, not the service, is the unit of reasoning.

- **Infra/cloud:** A hundred "independent" services behind one control plane, one config store, one identity provider — where the bulkhead is real only if the pools, zones, and secrets are genuinely disjoint.
- **Distributed:** A startup cycle three services deep that deadlocks only on a cold boot with an empty cache — runs for years without anyone seeing it.
- **Data/ML:** A feature pipeline and the model that serves it both keyed to one upstream table, so a single schema change fells two systems nobody had written down as related.

**Tension:** The map is itself state, and stale state lies more confidently than no state at all. _Derive_ the graph from traces, the service mesh, infrastructure-as-code — don't draw it once by hand. Map the shared substrate whose joint failure is catastrophic; defer the rest and write down which ones you deferred.

**When you analyze a system, ask:** What single thing, if it died this second, would take down everything I am treating as independent, and did I check that it is disjoint, or only assume it?

> *Lineage:* normal accidents [Perrow 1984]; common-mode failure [Reason 1990]; cell isolation [AWS 2019]; shared fate at scale [Hamilton 2007]

---

## II. Find the loop that will not let go

**The trigger that started the outage is not the thing keeping it down; a system can hold itself in the bad state long after the cause is gone.**

A **metastable failure** has two stable states — a healthy one and a collapsed one — plus a sustaining feedback loop that feeds the collapse its own exhaust. A latency blip trips a wave of timeouts, the timeouts fire retries, and the retries _are_ the new load, so removing the original blip does nothing. The signature is **hysteresis**: the push that knocked you down will not lift you back up. The retry storm is the textbook case.

Capped retries, jitter, breakers, and deadline-aware shedding (V, VI, VII, XIX) are exactly the right tools — prescribed one edge at a time. But at the scale of the whole, the question isn't "does this edge have a deadline" but "does the system have a way back" — a response that _reduces_ the load that caused it, a loop gain below one, and some way to throw out work already past its deadline.

- **Distributed:** A retry storm that outlives the dependency's recovery, because every client synchronised onto the same clock and the queue is full of dead requests.
- **Data/infra:** A cache stampede where every miss regenerates the same hot key, the regeneration load causes the next miss — only coalescing requests breaks the wheel.
- **Capacity:** A system serene at 70% utilisation and bistable at 85%, where one transient spike tips it into collapse it won't climb out of.

**Tension:** Every shed, coalesce, and breaker trip must announce that it fired, or you've hidden the metastable state rather than escaped it. Tune the trigger to the edge of the bistable region, not the comfortable middle.

**When you analyze a system, ask:** If the thing that triggered this outage vanished this second, would the system climb out on its own, or is something it's still _doing_ holding it under?

> *Lineage:* metastable failures [Bronson et al. 2021]; system dynamics [Meadows 2008]; self-stabilisation [Dijkstra 1974]; retry storms [AWS 2021]

---

## III. Name the invariant no service owns

**Every component can be correct on its own while the system as a whole is wrong; the rule that spans them belongs to none of them until you give it a home.**

The parent's defences against contradictory state are all dyadic: parse-don't-validate (III) makes a value legal inside a unit; one source of truth (XIV) keeps a fact honest between an owner and its views; name the boundary (XV) makes a contract legal across a single hand-off. None of them reaches the case where service A, B, and C are each alone entirely consistent, and the _combination_ is illegal: the seat sold twice because two booking nodes each held a locally valid view, the account overdrawn because the debit and the limit live in different stores.

This is a **distributed invariant** — a rule over three or more parties no single party can see far enough to enforce. You decide, out loud, where it lives: a **coordinator** that serialises the decision, a **saga** that sequences local steps with compensations, a **quorum** that makes a majority agree, or an honest admission that the rule is eventually consistent, paired with a **reconciliation** sweep that repairs violations after the fact. What you may not do is leave it implicit — that's the swallowed error (XIII) written at the scale of the whole system.

- **Distributed:** "A seat is sold at most once" across N nodes wants a single owner, a fenced lease (IX), or a reserve-then-confirm saga.
- **Data/infra:** "These two tables always agree" across a service boundary wants one writer and one subscriber, or a reconciliation job that names the drift out loud.
- **Microservices:** "Create the order, charge the card, reserve the stock" is one business invariant wearing three services; a saga with compensating refund and release.

**Tension:** A coordinator is a fresh single point of failure and a new shared substrate (Law I). Coordination is never free, and often the most expensive thing in the building. Spend it only where the invariant is real and its violation costs more than coordination does. Most of what people call invariants will tolerate eventual consistency.

**When you analyze a system, ask:** Which rule lives between these services that none of them owns, where does it live today — in a home or in a hope — and what does enforcing it cost set against what violating it costs?

> *Lineage:* CAP [Gilbert & Lynch 2002]; sagas [Garcia-Molina & Salem 1987]; consensus [Lamport 1998]; fenced lease [Kleppmann 2016]

---

## IV. Compose the control loops on purpose

**An autoscaler, a load balancer, a circuit breaker, and a cache are each a controller; wire four correct controllers together and they will fight.**

The parent contains control loops — the level-triggered reconciler (VIII), the breaker (XIX) — but meets them one at a time. Run several in one system and their _interaction_ becomes a behaviour none of them specifies and none of them can see. The autoscaler removes capacity because load fell; load fell because the breaker opened; the breaker opened because the surviving instances saturated; and now the scale-down deepens the saturation. Every controller did precisely its job — put together they oscillate.

The discipline is borrowed from control theory. Know which signals each loop reads and which it writes. Keep two loops that touch the same variable off the same timescale, so the fast one settles before the slow one stirs. Where they genuinely must move the same lever, give one authority and make the other defer. Don't leave them to argue.

- **Distributed:** An autoscaler and a load-shedder reading the same latency number, one adding capacity while the other rejects traffic.
- **Infra:** A retry policy and a circuit breaker tuned in separate rooms, so the breaker opens and closes in a rhythm the retries themselves drive.
- **Frontend/edge:** A client-side backoff and a server-side rate limiter whose windows resonate against each other.

**Tension:** Damping costs speed, and a loop slow enough to never oscillate is too slow to correct a real fault. Designing loops together pulls against locality (I) and independent deployment. Model the coupled system only where the loops demonstrably interact — most do not.

**When you analyze a system, ask:** When all of these controllers act at once on the same signal, do they settle, or have I only ever checked that each one is correct alone?

> *Lineage:* feedback control [Åström & Murray 2008]; control-structure hazards [Leveson 2011]; coupled-loop oscillation / bullwhip [Sterman 2000]; self-stabilisation [Dijkstra 1974]

---

## V. Probe the whole: green parts are not a green system

**Every component reports healthy while the path through them is broken; health is a property of the route, not of the nodes.**

This is the composition-level twin of observability (XVIII), and it stays blind in a way per-component monitoring can never fix. **Gray failure** is the state where every service's health check is green — it is up, it answers, its dashboard is calm — and yet the request that has to cross all of them does not arrive, because the degradation is differential: bad enough to break the journey end to end, too mild to trip any one check along the way. Eight services each adding a little tail latency that is harmless alone and fatal once it stacks. A node that passes its liveness probe while quietly dropping one packet in twenty.

Probe the path the way a user walks it: end to end, traced edge to edge against a budget (VI). Provoke the composition on purpose with fault injection and game days, so the emergent failure happens in daylight with someone watching. Component health answers "is each part alive." Only a whole-path probe answers "does the system do its job."

- **Distributed:** A request that touches eight green services and times out in the aggregate, because each adds 40% tail latency every local check calls fine.
- **Infra:** A node that sails through its liveness check while dropping 5% of packets — healthy to its own monitor, slow poison to everything routed through it.
- **Data/ML:** A pipeline where every stage flags success and the result is quietly wrong, because correctness was the agreement between stages and no stage owned the agreement.

**Tension:** End-to-end probes are noisy by design and their failures are hard to attribute, so they can't be the only signal. Pair them with the per-component checks of XVIII: component health for fast localisation, whole-path probes for the differential failures component checks miss.

**When you analyze a system, ask:** If every component reports healthy, could a request still fail end to end, and have I ever provoked that failure on purpose to watch it happen?

> *Lineage:* gray failure [Huang et al. 2017]; differential observability; fault injection / chaos engineering [Basiri et al. 2016]; tail-at-scale [Dean & Barroso 2013]; end-to-end arguments [Saltzer, Reed & Clark 1984]
