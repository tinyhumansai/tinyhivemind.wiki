# Architecture

The host owns the transcript and assigns a global sequence to every row.
TinyHiveMind receives snapshots or borrowed views of that data and returns
decisions. The five crates are split by dependency boundary.

| Crate | Responsibility | Waiting boundary |
| --- | --- | --- |
| `tinyhivemind-core` | Grammar, session ports, hive folds, routing, TypeSafe System One, and completion driver | Host-supplied ports |
| `tinyhivemind-tools` | Native `tinytools::ToolSpec` definitions, call validation, and records | None |
| `tinyhivemind-hives` | Durable coordination of host-supplied agents across dynamic hives, one serialized turn stream per agent | Async `Storage` port (memory, SQLite, or host) and host `AgentRunner` handles |
| `tinyhivemind-lang` | Portable hive packages: parse, validate, and lower to core values; guarded edits and content-addressed lineage. See [Hive language](Hive-language) | None |
| `tinyhivemind-openhuman` | Attaches hive tools to OpenHuman agents and hands their turns to the `tinyhivemind-hives` coordinator; converts lowered packages for OpenHuman | OpenHuman runtime and the coordinator |

Within core, the `runtime`, `hive`, `embed`, `typesafe`, and `driver` modules
separate concerns without separate Cargo packages. The
[crate dependency map](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/crate-dependencies.md)
shows both dependency edges.

## One transcript, several views

The host's log is the record. A `SessionLog` implementation pages it newest
first; `project_session` validates those pages, filters conversation and
audience, and returns chronological, attributed messages for one viewer.
`SharingState` lets the host deliver later changes from a caller-owned
watermark. A digest is a bounded account of older, desk-visible rows; the
original rows remain in the host log. [Transcript projection](Transcript-projection)
and [Recall](Recall) cover those reads.

Core resolves desk membership and mentions from supplied snapshots. Its
`runtime` module waits for host-supplied log reads and digest generation. The host binds
model choices, approval prompts, and queue operations to pure decisions. [Host integration](Host-integration) lists each
port and its contract.

## One message can authorize a bounded round

For ordinary responder selection, the ladder chooses one agent for a message.
Pure mention dispatch and referral decisions can each authorize at most one
child turn from a committed reply. A hive episode has a different unit: `HiveStep::Speak` holds
a nonempty vector of turns and one `next_state`. The vector is bounded by
`round_width` for a blind round or `revealed_width` for a revealed round.
The host may schedule the turns concurrently and commits `next_state` only
after every turn is durably appended. Width one preserves sequential behavior.
[ADR 0014](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0014-a-round-authorizes-concurrent-turns.md)
records this rule.

Core's `hive` module is pure and uses fixed-point integer scores. Its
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
