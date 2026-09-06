# Mentions

An `@` in a message body is not routing on its own. It is a span of text that
resolves, against the current roster and desk set, to a typed target.

This page is the narrative. The complete grammar — every lexical rule, the
alias table, the resolution algorithm, a worked-examples table, and what is
deliberately left out — is in
[the grammar reference](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/specs/grammar-mentions.md).

## Targets

| target | what it names |
| --- | --- |
| `Agent { id }` | one agent roster member |
| `Person { id }` | one human participant |
| `Desk { id }` | the active members of one desk |
| `Everyone` | the addressed desk, or the full active roster in General |

Only `Agent` selects a responder. The grammar and its resolution live in
[`src/mention/`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-core/src/mention).
`direct_responder` walks the mentions in reading order and returns the first
non-quiet mention of an active agent. A person and an `@everyone` deliberately
cannot, which is where the no-fan-out rule is enforced at the level of a name.
A desk mention cannot either — the one exception is a
[referral](Cross-desk-referral), which narrows `@#platform` to a single member
of that desk before any turn starts, so it is still one message and one turn.

The consumers agree on reading order and differ on purpose about a bad first
candidate. `direct_responder` skips a mention of a retired agent and keeps
walking; `mention_dispatch` and the referral fold stop dead. A message must not
be craftable so that a dead first name hands the turn to the second one.

## Writing one

An `@` counts only where a mention could plausibly begin: at the start of the
body, or after whitespace or an opening bracket. That is what keeps an email
address out of the router. The name that follows runs until whitespace or
ordinary sentence punctuation, so `(@alice),` addresses `alice` and the
parenthesis and comma stay in the prose.

The name is matched case-insensitively against every alias the current
snapshots offer: an agent's id and display name, a person's label and a stable
ASCII slug of it, a desk's id and name, and the three words `everyone`,
`channel` and `here`. A name nobody answers to is plain text, and a name two
different targets answer to resolves to nothing at all. Ambiguity is a routing
hazard, so it fails closed rather than guessing.

`@#name` restricts the lookup to desks. It exists because a human or an agent
can be called `Platform` too, and explicit desk addressing should not be
shadowed by whoever happens to be in the room.

A resolved target always carries the record's canonical id, never the casing
somebody typed. That is what makes it safe for alias lookup to fold case while
`DeskSet::resolve_id` does not: `@#engineering` finds the desk whose id is
`Engineering`, and every lookup after that point — revalidation, member
expansion, a referral — is handed `Engineering`. Aligning one half with the
other would either collide two desks called `Ops` and `ops` or stop
`@#Engineering` addressing a desk it plainly names.

There is no `@this`. A mention names an agent, a person, a desk or everyone,
and nothing else; the phrase turns up in older prose as shorthand for *this
`@`-mention* rather than as a token any parser knows.

## Resolution

```rust
let mentions = resolve(body, supplied, &author, &roster, &desks);
```

`supplied` as `None` means extract from the body. `supplied` as `Some`,
including an empty vector, is authoritative: the host has already decided, and
resolution revalidates that decision against current snapshots rather than
re-parsing. A stale reference stays visible in the text but is made quiet, so
the reader still sees what the author wrote and the router does not act on a
member who left.

Anything structurally invalid fails closed to an empty result. A malformed
roster does not produce a partial routing decision.

Mentions inside code spans and fenced blocks are masked out. `MENTION_CAP` is
50, which bounds how many mentions in one message may remain pinging, for the
same reason the trace grammar has a cap: one message must not be able to grow
the fold without limit.

## Expansion

`mentioned_members` expands the targets into the active agent ids a turn needs
as context. It preserves mention order, then desk and roster order, keeps the
first appearance of each id, and excludes the responder itself.

This is what `@everyone` actually does. It produces a list that the responding
agent is told about in its context. It does not produce a turn per member, and
there is no code path in this library that would.

## Author sensitivity

`MentionAuthor` distinguishes who wrote the mention, because normalization
differs. An agent mentioning itself, and a human mentioning an agent, are not
the same routing event, and collapsing them is how a room starts talking to
itself.
