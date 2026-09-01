# Trace grammar

Coordination in `tinyhivemind-hive` is
[stigmergic](https://en.wikipedia.org/wiki/Stigmergy) in
[Grassé](https://en.wikipedia.org/wiki/Pierre-Paul_Grass%C3%A9)'s sense: work
leaves a trace in a shared medium, and the trace is the stimulus for the next
piece of work. The transcript is the medium. No agent addresses another, and
nothing in
[`src/trace/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-hive/src/trace)
dispatches anything.

## One marker line

```text
!<kind> [#topic] [>target] [^cite ...] [free text]
```

A marker is recognised only at the start of a line, ignoring leading
whitespace, and only outside a fenced code block. Inline backticks need no
masking, since a marker preceded by a backtick is by definition not line
leading.

```text
!propose #stage Stage the rollout across three regions.
!support #stage ^1 Staging bounds the blast radius if the migration is wrong.
!object >3 The regions are not independent, so this does not bound anything.
!commit #stage
```

## The six kinds

| kind | what it does |
| --- | --- |
| `propose` | puts a new option on the floor |
| `support` | adds the author to a topic's supporter set |
| `object` | silences the advocate of the targeted message |
| `evidence` | supplies grounds without taking a position |
| `question` | asks for something the room has not established |
| `commit` | records the decision after quorum |

Note what `object` does. It names a message, not a topic, and it removes that
message's author from the supporter set of the topic they were advocating. That
is [cross-inhibition](https://en.wikipedia.org/wiki/Swarming_%28honey_bee%29),
and [Episode policy](Episode-policy) has the numbers on why the asymmetry is
load bearing.

## Reading

```rust
let traces = read(&transcript);
```

`read` folds a projected transcript into traces in sequence order. A message
carrying no marker contributes nothing, so a transcript of ordinary
conversation folds to an empty medium. Nothing is coerced into a vote for
having been typed in a deliberating room.

`resolve` handles one body. Passing `None` extracts from the body. Passing
`Some`, including an empty vector, selects from what extraction found there,
which is a deliberately narrower contract than `mention::resolve` has. There is
no host-side resolution step a supplied trace could legitimately carry, so a
supplied entry can only name which extracted trace to keep, by its offset and
kind. Anything else it claims (a different topic, target, citation, or text) is
discarded in favour of what the body actually says, and a repeated offset is
rejected rather than selecting the same trace twice.

`TRACE_CAP` is 16. A body depositing more keeps the first sixteen in reading
order, for the same reason [`MENTION_CAP`](Mentions) exists: one message must
not be able to grow the fold without limit.

## What real models get wrong

Running the grammar against live agent CLIs surfaced four failures the
simulation could not reach, and every one of them is a host obligation rather
than something the library can impose. Three of the four appear in the
[published taxonomy of multi-agent failures](https://arxiv.org/abs/2503.13657)
as well.

Models coin two names for one idea, so support splits across `#rollout` and
`#rollout-strategy` and never adds up to a quorum. The fix is a prompt that
names the options already on the floor, folded through the library's own
`standings`, with each option's supporter count and how many it needs.

Models restate their own last line verbatim, sometimes for four consecutive
turns. `repetition_cap` damps a restated support and cannot see this. The fix
is showing a participant its own last line and asking for something that moves
the room on.

Models write `!commit` while the room is still deliberating, which adds no
supporter and can burn a whole budget recording a decision that was never
reached. The fix is offering only the moves that count in the turn's phase.

Models drop the `#`, so the line names no topic and deposits nothing. The fix
is calling out the sigils explicitly, with a right and a wrong example.

[Benchmarks](Benchmarks) has the full account of those runs.
