# Depth and width

Companion to [Benchmarks](Benchmarks), which reports what each arm decides.
This page reports what each arm *waits for*.

## Two costs, not one

Every table in this benchmark priced work in `turns/ep`. That is only a cost if
turns are serial, and a seat is an async session. So the harness now reports
`rounds/ep` beside it:

- **`turns/ep` is width** — model calls, what the turn budget bounds, and what
  every number recorded before [ADR 0014] was priced in.
- **`rounds/ep` is depth** — every turn in one round is authorized against the
  same transcript and none of them can read another, so a host waits once for
  all of them.

The first thing the new column says is about the control arm:

```text
arm       turns/ep rounds/ep   decided %   correct %
ladder        1.00      1.00       100.0        57.6
vote         15.00      1.00       100.0        78.5
hive+         6.75      6.75        99.4        82.1
```

`vote` is depth **one**. Each of its answers comes from a member's own private
evaluation alone, having seen nothing, so no call in it waits on any other. The
matched-budget control was never spending more wall clock than the
deliberation — it was spending about seven times less, and being charged for
the opposite. The recorded `hive+ − vote: +3.6 [+2.1, +5.0]` is 3.6 points of
accuracy for roughly seven times the waiting.

## Width is two mechanisms with opposite prices

```text
arm       turns/ep rounds/ep   decided %   correct %
hive+         6.75      6.75        99.4        82.1
hive+wide     7.64      3.38        89.5        77.1
hive+blind    6.75      3.75        99.4        82.1
```

`hive+wide` widens every round. Depth halves; accuracy falls five points and the
decision rate ten. `hive+blind` widens only **while the room is blind**, and is
identical to `hive+` in every column but depth — same turns, same decision rate,
same accuracy — at 44% fewer rounds.

One sentence explains it: a blind member cannot read a peer's row whether or not
it ran concurrently with that peer, so widening a blind round changes no
projection anybody sees. A revealed member's turn depends on exactly the row a
concurrent peer is writing.

That is why the episode policy carries two bounds. `round_width` defaults to
four and `revealed_width` to one: all of the free concurrency, none of the paid
kind. A blind round is additionally capped at the members not yet heard —
without that it overshoots the blind phase and stops being free.

## Across the room sizes

Hidden profile, 1000 rooms per size.

```text
correct %           3        5        8       16       32       64
hive+            31.3     16.0      8.7      1.0      0.0      0.0
hive+blind       31.2     16.0      8.7      1.0      0.0      0.0
hive+wide        29.3     14.9      5.2      0.7      0.0      0.0

rounds/ep           3        5        8       16       32       64
hive+             4.5      6.4      9.6     17.2     33.1     65.1
hive+blind        2.5      3.4      3.6      6.9     14.7     31.0
```

`hive+blind` tracks `hive+`'s accuracy to a tenth of a point at every size, at
less than half the depth.

## What this does not show

**Concurrency does not rescue the scale collapse.** `hive+blind` is 0.0% at
thirty-two members, exactly as `hive+` is. Depth was never why every
floor-bound channel dies on a hidden profile — the lone fact-holder being one
voice among more and more of them is, and a round changes *when* members speak
rather than *what* any of them can read.

**Rounds are a count, not seconds.** No wall clock was measured. What a host
saves is that count times whatever a turn costs it, minus whatever its own
fan-out costs, and this harness measures neither.

**One task family, simulated members.** The participants are arithmetic.

[ADR 0014]: https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md
