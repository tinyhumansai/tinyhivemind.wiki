# Episode policy

`EpisodePolicy` bounds a hive deliberation. Pass it to `step` with the
caller-owned episode state, projected transcript, roster, and desks. The fold
returns a decision or a bounded round to run; the host commits the returned
state after all authorized turns are appended.

## Current fields

| Field | What it controls | Default |
| --- | --- | --- |
| `turn_budget` | Maximum turns in the episode. | 12 |
| `round_width` | Maximum simultaneous seats while the round is blind. | 4 |
| `revealed_width` | Maximum simultaneous seats after peers become visible. | 1 |
| `blind_round` | Whether the opening hides peers' current contributions. | `true` |
| `dominance_cap` | Grounded share above which a speaker is damped. | 50% |
| `repetition_cap` | Distinct supporters after which restating a topic adds no salience. | 3 |
| `distance` | Whether recency counts host sequences or live rows. | `Basis::Sequence` |
| `quorum` | Distinct support threshold, window, and grounded-support rule. | `QuorumPolicy::DEFAULT` |
| `weights` | Fixed-point salience and decay weights. | `SalienceWeights::DEFAULT` |

The default quorum needs two distinct supporters within a window of 30 and
requires grounding. A proposal does not carry merely because it is repeated.
The [quorum module](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-core/src/hive/quorum)
contains the exact fold.

Use `EpisodePolicy::for_room(members)` for a larger desk. It sets a budget of
three turns per member with a floor of six, scales quorum and salience to room
size, and allows the whole blind opening round to run together. Its revealed
width stays one. This avoids a large room spending its entire budget before
every member has contributed once.

A width is a ceiling. Each seat still has to clear its response threshold, and
the remaining turn budget may narrow the round. Width one gives the sequential
protocol. With larger blind width, peers in the same round cannot read each
other. [ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md)
records the round rule.

Earlier policy drafts included a refutation cap, evidential quorum requirement,
directory setting, and deferral cap. The budget allocator was also an experimental
option. Those paths were retired after measurement; they are not fields to set
on today's policy. See [ADR 0027](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0027-retire-unused-adapters-and-optional-mechanisms.md)
and the [benchmark report](Benchmarks) for the recorded results.
