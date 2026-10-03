# Architecture

The host owns the transcript and assigns a global sequence to every row.
TinyHiveMind receives snapshots or borrowed views of that data and returns
decisions. Crates are split by the work they do and by the dependencies they
need.

| Crate | Responsibility | Waiting boundary |
| --- | --- | --- |
| `tinyhivemind-core` | Desk membership, roster, mentions, approval and responder decisions | None |
| `tinyhivemind` | Session projection, sharing, recall, digest, and host dispatch | Host ports |
| `tinyhivemind-hive` | Task division, explicit completion, traces, quorum, and bounded deliberation rounds | None |
| `tinyhivemind-embed` | Conversation surfaces and semantic routing | Host-supplied `Router` |
| `tinyhivemind-typesafe` | System One wire types and `JevRouter` | Host-supplied `SystemOneTransport` |
| `tinyhivemind-driver` | Validated desk bindings, completion scheduling, and the conducted episode | None; host commits its proposed rows |
| `tinyhivemind-tools` | Episode tool definitions, call validation, and call records | None |
| `tinyhivemind-mcp` | The tool record served over MCP on loopback | TCP socket |
| `tinyhivemind-openhuman` | OpenHuman seat runners and the loop over a host-owned journal | OpenHuman and host `Journal` |

`tinyhivemind` depends on and re-exports `tinyhivemind-core`.
`tinyhivemind-hive` re-exports the runtime crate. The
[crate dependency map](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/crate-dependencies.md)
gives every direct workspace edge. [Integration crates](Integration-crates)
explains which pieces a host uses for routing or a completion episode.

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
