# Host integration

The host owns storage, model clients, application routes, authorization, and
the async executor. Implement only the ports used by the features you enable.
The session log is needed for live projection; the other ports cover selection,
queueing, approval, and digest generation. Integration crates add a router or
transport boundary. `tinyhivemind-mcp` can open a loopback listener when a
seat needs MCP; native tool integrations use `tinyhivemind-tools` in process.

## SessionLog

Required for live session projection, sharing, search, pins, and other log reads.

```rust
pub trait SessionLog: Send + Sync {
    fn read_before(&self, before: Option<Sequence>, limit: usize) -> SessionFuture<'_>;
}
```

Contract:

- return rows newest first;
- treat `before` as an exclusive sequence bound;
- honour `limit`;
- keep sequences unique.

The trait is object safe and returns a boxed future, so it picks no executor
for you. Violating the ordering, uniqueness, size, or cursor contract produces
a typed page-validation error rather than a plausible-looking history, which is
deliberate: a silently wrong transcript is worse than a failed turn.

See [Transcript projection](Transcript-projection).

## Selector

Optional. Needed only if some desk uses `ResponderMode::Auto`.

```rust
pub trait Selector: Send + Sync {
    fn select<'a>(&'a self, request: &'a SelectionRequest) -> SelectorFuture<'a>;
}
```

It receives a raw message, a canonical desk id, and a bounded candidate list.
No transcript, tools, or host handles cross the port. It returns a typed
`SelectionEvaluation` over those candidates. The runtime validates that
evaluation before choosing the primary responder.

An absent, failed, or invalid selector result falls back to the desk's
deterministic effective member.

See [Responder ladder](Responder-ladder).

## MentionTurnQueue

Optional. Needed only if you enable mention dispatch.

```rust
pub trait MentionTurnQueue: Send + Sync {
    fn enqueue_once(&self, request: MentionTurnRequest) -> MentionTurnFuture<'_>;
}
```

