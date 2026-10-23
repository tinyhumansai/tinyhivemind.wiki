# Integration crates

The host can use routing, completion, and tool handling separately. The
[crate dependency map](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/crate-dependencies.md)
shows the direct Cargo edges.

## Route a message

`tinyhivemind_core::embed` defines host-neutral `ConversationKind` and
`ConversationRef` values. Its `Router` port supplies an evaluation;
`route_message` and `route_broadcast` apply eligibility, escalation, and
fallback rules. The model cannot add a member or exceed the configured width.
A host keeps its own agent handles. When it runs a completion episode,
`BoundHive` in the driver binds those handles to the desk.

`tinyhivemind_core::typesafe` provides `JevRouter` for that routing port. It builds
Choice and Noul questions, turns System One answers into fixed-point
probabilities, and waits through `SystemOneTransport`. The host supplies the
transport, credentials, and retries. These routing modules can be used without
a completion episode.

## Run a completion episode

`tinyhivemind_core::driver` validates a desk and its bound handles through
`HiveGraph` and `BoundHive`. `CompletionDriver` turns committed events into
caller-owned `DriverState`. `Conductor` adds conversations, notices, and turn
limits. It proposes rows and turns; the host appends rows and reports their
sequences back.

`tinyhivemind-tools` renders `tinytools::ToolSpec` definitions for episode tools and validates their calls through
`EpisodeTools`. The host gives these definitions to its native tool interface,
then drains the accepted call records into the driver. The retired
`tinyhivemind-mcp` crate used to serve the same record over a loopback socket.
See [ADR 0027](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0027-retire-unused-adapters-and-optional-mechanisms.md).
This removal concerns TinyHiveMind's adapter. A consuming application may
still run its own MCP server for unrelated tools.

`tinyhivemind-openhuman` connects the driver and tools to OpenHuman seats.
`HostedRunner` uses agents the host builds through `EpisodeHost`; `EmbedRunner`
uses `openhuman-embed` agents with native tools. Both implement `SeatRunner`.
`run_episode` and `resume_episode` step over a host-owned `Journal`. The host
owns the executor, transcript, durable appends, and saved conductor state.
The OpenHuman example also uses OpenHuman's `AgentRegistryEntry`, which is
separate from the retired `AgentRegistry`.

## Deploy a hive package

`tinyhivemind-lang` defines a hive, including what its agents run with (see
[Integrations](Integrations)). `tinyhivemind-openhuman` deploys it:
`PackageSource::load` checks a package directory and
`HiveDeployment::from_packages` builds one runtime from one or more packages,
with seats, MCP servers, skills, permissions, workflows and toolpack group modes
applied. `HiveConfig`, the adapter's own manifest format, is retired as an input,
so a package is the only definition to write, edit and check. The adapter's
deployment plan is crate-internal.

`tinyhivemind-exec` runs the executable tools and hooks a package declares.
It depends on `tinyhivemind-lang` for the declarations and `tinytools` for the
native tool trait, names no harness type, and spawns processes, so it is outside
the pure crates `assert-pure.sh` guards. `ProgramTool` presents one declaration
as a `tinytools::Tool`; `HookRunner` runs a seat's `pre_tool_use`,
`post_tool_use` and `stop` hooks; `run` makes one call under the
[calling convention](Executable-tools#the-calling-convention). Any host that
speaks `tinytools` can attach its tools; the OpenHuman adapter does so for every
seat.

See the [OpenHuman crate README](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-openhuman/README.md)
and [standalone example](https://github.com/tinyhumansai/tinyhivemind/tree/main/examples/openhuman)
for the runner setup.
