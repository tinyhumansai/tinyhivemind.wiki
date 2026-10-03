# Hive episodes

A shared desk cannot converge on its own. A message picks one responder off the
[ladder](Responder-ladder), that agent replies, and the interaction ends.
`tinyhivemind-hive` is what happens when you want the room to actually decide
something. Every mechanism below is borrowed from something that already works
without a leader: see [Further reading](Further-reading) for the sources and
the [Glossary](Glossary) for the vocabulary.

## The shape

```rust
step(state, transcript, roster, desks, policy) -> HiveStep
```

That is the deliberation interface. It is a pure fold over arguments the
caller already holds. There is no trait here for a host to implement and no
storage. When `step` authorizes a round, the host appends every turn before
committing the returned `EpisodeState`. The separate `completion` module
tracks work until agents explicitly complete it.

Every score inside is
[fixed-point](https://en.wikipedia.org/wiki/Fixed-point_arithmetic) integer, so
every payload derives `Eq` and every fold reproduces exactly. The
implementation is
[`crates/tinyhivemind-hive/src/episode/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/episode).

## Outcomes

```rust
pub enum HiveStep {
    Speak { turns: Vec<HiveTurn>, next_state: Box<EpisodeState> },
    Converged { topic: TopicId, standing: Box<TopicStanding> },
    Deadlocked { topics: Vec<TopicId> },
    Exhausted { spent: u32, standings: Vec<TopicStanding>, visibility: Visibility },
    Idle,
}
```

`Speak` authorizes a nonempty, bounded round. Each `HiveTurn` names one
`agent_id`, phase, visibility, and reason for taking the floor. The round has
one `next_state`, which charges every authorized speaker. Blind turns are
bounded by `round_width`; revealed turns are bounded by `revealed_width`.
The host may run seats in a round concurrently. It commits `next_state` only
after every turn in that round is durably appended. A width of one gives the
earlier sequential protocol. See [ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md).

An episode always terminates, and it always terminates for a reason it can
name. [`Deadlocked`](https://en.wikipedia.org/wiki/Deadlock) and `Exhausted`
are outcomes, not errors: a room that could not decide should say so rather
than produce an answer nobody supported.

## The four mechanisms

### Traces

Agents deposit typed markers in the transcript. The grammar has eight kinds,
with optional `#topic`, `>target`, and `^cite` fields where each kind permits
them. Nothing addresses another agent.
This is [stigmergy](https://en.wikipedia.org/wiki/Stigmergy) in
[Grassé](https://en.wikipedia.org/wiki/Pierre-Paul_Grass%C3%A9)'s sense, and
the transcript is the medium. See [Trace grammar](Trace-grammar) and
[`src/trace/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/trace).

### Salience

A weighted sum of an
[exponentially decaying](https://en.wikipedia.org/wiki/Exponential_decay)
recency term, a standing importance term, and a caller-supplied relevance term.
The shape is the memory-stream retrieval score from
[Generative Agents](https://arxiv.org/abs/2304.03442). Where that paper and its
released code disagree on weights, this follows the code, and decay is applied
by rank in sequence rather than elapsed time, which is what a transcript with
no clock can support.

Decay is not optional. Without it the participant who spoke first holds the
floor forever, which is the failure mode
[ant trails](https://en.wikipedia.org/wiki/Ant_colony_optimization_algorithms)
avoid only because [pheromone](https://en.wikipedia.org/wiki/Pheromone)
evaporates. See
[`src/salience/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/salience).

### Quorum

A topic carries when `threshold` distinct participants have supported it within
the last `window` sequences. Not when it holds a majority of anything: the
count is local, order independent, and
[idempotent](https://en.wikipedia.org/wiki/Idempotence), so a participant
catching up late folds to the same standing as one that watched live. This is
[quorum sensing](https://en.wikipedia.org/wiki/Quorum_sensing), in the version
[honeybee swarms](https://en.wikipedia.org/wiki/Swarming_%28honey_bee%29) use
rather than the bacterial one it is named for. Under `require_grounded`,
support citing nothing is ignored entirely and joins neither the supporter set
nor the weight.

Cross-inhibition targets the advocate, not the option. An objection naming a
message removes that message's author from the supporter set of the topic they
were advocating. Subtracting from a score cannot break a tie between two
equally supported options. Silencing an advocate can, and that asymmetry is the
whole reason the mechanism is shaped this way. It comes from the stop signals
[honeybee swarms](https://en.wikipedia.org/wiki/Swarming_%28honey_bee%29) use
to settle a nest site, not from voting theory, and it has the same shape as
[lateral inhibition](https://en.wikipedia.org/wiki/Lateral_inhibition) in
neural systems. See
[`src/quorum/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/quorum).

### The attention market

Every eligible member computes an urge from the salience field and its own
affinity, and `floor_holder` takes the
[argmax](https://en.wikipedia.org/wiki/Arg_max). A member whose urge does not
reach its
[response threshold](https://en.wikipedia.org/wiki/Task_allocation_and_partitioning_of_social_insects)
does not bid at all, which is how `Idle` happens. The arrangement is
[Pandemonium](https://en.wikipedia.org/wiki/Pandemonium_architecture)'s
decision demon and the entomologists' response-threshold model of division of
labour, which are the same mechanism reached from two directions. See
[`src/attention/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/attention).

`floor_holder` returns the highest bid for a single turn; `floor_round`
returns up to the policy width for an episode round. Every returned seat had to
clear its response threshold. The bound is part of the selection, so the host
never receives an unbounded set of speakers.

Three corrections fold into the bid rather than sitting beside it. Dominance
share is measured over grounded, surviving contributions rather than raw
message count, because raw count is a proxy an agent inflates for free, and
[equality of turn taking](https://doi.org/10.1126/science.1193147) is one of
the few robust predictors of a group's collective performance. Repetition
scores nothing once a topic has `repetition_cap` distinct supporters, because
the rumour has met enough peers who already know it. Step repetition is among
the
[most commonly observed multi-agent failures](https://arxiv.org/abs/2503.13657),
and that is a protocol bug rather than a model one. Delegation is the third,
and the only one that reads a term the transcript had to earn: when a host
supplies a [directory](Transactive-memory), the member it names on the
contested topic gets one bonus if they have taken no position on it, to bring
its fact out. It is off unless a directory is supplied, and it stops the moment
its holder argues the topic.

Bids therefore carry bonuses for a member that was cited or objected to, for a
member that has backed neither side of a deadlock, for the directory's holder
of the contested topic, and for the least-heard member when the room is
lopsided, plus a penalty for a member over the dominance cap. The precedence
runs `Addressed > Dissent > Knows > Quiet > Salience`: being addressed is a
fact about *this* message where the directory is only an estimate, and dissent
outranks the estimate because an unbroken deadlock ends the episode and a
routing preference must never suppress the one member who could break it.

## Phases

```rust
pub enum Phase { Deliberate, Commit }
```

The transition is one way. Deliberation and commitment are different kinds of
turn, and a room that has settled does not reopen because a late trace arrived.

`commit_boundary` records the sequence standings were folded to when the phase
first flipped. A `!commit` trace only counts toward `Converged` when its
sequence is strictly greater than that boundary, so a trace that happens to
share the carried topic and predates the commit turn cannot be misread as
evidence that turn recorded a decision.

## Visibility, and why there is no fan-out

```rust
pub enum Visibility { Blind, Full }
```

A blind round can run several seats at once because each seat's projection
hides its peers' contributions from that round. Once the room can see its own
work, the default revealed width is one. Wider revealed rounds trade away the
chance to read a peer's latest turn.

Sparse communication topologies match or beat fully connected ones in
[multi-agent debate](https://arxiv.org/abs/2305.14325) at much lower cost.
[Conformity](https://en.wikipedia.org/wiki/Asch_conformity_experiments) rises
with interaction time, so convergence is a warning signal as much as a success
signal, which is the same concern
[groupthink](https://en.wikipedia.org/wiki/Groupthink) names in people.
`division::divide` assigns genuinely separate facets to seats. A deliberation
round instead uses `Visibility::Blind` to form first positions independently,
then lets later turns inspect the room's work.

It is worth 24 points of accuracy in the benchmark. Without it, rooms
[cascade](https://en.wikipedia.org/wiki/Information_cascade) onto whatever was
proposed first and land level with a single agent. See [Benchmarks](Benchmarks)
and
[ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md).

## What this is not

It is not a claim that group deliberation produces better answers. Almost every
positive multi-agent result in the literature is confounded by compute, and
[self-consistency](https://arxiv.org/abs/2203.11171) at a matched token budget
is the honest control. This is a protocol for bounded deliberation with an
auditable termination reason, and nothing more.
