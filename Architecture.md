# Architecture

The host owns the transcript and assigns a global sequence to every row.
TinyHiveMind receives snapshots or borrowed views of that data and returns
decisions. The split between crates follows the kind of work each decision
needs.

| crate | responsibility | waiting boundary |
| --- | --- | --- |
| `tinyhivemind-core` | desks, roster, mentions, approval rules, responder plans, asides, and dispatch decisions | none |
| `tinyhivemind` | session projection, briefings, sharing, recall, digest, and host dispatch edges | host ports |
| `tinyhivemind-hive` | task division, explicit completion, traces, quorum, attention, and bounded episode rounds | none |
| `tinyhivemind-embed` | conversation kinds, agent registry, and semantic routing composition | a router supplied by the host |
| `tinyhivemind-typesafe` | System One request and response types, plus the Jev router | `SystemOneTransport` |
| `tinyhivemind-openhuman` | canonical hive identities bound to existing OpenHuman agents; completion driver | the host executes proposed actions |

`tinyhivemind` depends on and re-exports `tinyhivemind-core`.
`tinyhivemind-hive` re-exports the runtime crate. The embedding crates add
separate integration boundaries; they do not move host storage into the
algebra. See [Integration crates](Integration-crates).

## One transcript, several views

The host's log is the record. A `SessionLog` implementation pages it newest
first; `project_session` validates those pages, filters conversation and
audience, and returns chronological, attributed messages for one viewer.
`SharingState` lets the host deliver later changes from a caller-owned
watermark. A digest is a bounded account of older, desk-visible rows; the
original rows remain searchable. [Transcript projection](Transcript-projection)
and [Recall](Recall) cover those reads.

The core crate resolves desk membership and mentions from supplied snapshots.
The runtime crate waits only where a log read, model choice, approval, or
queue operation is needed. [Host integration](Host-integration) lists each
port and its contract.

## One message can authorize a bounded round

For ordinary responder selection, the ladder chooses one agent for a message.
Mention dispatch and referral each authorize at most one child turn from a
committed reply. A hive episode has a different unit: `HiveStep::Speak` holds
a nonempty vector of turns and one `next_state`. The vector is bounded by
`round_width` for a blind round or `revealed_width` for a revealed round.
The host may schedule the turns concurrently and commits `next_state` only
after every turn is durably appended. Width one preserves sequential behavior.
[ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md)
records this rule.

`tinyhivemind-hive` is pure and uses fixed-point integer scores. Its
`completion` module advances on explicit completion or accepted assignments,
while its deliberation episode uses traces and quorum to settle a topic.
[Hive episodes](Hive-episodes) explains the latter.

## Where to look in the source

Each crate's `src/lib.rs` is the public export surface and crate overview.
Each `src/README.md` indexes feature modules; the module README explains its
types and constraints. The [specifications](https://github.com/tinyhumansai/tinyhivemind/tree/main/docs/specs)
record accepted behavior, and the [ADRs](https://github.com/tinyhumansai/tinyhivemind/tree/main/docs/adr)
record decisions. The code is the authority when a plan or experiment describes
an earlier version.
