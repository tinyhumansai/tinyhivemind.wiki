# Long-horizon tasks

Companion to [Benchmarks](Benchmarks), which measures **one** decision. This
page measures a chain of them, and answers the question the library exists to
ask.

## The claim

> A single agent with context compaction wins at small scale and short horizon.
> A room of agents should win as the work gets longer.

Until `--stages` neither half was stateable here. Nothing compounded, no window
ever bound, and the control the claim is about — *one agent working a long task,
compacting as it goes* — was not an arm.

`--stages N` runs N sub-decisions in sequence. Each stage names its options
distinctly, so a reading taken at one stage can only take up a row at another;
what a member was told persists in its window; and a stage decided wrongly lifts
the next stage's decoy, because the room is reasoning from a false premise.
`solo` is one agent handed **every** member's brief, in one window.

## Compounding is the first-order cost, and it is nobody's fault

Unbounded window:

```text
end-to-end %         1        2        4        8       16
solo              91.5     84.5     71.3     51.6     26.1
hive+             82.5     68.1     45.6     22.7      5.1
```

Per stage both arms are nearly flat — 91.5 → 90.1 and 82.5 → 78.8. End-to-end
falls anyway, because sixteen stages at 90% is 19%. That is most of what makes
long work hard, and it is not a context problem.

## The crossover is real

```text
end-to-end %, 16 stages    solo   solo+fold   hive+
window unbounded           26.1        26.1     5.1
window 32                  24.1        24.1     5.1
window 16                   4.8        17.5     5.1
window 8                    0.5        13.1     5.1
```

At a window of eight rows the room beats `solo` at **every** horizon, and the
mechanism is the predicted one:

```text
held/ep — rows one participant carries
solo   20  40   80  160  320
hive+   4   8   16   32   64
```

Five members, five times fewer rows each. **So the claim holds against an agent
that compacts by dropping rows.**

## And it does not survive compaction done properly

`solo+fold` summarises what leaves the window instead of discarding it.

```text
end-to-end %, window 8     1        2        4        8       16
solo                    73.0     53.9     26.1      7.8      0.5
solo+fold               87.5     77.1     59.0     36.6     13.1
hive+                   82.5     68.1     45.6     22.7      5.1
```

`solo+fold` beats the room at every horizon and every window measured — 13.1
against 5.1 at sixteen stages — while spending sixteen rounds against the room's
108. Capacity barely moves it; what hurts a compacting agent is position bias,
not the ceiling.

## The room is being flattered, and loses anyway

`hive+` is **identical in every cell at every window**, because a window never
binds for a member of the room: its pooling happens through the floor, and this
harness does not charge a transcript read to anybody's window. The room runs the
comparison with a free channel and still loses to `solo+fold`. Charging the read
would move `hive+` down and could not move it up, so the ordering is robust —
but making that charge real is the obvious next work and is not implemented.

## What this says

The claim is half right, and the half that fails is the half that mattered.
Scale beats a single agent under context pressure — against a soloist that
compacts badly. It does not beat one that compacts well, at any horizon or
window measured, and it pays about seven times the depth to lose.

The binding constraint on this task is not context. It is that a room of five
pooling through a floor is worse informed than one agent holding five briefs,
and a horizon does not change that — it multiplies it.

Full numbers and every caveat:
[the experiment](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/experiments/2026-09-09-the-long-horizon.md).
