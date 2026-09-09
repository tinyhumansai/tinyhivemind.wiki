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

That is the entire interface. It is a pure fold over arguments the caller
already holds. There is no trait here for a host to implement, and no storage:
`EpisodeState` is returned, never applied, and the caller commits it after its
turn is durably appended.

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
    Exhausted { spent: u32 },
    Idle,
}
```

`Speak` carries a **round**: the turns authorized to run concurrently, at most
`round_width` of them, plus the single state the episode takes once all of them
are appended. Each `HiveTurn` holds one `agent_id`, one phase, one visibility,
one reason it won the floor, and the watermark it reads the transcript at.

The bound is the type invariant, not the serialization — a round can never
start more turns than the policy authorized, and `round_width: 1` is the
sequential episode that reproduces every recorded number bit-for-bit. See
[ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md).

An episode always terminates, and it always terminates for a reason it can
name. [`Deadlocked`](https://en.wikipedia.org/wiki/Deadlock) and `Exhausted`
are outcomes, not errors: a room that could not decide should say so rather
than produce an answer nobody supported.

## The four mechanisms

### Traces

Agents deposit typed markers in the transcript. Nothing addresses anything.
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
affinity, and `floor_round` takes the `round_width` highest — the
[argmax](https://en.wikipedia.org/wiki/Arg_max) generalized to a top-`k`
selection, and exactly `floor_holder`'s argmax at `round_width: 1`. A member
whose urge does not reach its
[response threshold](https://en.wikipedia.org/wiki/Task_allocation_and_partitioning_of_social_insects)
does not bid at all, and an empty round is how `Idle` happens. The arrangement
is [Pandemonium](https://en.wikipedia.org/wiki/Pandemonium_architecture)'s
decision demon and the entomologists' response-threshold model of division of
labour, which are the same mechanism reached from two directions. See
[`src/attention/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/attention).

Taking the top `round_width` bids rather than everyone above threshold is what
bounds the round. The bound is the type, not a check applied after the fact:
`Speak` can never carry more turns than the policy authorized, and there is no
way to express an unbounded fan-out.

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
contested topic — and who has taken no position on it — gets one bonus to bring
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

## Visibility, and what fan-out is actually for

```rust
pub enum Visibility { Blind, Full }
```

A hive mind is normally built as unbounded fan-out: publish a task, wake N
agents, gather the replies. This crate authorizes a **bounded round** instead,
and the reasoning is not only about safety.

Sparse communication topologies match or beat fully connected ones in
[multi-agent debate](https://arxiv.org/abs/2305.14325) at much lower cost.
[Conformity](https://en.wikipedia.org/wiki/Asch_conformity_experiments) rises
with interaction time, so convergence is a warning signal as much as a success
signal, which is the same concern
[groupthink](https://en.wikipedia.org/wiki/Groupthink) names in people.
Parallel fan-out wins on genuinely decomposable work, and a room choosing
between *options* is not that — a task with several independent *facets* is,
and there one seat per facet beats a single agent from two facets on
([Task variety](Task-variety)).

What fan-out really buys inside one decision is independence: a first position
formed without sight of peers. This crate buys that as `Visibility::Blind`, a
filter on what one turn sees — and a concurrent round *is* a blind round, since
members writing simultaneously cannot read each other. The filter and the
concurrency turn out to be the same mechanism seen from two sides.

It is worth 24 points of accuracy in the benchmark. Without it, rooms
[cascade](https://en.wikipedia.org/wiki/Information_cascade) onto whatever was
proposed first and land level with a single agent. See [Benchmarks](Benchmarks),
[ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md)
and [ADR 0002](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0002-hive-episodes-are-sequential.md).

## What this is not

It is not a claim that group deliberation produces better answers. Almost every
positive multi-agent result in the literature is confounded by compute, and
[self-consistency](https://arxiv.org/abs/2203.11171) at a matched token budget
is the honest control. This is a protocol for bounded deliberation with an
auditable termination reason, and nothing more.
