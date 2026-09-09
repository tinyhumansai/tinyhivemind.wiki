# Task variety

A room is not a longer agent. It is a **wider** one — and only where the work
has edges to divide it along.

[Long-horizon tasks](Long-horizon-tasks) tested the first half of the library's
own claim and refuted it. On a task that merely gets *longer*, a single agent
that compacts by a superseding account beats a room of five at every horizon
and every window, and pays about a seventh of the depth to do it. Length is not
what a room is for.

This page is the other half: what happens when a task gets **wider**.

## It is a library mechanism, not a benchmark arm

`tinyhivemind_hive::division` ships the shape:

```rust
let division = divide(&facets, "engineering", &roster, &desks, Some(&known), DivisionPolicy::DEFAULT)?;

for round in 0..division.depth() {          // what a host actually waits for
    for assigned in division.round(round) {  // these run at once
        let mine = division.scoped(&assigned.facet, &transcript);
        // hand `mine` to `assigned.owner`
    }
}
```

`DivisionPolicy::DEFAULT` **divides**, and follows the
[transactive-memory directory](Transactive-memory) where it has an opinion on
who knows a facet. It is the only default in the crate that is on: every other
opt-in mechanism there was measured and lost or broke even, and this one was
measured and won. A task of one facet divides into one seat answering alone —
the rule falling out of the general case rather than a branch beside it, which
`Division::is_alone` reads.

`Division::scoped` carries the half that actually wins: an owner sees its own
facet's rows and none of the others'. What it deliberately does *not* do is
pool — an owner must still see its peers' readings **of its own facet**, and
putting those rows in front of it is the host's job. See
[ADR 0015](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0015-the-division-of-labour-is-the-default-shape.md).

## The regime

`--facets F` runs F independent sub-decisions belonging to one task — a rollout
decision and a migration decision and a naming decision, each wanting different
attention, none waiting on the others.

Nothing compounds through time; no facet poisons another. What compounds is the
*conjunction*: a task counts as done only when **every** facet is right, so the
headline falls with width for every arm and the question is how fast. Each
facet names its options distinctly, so a reading taken on one can only ever
occupy a row in another's window — never be scored against its question.

`--roles` gives each facet an **owner**, `facet % members`, fixed by
construction rather than drawn. The owner reads that facet at the room's base
noise while everybody else widens. Information is redistributed, never created.

## The arms

| arm | what it is |
| --- | --- |
| `solo` | one agent handed every reading on every facet, deciding all of them alone in one window, compacting by eviction |
| `solo+fold` | the same agent compacting by a superseding account — the arm that won the horizon |
| `hive+fold` | facet `f` decided by member `f % n`, reading its peers' readings **of its own facet only**, folding what overflows, carrying only the facets it owns |
| `hive+alone` | the matched control: that seat with the pooling removed |
| `hive+` | the room deliberating every facet on the floor |
| `hive+pooled` | the ceiling |

`hive+fold` is the horizon's winner made into a seat: *keep `solo+fold`, and run
one of them per facet*. Its depth is `⌈F / n⌉` rounds rather than `F`, because
independent facets are exactly what a
[concurrent round](Hive-episodes) authorizes to run at once.

## The result

`all-facets %`, five members, owned facets, an eight-row window, 2000 tasks per
width:

```text
                    F=1      F=2      F=4      F=8
solo               63.3     35.9     12.2      1.5
solo+fold          78.7     56.9     28.1      7.8
hive+fold          78.7     61.1     35.9     13.0
hive+alone         56.6     32.5     11.2      1.7
hive+              68.2     46.8     21.1      4.1
```

At **one facet** the room and the soloist are identical — 78.7 against 78.7, the
same seeds, the same arithmetic. One task needs one agent. From **two facets**
the room pulls ahead and the gap widens with width: at eight it scores 1.7× the
soloist.

The mechanism is in the per-facet rate. `hive+fold` is **flat** in width at
77.9; `solo+fold` decays from 78.7 to 73.2, because its window fills with the
facets it is not currently deciding and a seat's never does. Thirty-two rows
against a hundred and sixty, and two rounds against eight.

## Three things that bound the claim

- **At an unbounded window every pooling arm is identical at every width.** The
  advantage is entirely the window. There is no free lunch in the split.
- **Without roles the effect vanishes** — 33.9 against 34.0 at eight facets.
  Dividing the load buys nothing on its own. Dividing it along a line where
  competence differs is what buys: the owner's good reading sits at the edge of
  a small window where the same reading, buried in a crowded one, is discounted
  by the [U-curve](Long-horizon-tasks).
- **`hive+alone` scores 1.7.** Splitting a task and *not* pooling what the room
  knows about each piece is worse than not splitting it at all.

## What the floor costs

`hive+` — the whole room deliberating every facet together — scores **4.1**
against `hive+fold`'s 13.0, and spends **29 times** the depth. Every member
carrying every facet's brief is the soloist's problem with extra steps. The
mechanism that wins here is the division, not the deliberation.

## What would falsify it

The soloist aggregates by an unweighted mean, so it averages one sharp reading
with four wide ones. A soloist that knew whose reading to trust would narrow
this gap, and that is the first thing to try against the result. The room is
given no such knowledge either — an owner reads its own facet, it weights
nobody.

The result does *not* rest on how much a summary is worth: swept from 0.35 down
to 0.0, which is compaction by pure eviction, `hive+fold` leads at every value.

The full record is in
[`docs/experiments/2026-09-09-variety-and-roles.md`](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/experiments/2026-09-09-variety-and-roles.md).
