# Hive language defaults

A [hive package](Hive-language) spells out only what has no safe default.
Leaving any other field out is the same as writing its default, and a parsed
package always serializes in full, so a stored package is complete whichever
way it was written. The gallery writes every field out; a new package need
not.

| Where | Required | Default for anything omitted |
| --- | --- | --- |
| `hive.json` | `$schema`, `version`, `id`, `name`, `seats` | lists `[]`; `policies` and `coordinator` their defaults |
| seat | `id`, `role`, `prompt`, `template` | `label` = `id`; `config` `{}`; `model` `null`; `tools`, `mcp`, `skills` empty |
| desk | `id`, `name`, `members` | `description` `null`; `responder_mode` `lead` |
| goal | `id`, `description` | `acceptance`, `subgoals` `[]` |
| `policies` | nothing | `Policies::default()`, block by block and field by field |
| `coordinator` | nothing | `round_width` 1; conduct walls 6 and 60; `broadcast_budget` and retention `null` |
| `constitution.json` | nothing | `max_turns` 60; `max_width` 8; lists `[]`; opaque settings `null` |
| `memory.json` | `root` | `identities`, `bindings` `[]` |
| memory identity | `id`, `namespace`, `kind`, `lifecycle` | `read_only` `false`; `fork_parent` `null` |
| seat binding | `seat`, `identity`, `budget_chars` | `reads`, `recall_at`, `remember` `[]` |
| read reach | `at` | `inherit`, `descendants` `false` |

Defaults are validated like written values. The default policies sit inside
the default constitution's caps; a constitution below 60 turns or a width of
4 rejects the default conduct walls or division width until the manifest sets
them. An array written where an object belongs (`"tools": []`) is rejected
rather than read as the defaults.

A minimal package is the `hive.json` and `memory.json` below, a
`constitution.json` of `{}`, and the two Markdown documents they name:

```json
{
  "$schema": "https://tinyhumans.ai/schemas/hive/v1",
  "version": 1,
  "id": "mini",
  "name": "Mini",
  "roles": [{ "id": "solver", "charter": "roles/solver.md" }],
  "seats": [
    { "id": "solver", "role": "solver", "prompt": "seats/solver.md", "template": "default" }
  ],
  "desks": [{ "id": "room", "name": "Room", "members": ["solver"] }]
}
```

```json
{ "root": "team:mini" }
```

## How `policies` merges

`policies` is an overlay on `Policies::default()`. A JSON object merges into
the default key by key, recursively, and an array, scalar or `null` replaces
the default value outright. So `{"episode": {"turn_budget": 20}}` changes one
setting and keeps the rest of the episode policy, and an approval `"rules"`
list replaces the default rules rather than extending them.

The default is the sequential configuration: an episode `turn_budget` of 12
with `round_width` and `revealed_width` both 1, routing thresholds of 0 with
`round_width` 1 and `choice_option_limit` 8, approval disabled with a deny
default and no approver, asides, referral and exchange disabled, division
`round_width` 4, and conduct walls of 6 and 60. A package that runs several
seats at once should widen routing and `coordinator.round_width` itself; the
defaults run one turn at a time.

Core desks and policy values keep their complete wire form when a host
decodes them on their own. Only their place in `hive.json` is lenient.

The full specification is
[`docs/specs/hive-language.md`](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/specs/hive-language.md#optional-fields-and-defaults).