This queue is the [idempotency](https://en.wikipedia.org/wiki/Idempotence)
boundary for a mentioned child turn. Use one atomic transaction keyed by the
bound conversation plus
`request.key.trigger_sequence`. Inside it, re-read the stored committed agent
reply and verify its source, content, conversation and sequence; revalidate
live feature policy, authorization and target availability; then durably
enqueue at most one child turn. Return `Already` for a duplicate and `Refused`
for an expected live rejection. A rollback must leave neither an idempotency
record nor a child turn.

The library owns no journal and does not retry a failure or a refusal.

When you show a refusal to a person or hand it back to an agent, print it with
`{}` rather than writing your own wording. Every refusal type carries a
`Display` impl, and the sentences are chosen so that reasons which would
otherwise let an agent probe the roster (such as an unresolved name or an
inactive target) come out in identical words while staying distinct under `{:?}`
for your logs. `{:?}` is the operator's record; `{}` is the agent's sentence.
See [ADR 0009](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0009-a-refusal-renders-what-the-caller-already-holds.md).

## ReferralQueue

Optional, and needed only if you enable [cross-desk referral](Cross-desk-referral).

```rust
pub trait ReferralQueue: Send + Sync {
    fn enqueue_once(&self, referral: Referral) -> ReferralFuture<'_>;
}
```

Everything `MentionTurnQueue` requires, plus one thing that follows from the
only difference: **the child turn may run on a different conversation from the
one that triggered it.** A `Referral` therefore names `from`, where the
trigger was committed, and `to`, where the child turn runs. The idempotency
key is `referral.from` plus `referral.key.trigger_sequence`.

Revalidate authorization and target availability **on both conversations**. A
crossing referral writes into a channel its author is not a member of, so a
transaction that authorizes only the source desk has authorized nothing.

One more obligation is yours and has no equivalent in the other ports: when you
run a child turn that carried a `ReferralOrigin`, pass that origin back in the
next `ReferralInput`, or the answer has no way home. The library does not
remember it.

## ApprovalGate and Digester

`ApprovalGate::ask_once` handles a human approval request under a durable
deduplication key. The pure `approve` fold first returns Allow, Deny, or Ask.
Only Ask reaches the gate. The host revalidates the committed request and
policy before creating at most one prompt; the runtime validates any returned
grant or refusal against the offered scope.

`Digester::digest` receives bounded desk-visible rows and the prior account
being superseded. The host runs the model and persists the accepted
`ChannelDigest` as host state. A digest never replaces source rows in the
session log. See [Recall](Recall) for search and pins, and the
[digest module](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind/src/digest)
for the planning and acceptance steps.

`tinyhivemind-embed` also expects a semantic `Router`, and
`tinyhivemind-typesafe` expects `SystemOneTransport`. These belong to the
optional routing path described in [Integration crates](Integration-crates).

## What you own that the library will not do for you

**Prompting.** The trace grammar is a parser, not a teacher. Live runs showed
that models split a topic across two names, restate their own last line,
`!commit` during deliberation, and drop the `#` sigil. Every one of those is
fixed in the prompt, and each fix is a host obligation. See
[Trace grammar](Trace-grammar) for the four and what to do about them, and the
[taxonomy of multi-agent failures](https://arxiv.org/abs/2503.13657) for how
ordinary they are.

Two more, from the federated live runs, if you enable referral. **A move that is
not in the list of moves is not offered:** two runs and fifty turns produced
zero cross-channel messages while `@#deskid` was explained *above* the marker
list rather than placed *in* it. And **an answering turn needs the answerer's
own private facts**: without them the only thing a desk can send across a
channel is its opinion, and in one run a desk exported its wrong hypothesis to
the one desk that had been reasoning correctly.

One more, from the delegation live rooms, if you enable the directory or
`!defer`. **A move in the list is not necessarily a move your agents will
make:** `!defer #topic` appeared in the move list of 240 live turns and was used
on none of them, so a room's expert seat argues about topics it holds nothing on
rather than standing aside. Nothing in the library can make abstention
attractive; if you need it, your prompt has to buy it. The same rooms never
awarded a turn on `BidReason::Knows`, because a member that has grounded a
contested topic has also taken a position on it.

**Committing state.** `EpisodeState` and `SharingState` are returned, never
applied. Commit after the turn is durably appended, so a crash leaves the
watermark behind rather than ahead.

**Policy.** Hop limits, quorum thresholds, turn budgets, and whether mention
dispatch is on at all are yours. The library ships conservative defaults and
adds no hidden ceiling of its own.

**Breadth, where depth is not enough.** `max_hops` bounds how *deep* a referral
chain goes. Nothing bounds how many channels one desk may ask, because only you
know what a question costs you. The benchmark's host caps it at one question per
peer desk, and that cap is the host's, not the library's.

**Timing, when a room can decide before an answer lands.** A desk whose members
share a blind spot reaches quorum inside its own blind opening round, so a
cross-channel answer arriving after that is information the desk has already
voted past. Whether your agents ask before or after backing something is the
single largest effect the federated benchmark measured, and it is entirely
yours. See [Cross-desk referral](Cross-desk-referral#timing-is-load-bearing).

## A turn, end to end

1. A message lands. You journal it.
2. `resolve` reads its mentions against the current roster and desk set.
3. `responder_plan` returns a decision, or a selector request with a
deterministic fallback.
4. If it returned a request, call your `Selector` once and run the output
through `accept_selection`.
5. `prepare_delta` tells you what the chosen agent has not yet seen, or asks
for a full re-initialization with a named reason.
6. The agent takes its turn. You append the reply.
7. Commit the sharing state.
8. If mention dispatch is enabled, `dispatch_mention` decides whether that
reply may enqueue exactly one more turn, and calls your queue at most once.

For a deliberating room, `step` returns a bounded round. Schedule its
authorized turns, append every reply, and then commit the single
`next_state`. Each turn's projection excludes peers writing in that same
round. See [Hive episodes](Hive-episodes).

For a completion episode, bind the desk with `tinyhivemind-driver::BoundHive`,
then run `tinyhivemind-openhuman::run_episode` over a runner and your `Journal`,
or step the driver's `Conductor` yourself. The host appends each proposed row
and reports its sequence. Save `ConductorState` with your application state if
the episode must resume after a restart. [Integration crates](Integration-crates)
explains the driver, tool record, and runner choices.

## Pointer bumps are the release

Every crate is `publish = false`. You pin the repository as a submodule and
take the crates as path dependencies, so the pinned commit is the version.

Work lands here first, then the pointer bump lands in your repository. A
submodule cannot point at an unmerged commit, which is what makes the
dependency direction self-enforcing.
