# Integration crates

Three crates connect the transcript mechanics to an embedding application.
They cover different boundaries and can be adopted separately.

## Host-neutral routing

`tinyhivemind-embed` names a `ConversationKind` and `ConversationRef`,
so a host can state whether a message belongs to a desk, direct conversation,
or another surface without exposing its own chat ID type. It combines a
semantic `Router` with deterministic eligibility and fallback in
`route_message` and `route_broadcast`. `AgentRegistry<A>` maps accepted
canonical route IDs to agent handles the host has already created.

The host supplies candidates, availability, routing policy, and the router.
The crate validates the resulting plan; the model does not decide membership
or the permitted round width. See the
[routing module](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-embed/src/routing)
for the accepted output types.

## TypeSafe System One

`tinyhivemind-typesafe` implements the router boundary with `JevRouter`.
It builds batched Choice and Noul questions and converts wire responses to
fixed-point evaluations. `SystemOneTransport` is its sole waiting port.
Credentials, HTTP, and retry scheduling stay with the host.

Choice scores select a primary candidate and can include other eligible
candidates above the configured threshold, within the width bound. Noul
answers are separate audit signals. The
[crate README](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-typesafe/README.md)
describes the wire boundary.

## OpenHuman adapter

`tinyhivemind-openhuman` binds canonical hive IDs to existing
`openhuman_embed::Agent` handles. `HiveGraph` validates one desk and its
routing candidates. `OpenHumanHive` holds the bindings.
`CompletionDriver` returns pending rounds and proposed host actions, then
folds host-committed utterances by their assigned sequence into caller-owned
`DriverState`.

The host creates and runs agents, appends transcript rows, supplies their
committed sequences, and persists the driver state. Reconstructing the driver
with that state preserves freshness receipts, so committed posts, private
routes, broadcasts, and completion calls are recognized across restarts.
The [crate README](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-openhuman/README.md)
and [standalone example](https://github.com/tinyhumansai/tinyhivemind/tree/main/examples/openhuman)
show the boundary in use. This adapter is the workspace's explicit
OpenHuman-specific crate and sets the root workspace's Rust version floor.
