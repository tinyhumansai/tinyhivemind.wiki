# Integration crates

The routing, driver, tool, and adapter crates serve different parts of a host
integration. Start with the smallest boundary your application needs. The
[crate dependency map](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/crate-dependencies.md)
shows their direct Cargo dependencies.

## Route a message

`tinyhivemind-embed` names conversation surfaces with `ConversationKind` and
`ConversationRef`. Its `Router` port accepts a host-provided evaluation;
`route_message` and `route_broadcast` combine that evaluation with eligibility,
escalation, and fallback rules. The model cannot add members or exceed the
configured width. The crate also has `AgentRegistry<A>` for resolving an
accepted route to handles the host already holds.

`tinyhivemind-typesafe` supplies `JevRouter` as one implementation of that
port. It builds Choice and Noul questions, converts responses to fixed-point
evaluations, and waits through `SystemOneTransport`. The host supplies the
transport, credentials, and retry policy. Choice picks routing candidates.
Noul answers are audit signals.

These crates can be used without a completion episode. See the
[routing module](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-embed/src/routing)
and the [TypeSafe crate README](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-typesafe/README.md).

## Run a completion episode

`tinyhivemind-driver` validates a desk, its candidates, and its bound handles
through `HiveGraph` and `BoundHive`. `CompletionDriver` turns committed
utterances into caller-owned `DriverState`. `Conductor` adds conversations,
notices, and turn limits, then gives the host rows to append and seats to run.
The host reports committed sequences back to it. A host that uses this path
binds its handles with `BoundHive`; it does not need a second agent registry.

`tinyhivemind-tools` renders the episode's tool definitions and records
accepted calls and refusals in `EpisodeTools`. The host drains those records
and passes committed events to the driver. A harness with native tools can
call this crate in process. `tinyhivemind-mcp` serves the same record over a
loopback MCP endpoint for a seat that needs a wire. The MCP server is optional
for native tool integrations.

`tinyhivemind-openhuman` connects the driver and tools to OpenHuman seats.
`HostedRunner` uses agents the host builds through `EpisodeHost`; this is the
path for a host that already manages its agents. `EmbedRunner` seats
`openhuman-embed` agents with native tools, with an optional MCP variant.
`RawRunner` builds lower-level OpenHuman sessions. All implement `SeatRunner`.
`run_episode` and `resume_episode` step the driver over a host-owned `Journal`.

The host owns its runtime, transcript, durable appends, and saved conductor
state. The [OpenHuman crate README](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-openhuman/README.md)
and [standalone example](https://github.com/tinyhumansai/tinyhivemind/tree/main/examples/openhuman)
show the runner choices.
