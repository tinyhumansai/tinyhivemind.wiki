# Episode policy

Everything an episode is bounded and tuned by sits in one struct.

```rust
pub struct EpisodePolicy {
    pub turn_budget: u32,
    pub round_width: u32,
    pub revealed_width: u32,
    pub blind_round: bool,
    pub dominance_cap: u32,
    pub repetition_cap: u32,
    pub directory: Option<DirectoryPolicy>,
    pub defer_cap: Option<u32>,
    pub distance: Basis,
    pub quorum: QuorumPolicy,
    pub weights: SalienceWeights,
}
```

## The defaults

```rust
EpisodePolicy::DEFAULT = EpisodePolicy {
    turn_budget: 12,
    round_width: 4,
    revealed_width: 1,
    blind_round: true,
    dominance_cap: 50,
    repetition_cap: 3,
    directory: None,
    defer_cap: None,
    distance: Basis::Sequence,
    quorum: QuorumPolicy {
        threshold: 2,
        window: 30,
        require_grounded: true,
        refutation_cap: None,
        require_evidential: false,
    },
    weights: SalienceWeights { recency: 5, importance: 30, relevance: 20, half_life: 20 },
};
```

The budget is small for a reason with a name:
[conformity](https://en.wikipedia.org/wiki/Asch_conformity_experiments) rises
with interaction time, so a long episode buys correlated error rather than
better judgement.

The two widths bound different views. `round_width` applies while seats are
blind to peer contributions. Those seats can run together without losing
information they were allowed to read. `revealed_width` applies after the room
can inspect earlier turns; its default of one lets each next speaker see the
last reply. A width is a ceiling, not a target: fewer eligible bids or a nearly
spent turn budget can make a narrower round. The host commits the round's
`next_state` after all its turns have been appended.

`distance` controls how quorum windows and decay count backward. The default
`Basis::Sequence` counts every host row. `Basis::Live` counts only rows the
episode fold reads. A busy host may prefer the latter so unrelated rows do not
age an episode's evidence. See the
[horizon module](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/horizon).

The salience weights follow the memory-stream retrieval score from
[Generative Agents](https://arxiv.org/abs/2304.03442). Where that
implementation's paper and its code disagree, these follow the code, and decay
is applied by rank in sequence rather than by elapsed time, which is what that
implementation did and what a transcript with no clock can support.

Both narrowing knobs are off, and for the same reason: the benchmark scored them
and they lost. `refutation_cap: None` records a `!refute` in
`TopicStanding::refuted_by` and lets it cap nothing; `require_evidential: false`
counts a support that cites another support the same as one that cites a
measurement. Turning either on is a deliberate choice a host makes with
[the numbers](Benchmarks) in front of it, and the case for doing so is a room
with a **hidden profile**: one member holds a fact that overturns an option
everybody else likes. The simulated benchmark does not cover that case.

## Expert delegation is off too

```rust
DirectoryPolicy::DEFAULT = DirectoryPolicy {
    half_life: 20,
    specialisation: 30,
    credibility: 20,
    prior: 10,
    discredit: 20,
    window: 30,
    floor: 1_000,
};
```

`directory: None` folds no [directory](Transactive-memory), so
`BidReason::Knows` is unreachable and the attention market behaves exactly as it
did before P10. `defer_cap: None` leaves a chain of `!defer` turns bounded only
by `turn_budget`; `Some(0)` is rejected as an error rather than read as "off",
because `None` is off.

A host that wants delegation writes the policy out:

```rust
let policy = EpisodePolicy {
    directory: Some(DirectoryPolicy::DEFAULT),
    defer_cap: Some(2),
    ..EpisodePolicy::DEFAULT
};
```

Both fields are **required but nullable** on the wire, the same shape
`refutation_cap` uses. An absent key is a decode error, so a policy serialized
before P10 fails loudly rather than quietly acquiring a default, and a host
that means to leave the mechanism off has to say `"directory": null`.

It is off because the benchmark has not scored it yet, and the acceptance
criteria were written before any numbers: it must be able to lose, `vote` gets
the same budget, and a mechanism that helps hidden profiles but costs more than
two points on the uniform bench ships off. On a room of uniform expertise the
predicted gain is exactly zero because there is nothing to route on.

## Tune the threshold with the desk

The quorum threshold is the single most consequential setting, and it has a
bound on each side. Five members, 5000 rooms, everything else held constant:

| quorum | deadlocked | exhausted | decided % | correct % |
| --- | --- | --- | --- | --- |
| 2 of 5, below a majority | 514 | 0 | 89.7 | 73.3 |
| 3 of 5, smallest majority | 0 | 29 | 99.4 | 82.1 |
| 5 of 5, unanimity | 0 | 2092 | 58.2 | 55.2 |

Below a majority, rooms [deadlock](https://en.wikipedia.org/wiki/Deadlock).
Five members can put two grounded supporters behind each of two options, and an
episode where two options both carry is deadlocked by definition. No amount of
further support resolves it, because both stay above the line. A majority prevents two disjoint supporter sets from both carrying, and
the measured deadlock rate falls to zero. One member may support multiple
topics, so a majority does not make deadlock impossible in every transcript.

At unanimity, rooms cannot finish.
[Cross-inhibition](https://en.wikipedia.org/wiki/Swarming_%28honey_bee%29)
removes a silenced advocate from a topic's supporter set and does not put them
back, so a single grounded `!object` makes quorum unreachable for the rest of
the episode. Two in five episodes then spend the whole budget without deciding.

For the benchmarked rooms, use a majority of the desk and stop short of
unanimity. `EpisodePolicy::for_room` derives the threshold and scales the
turn budget, decay, and blind round width with the roster.

```rust
let threshold = (agents / 2 + 1).min(agents - 1);
```

A three-member desk is where this bites hardest, because a threshold of three
there is unanimity. That case was found in a live room before it was measured.

## Scale the budget with the desk too

A fixed budget makes a larger room look worse than a smaller one, and the
effect is entirely an artifact of the cap. An eight-member room, 1500 rooms
each:

| budget | decided % | correct % | turns actually spent |
| --- | --- | --- | --- |
| 12 | 65.3 | 63.1 | 10.36 |
| 16 | 89.6 | 82.9 | 10.96 |
| 20 | 94.5 | 86.3 | 11.24 |
| 24 | 96.4 | 87.7 | 11.42 |

A blind opening round costs one turn per member before anybody has seen
anybody, a majority then has to assemble on one option, and the decision has to
be recorded. Three turns per member covers that, and it is a cap rather than a
cost: the eight-member room finishes in 11.4 of the 24 turns it is allowed. At
five members, budgets of 15, 20 and 25 score 82.0, 82.1 and 82.1, so past the
point where the room can finish, extra budget buys nothing.

## Keep the blind round on

Five members, 5000 rooms:

| opening round | decided % | correct % |
| --- | --- | --- |
| blind | 99.4 | 82.1 |
| full visibility | 100.0 | 58.0 |

With full visibility from the first turn the room cascades onto whatever was
proposed first and lands level with a single agent. That is an
[information cascade](https://en.wikipedia.org/wiki/Information_cascade), and
`Visibility::Blind` is what prevents it.
[Condorcet's jury theorem](https://en.wikipedia.org/wiki/Condorcet%27s_jury_theorem)
is the formal reason it matters: pooling beats an individual only while the
individuals are independent.

## Sweeping it yourself

```sh
cargo run --release -p tinyhivemind-hive --example bench -- --sweep
```

The grid is swept relative to desk size rather than in absolute numbers, since
both consequential settings scale with the room. [Benchmarks](Benchmarks) has
the rest, [Hive episodes](Hive-episodes) has what each setting acts on, and
[Further reading](Further-reading) has where the mechanisms come from. The
implementation is
[`src/episode/types.rs`](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-hive/src/episode/types.rs).
