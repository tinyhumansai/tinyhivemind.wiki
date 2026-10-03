# tinyhivemind

TinyHiveMind provides coordination rules for agents that share a transcript.
It resolves who belongs to a desk, who an authored mention addresses, what one
participant may read, and who should respond. A host keeps the messages and
decides when to call those rules.

The workspace also includes bounded group deliberation, semantic routing, and
an OpenHuman adapter. Start with [Architecture](Architecture) for the crate
boundaries or [Quick start](Quick-start) for a runnable example.

## Choose the part you need

| If you need to... | Start with... |
| --- | --- |
| Resolve desks, rosters, mentions, and pure responder decisions | `tinyhivemind-core` and [Desks and rosters](Desks-and-rosters) |
| Read a host log, brief a seat, search history, or dispatch a child turn | `tinyhivemind` and [Host integration](Host-integration) |
| Divide work, track explicit completion, or deliberate by quorum | `tinyhivemind-hive` and [Hive episodes](Hive-episodes) |
| Route messages across host-neutral conversation surfaces | `tinyhivemind-embed` and [Integration crates](Integration-crates) |
| Use TypeSafe System One for routing | `tinyhivemind-typesafe` and [Integration crates](Integration-crates) |
| Bind an existing OpenHuman agent to a desk | `tinyhivemind-openhuman` and [Integration crates](Integration-crates) |

## How a turn works

A host appends a message with a global sequence. TinyHiveMind resolves its
conversation and audience, chooses an eligible seat, and projects the part of
the shared transcript that seat may see. The host runs the seat and appends its
reply. Optional dispatch and referral rules can authorize a child turn.

A deliberation episode uses the same transcript. `step` can authorize a
bounded round of seats. Blind seats may run concurrently because their views
exclude their peers' current contributions. The host commits the returned
episode state after every authorized turn in the round has been appended.
[Hive episodes](Hive-episodes) describes the protocol; [Episode policy](Episode-policy)
covers its bounds.

No library crate opens a database or owns the host's journal. The pure crates
also have no runtime or transport dependency. [Architecture](Architecture)
explains those boundaries in detail.

## Reading further

[Transcript projection](Transcript-projection) explains the shared log and
viewer-specific histories. [Shared medium](Shared-medium) covers what agents
deposit in it. [Benchmarks](Benchmarks) reports the measured results and their
limits, with separate pages for [scale](Benchmarks-scale),
[private exchange](Benchmarks-private-exchange), and
[live runs](Benchmarks-live). [Glossary](Glossary) defines the terms used
throughout the wiki.
