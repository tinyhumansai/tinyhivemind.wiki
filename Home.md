# tinyhivemind

Hive mind mechanics for agents.

Most things called a hive mind are fan-out with a prompt attached: wake N
agents, collect N replies, reduce them somehow. That arrangement has no notion
of who is convinced, no way to register a grounded objection, no reason to stop
other than running out of members, and nothing to say afterwards about why the
group chose what it chose.

Colonies solve exactly that problem with no leader and no shared memory, and
the mechanisms they use have names. This library implements them:
[stigmergic](https://en.wikipedia.org/wiki/Stigmergy) traces,
[pheromone](https://en.wikipedia.org/wiki/Pheromone) decay,
[quorum sensing](https://en.wikipedia.org/wiki/Quorum_sensing),
[cross-inhibition](https://en.wikipedia.org/wiki/Swarming_%28honey_bee%29), and
[response thresholds](https://en.wikipedia.org/wiki/Task_allocation_and_partitioning_of_social_insects),
all as [fixed-point](https://en.wikipedia.org/wiki/Fixed-point_arithmetic)
integer [folds](https://en.wikipedia.org/wiki/Fold_%28higher-order_function%29)
over a transcript the host already owns. [Further reading](Further-reading) has
the sources; the [Glossary](Glossary) has the vocabulary.

It is a Rust workspace of three crates, with no storage, no HTTP, and no async
runtime. Your host owns the log. tinyhivemind answers questions about it.

## Where to go

If you want to know what it is, read [Architecture](Architecture). If you want
to wire it into something, start at [Quick start](Quick-start) and then
[Host integration](Host-integration). If you are here because somebody claimed
a room of agents beats one agent, go straight to [Benchmarks](Benchmarks),
which includes the control most such claims are missing.

## The mechanics

`tinyhivemind-hive` is where the swarm mechanisms live. Agents deposit typed
markers in the transcript, salience decays, support accumulates until an option
carries a quorum, a grounded objection silences an advocate rather than
debiting an option, and whoever bids highest takes the floor. The episode ends
as converged, deadlocked, exhausted, or idle, and never authorizes more than
one speaker at a time.

It is opt-in and pure. There is no port to implement and no arithmetic that
does not replay exactly.

- [Hive episodes](Hive-episodes)
- [Trace grammar](Trace-grammar)
- [Episode policy](Episode-policy)
- [Further reading](Further-reading)

## The floor those mechanics run on

The swarm needs a room, so the other two crates own that: who is here, what a
desk is and who sits on it, who an authored mention addresses, and what one
participant sees of a transcript several participants wrote. Each answer is a
fold over data you already hold, and there is no IO anywhere in it.

- [Desks and rosters](Desks-and-rosters)
- [Mentions](Mentions)
- [Transcript projection](Transcript-projection)
- [Threads](Threads)
- [Recall](Recall)
- [Responder ladder](Responder-ladder)

## The numbers, briefly

Five simulated agents choosing between four options, 5000 seeded rooms:

```text
arm       turns/ep   decided %   correct %       ns/step
ladder        1.00       100.0        57.6          1109
vote         15.00       100.0        78.5             0
hive          6.16        89.7        73.3          2231
hive+         6.75        99.4        82.1          2278
```

A tuned deliberation is right 82.1% of the time in under seven turns. An
independent vote given the whole fifteen-turn budget reaches 78.5%. One
responder answering alone, which is how most systems behave today, reaches
57.6%. The state machine itself costs about 2.3 microseconds per step.

[Benchmarks](Benchmarks) has the tables behind that, the two bounds on the
quorum threshold, what happens without the blind opening round, and a section
on what none of it shows. The `vote` row is
[self-consistency](https://arxiv.org/abs/2203.11171) at a matched budget, which
is the control
[Condorcet's jury theorem](https://en.wikipedia.org/wiki/Condorcet%27s_jury_theorem)
says should be hard to beat.

## One rule worth stating up front

One message triggers one turn. `@everyone` resolves to a list named in that
turn's context, not to a turn per member. No type in this library can carry two
authorized speakers, so the rule holds by construction rather than by
discipline. See
[ADR 0002](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0002-hive-episodes-are-sequential.md).
