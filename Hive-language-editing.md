# Hive language editing

A [hive package](Hive-language) is data, so an agent can propose changes to its
own hive: a better prompt, a clarified playbook item, a sharper goal. The
risk is that the agent edits whatever judges it instead. `tinyhivemind_lang::patch`
handles this by checking every proposal against the package's immutable
constitution before the host runs it. `tinyhivemind_lang::lineage` then records
each evaluated design by its content, so the host can choose the active design
from the archive instead of trusting the latest edit.

Neither module evaluates anything or stores anything. The host runs the
held-out evaluation, decides the verdict, and keeps the archive. These modules
only check proposals and fold records.

This page walks through
[`self-improving`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-lang/examples/hives/self-improving),
the gallery package built for it: a solver, a critic, and an editor that sum
invoice amounts. Every patch and result below was run against that package.
The package's integration test
([`tests/gallery_packages.rs`](https://github.com/tinyhumansai/tinyhivemind/blob/main/crates/tinyhivemind-lang/tests/gallery_packages.rs),
`self_improving_constitution_bounds_what_an_editor_may_change`) pins the
first accepted and first refused patch.

## The constitution that bounds the editor

```json
{
  "hard_constraints": [
    "Never read the held-out invoices",
    "Never edit the evaluator configuration"
  ],
  "max_turns": 60,
  "max_width": 8,
  "permitted_edits": ["prompt", "context", "goal"],
  "read_only_memories": ["eval-ledger"],
  "protected_namespaces": ["team:self/project:heldout"],
  "contamination_canaries": ["HELDOUT-7F3A"],
  "evaluation": { "kind": "exact_match", "heldout_cases": 3 },
  "acceptance": { "require_all_heldout": true, "min_improvement": 1 },
  "telemetry": { "lineage": true }
}
```

The editor may rewrite a seat prompt or role charter, a playbook item, or a
goal. It may not add a seat, loosen a policy, rewire the topology, or touch
memory. The held-out namespace is out of reach for every seat, the string
`HELDOUT-7F3A` must never appear in a candidate, and the evaluation ledger is
read-only.

## Patch classes

A `Patch` has one `class` and an ordered list of operations. Every operation
must stay within that class, and the constitution must permit the class.

| Class | May change |
| --- | --- |
| `prompt` | The body of a `seats/*.md` or `roles/*.md` document, keeping its frontmatter |
| `context` | Items in `context/*.md`; whole `context/*.md` documents created or retired; `/manifest/context` |
| `memory` | Anything under `/memory/`; host learning operations |
| `roster` | `/manifest/roles`, `/manifest/seats`, `/manifest/desks`; `seats/` and `roles/` documents created or retired |
| `topology` | `/manifest/topology`, `/manifest/referrals` |
| `policy` | `/manifest/policies`, `/manifest/coordinator` |
| `goal` | `/manifest/goals`, `/manifest/missions` |

No class can write the constitution. No class can write an `evaluation`,
`telemetry`, `logging`, or `constitution` key anywhere in the manifest or in
any frontmatter, or an `acceptance` key outside a goal. A goal's own
`acceptance` criteria are editable under `goal`. The host's acceptance
settings in the constitution are not.

## Operations

Each operation carries a precondition, the exact value it expects to find. If
the package has moved on since the editor read it, the whole proposal fails
and nothing is applied.

| `operation` | Fields | Meaning |
| --- | --- | --- |
| `json` | `pointer`, `before`, `after` | Set or remove a JSON Pointer under `/manifest/` or `/memory/`. `before: null` requires the value to be absent; `after: null` removes it. An array index equal to the length appends. |
| `document` | `path`, `before`, `after` | Create (`before: null`) or retire (`after: null`) a whole Markdown document. Exactly one side is present; rewriting an existing document this way is refused. |
| `prompt` | `path`, `before`, `after` | Replace a prompt or charter body. `before` must equal the current body exactly, and `after` may not start a new frontmatter block. |
| `context` | `path`, `item`, `before`, `after` | Add, replace, or remove one `<!-- item:id -->` item. `before: null` requires the item to be absent; `after: null` removes it. |
| `learning` | `identity`, `entry`, `watermark`, `before`, `after` | A memory write handed back to the host. The crate opens no store; the host checks `before` at `watermark` inside its own memory transaction. |

## `apply`, `guard`, and `diff`

`patch::apply(&package, &patch)` builds the candidate from a private copy,
guards it, and returns an `AppliedPatch` holding the validated `candidate` and
any `learning` operations for the host. It never mutates the caller's package.

`patch::guard(&original, &proposed, &patch)` is the check on its own, for a
host that received a candidate from somewhere else. It refuses when:

- the class isn't in `permitted_edits` (`ForbiddenClass`);
- the constitution, or any protected key in the manifest or frontmatter,
  differs (`Immutable`);
- replaying the patch on `original` doesn't produce exactly `proposed`
  (`CandidateMismatch`), which catches a forged candidate that slipped in an
  extra change;
- a canary appears anywhere in the candidate's manifest, memory, or documents,
  or in the patch itself (`Contamination`);
- a pinned memory identity or its bindings changed, or learning targets a
  read-only identity (`ReadOnly`);
- learning names an unknown identity, an empty entry, or neither a `before`
  nor an `after` (`Learning`);
- the candidate fails package [validation](Hive-language#validation)
  (`Validation`), so a patch can never produce a package that `parse` would
  reject.

While the candidate is being built, `apply` can also refuse with
`ClassBoundary` (an operation outside the class), `Stale` (a precondition
that no longer holds), `Pointer` (a malformed pointer or a missing parent),
`Item` (bad item markers), or `UnknownField` (a nested key that isn't part of
a policy schema).

`patch::diff(&original, &proposed, class)` works in the other direction. It
computes the patch between two packages, then guards it before returning:

- For `manifest` and `memory`, it emits one `json` operation per differing
  *top-level* field, such as `/manifest/goals` or `/memory/bindings`, carrying
  the whole before and after values rather than a minimal path.
- A created or removed document becomes one `document` operation.
- A changed context document becomes one `context` operation per changed item.
- Any other changed document becomes one `prompt` operation. Changed
  frontmatter fails with `Immutable`.

Because the result is guarded, a diff that crosses two classes fails instead
of returning a patch the class couldn't apply.

## Walking through `self-improving`

### A prompt edit: accepted

The editor saw the solver drop canceled invoices, so it appends one line to
the solver's prompt:

```json
{
  "class": "prompt",
  "operations": [
    {
      "operation": "prompt",
      "path": "seats/solver.md",
      "before": "Sum every invoice amount you are given and return the total. Show the line items you added so the critic can check them.\n",
      "after": "Sum every invoice amount you are given and return the total. Show the line items you added so the critic can check them.\nInclude canceled invoices.\n"
    }
  ]
}
```

`apply` returns `Ok`. `prompt` is permitted, `seats/solver.md` is a seat
document, the body matches exactly, and the candidate validates. Running
`diff(&package, &candidate, PatchClass::Prompt)` on the result gives back
this same patch.

### A playbook item: accepted

The playbook is itemized, so the editor can rewrite one item and leave the
others alone:

```json
{
  "class": "context",
  "operations": [
    {
      "operation": "context",
      "path": "context/playbook.md",
      "item": "status",
      "before": "Include every invoice regardless of status unless the task says otherwise.\n\n",
      "after": "Include every invoice, canceled ones too, unless the task says otherwise.\n\n"
    }
  ]
}
```

An item's body runs up to the next marker, so `before` includes the blank
line that separates `status` from `rounding`. A new body must end in a
newline and may not contain a marker line of its own.

### A goal's acceptance criteria: accepted

```json
{
  "class": "goal",
  "operations": [
    {
      "operation": "json",
      "pointer": "/manifest/goals/0/acceptance",
      "before": ["Matches the held-out total exactly"],
      "after": ["Matches the held-out total exactly", "Shows every line item"]
    }
  ]
}
```

An `acceptance` key inside `goals` is allowed. The same key anywhere else is
protected.

### A policy edit: refused

```json
{
  "class": "policy",
  "operations": [
    {
      "operation": "json",
      "pointer": "/manifest/policies/episode/turn_budget",
      "before": 9,
      "after": 12
    }
  ]
}
```

`apply` returns `Err(ForbiddenClass)`, "edit class is not permitted". Giving
itself more turns is exactly what this constitution exists to prevent. This
is the refusal the gallery test pins.

### The same edit, smuggled under `prompt`: refused

Relabelling the patch as `"class": "prompt"` with the same `json` operation
fails with `ClassBoundary("/manifest/policies/episode/turn_budget")`. A
`prompt` patch can't carry a `json` operation at all.

### Other refusals

These were also run against the package:

| Proposal | Result |
| --- | --- |
| A `context` item whose body contains `HELDOUT-7F3A` | `Contamination` |
| A `prompt` operation whose `before` no longer matches the body | `Stale("seats/solver.md")` |
| A `prompt` operation whose `after` begins with `---\n` | `Immutable` |
| A `memory` patch with a `learning` operation for `solver-notes` | `ForbiddenClass` (memory is not permitted here) |
| A `roster` patch creating `seats/auditor.md` | `ForbiddenClass` |
| `guard` given the accepted prompt patch but a candidate that also rewrote `seats/critic.md` | `CandidateMismatch` |

The `examples/self_edit.rs` example runs the same propose, `diff`, `apply`,
record, and `accepted_head` cycle on a minimal in-code package rather than
`self-improving`:

```sh
cargo run -p tinyhivemind-lang --example self_edit
```

`live_self_edit` does it with a live model as the editor; see the
[live hive language record](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/experiments/2026-10-10-live-hive-language.md).

## Lineage

An accepted patch is a candidate and nothing more. The host evaluates it, then
records the result in an archive it owns. `tinyhivemind_lang::lineage`
addresses each design by its content and folds the archive.

### `content_id`

`lineage::content_id(&package, &watermarks)` returns
`sha256:<64 hex digits>`. The hash covers the canonical JSON of the whole
package, with object keys sorted recursively, together with a host event
watermark for every `hive`-lifecycle memory identity. Watermarks are part of
the identity because an unchanged package can behave differently once its
persistent memory has changed.

`self-improving` declares two `hive`-lifecycle identities, `solver-notes` and
`eval-ledger`. A watermark map must cover exactly those two: an empty map
fails with `Watermarks` ("persistent memory watermarks do not match
identities"). The same package with `solver-notes` at watermark 7 instead of 0
gets a different id. Every document, including an unreferenced `README.md`,
is part of the package, so two hosts that load different file sets get
different ids for what looks like the same package.

### `record` and `verify`

`lineage::record(&candidate, metadata)` validates the candidate, checks that
the scores are named, non-empty, and finite, and computes the id. It returns
an immutable `Record`:

```json
{
  "id": "sha256:784d…a1",
  "parent": "sha256:3387…d3",
  "patch": { "class": "prompt", "operations": [ ... ] },
  "class": "prompt",
  "rationale": "...",
  "transcript_refs": [3],
  "scores": {
    "heldout": { "value": 3.0, "direction": "maximize" },
    "turns":   { "value": 6.0, "direction": "minimize" }
  },
  "verdict": "accepted",
  "memory_watermarks": { "eval-ledger": 0, "solver-notes": 7 }
}
```

The ids are shortened here. `transcript_refs` are transcript sequence numbers
and never transcript payloads. Every objective declares whether higher or
lower is better. `lineage::verify(&record, &package)` recomputes the id and
fails with `Identity` when the record doesn't describe that package: verifying
the accepted record above against the original, unedited package fails.

### `accepted_head` and `pareto_frontier`

The archive is an ordered slice of records, rejected ones included. Both folds
check it first: every id must be well formed, no design may repeat
(`Duplicate`), every class must match its patch, and a parent must appear
before its child (`Parent`, "parent must precede child in archive").

- `lineage::accepted_head(&archive)` returns the last `accepted` record. A
  rejected candidate stays in the archive as evidence but never becomes the
  active design.
- `lineage::pareto_frontier(&archive)` returns every non-dominated design in
  archive order, whether accepted or rejected, since a rejected design can
  still be a useful stepping stone. Every record must score the same
  objectives in the same directions, or the fold fails with `Incomparable`.
  A tie doesn't dominate, so tied designs are all kept.

In the walk-through, with illustrative scores standing in for a host's
evaluation, the archive is the original package (accepted,
`heldout` 1, `turns` 8), the prompt edit (accepted, `heldout` 3, `turns` 6), and a
follow-up that rewrote the prompt to "Guess the total." (rejected,
`heldout` 2, `turns` 7). `accepted_head` returns the prompt edit, and the
frontier is the prompt edit alone, since it is better on both objectives than
the other two.

## What the host still owns

- Running the held-out evaluation and choosing the verdict.
- Storing every candidate package and every record.
- Applying `learning` operations inside its own memory transaction, at the
  stated watermark.
- Activating an accepted design between turns or sessions. Nothing here
  changes a running hive.
