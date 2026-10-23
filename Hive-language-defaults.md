# Hive language defaults

A [hive package](Hive-language) spells out only what has no safe default.
Leaving any other field out is the same as writing its default, and a parsed
package always serializes in full, so a stored package is complete whichever
way it was written. The gallery writes every field out; a new package need
not.

| Where | Required | Default for anything omitted |
| --- | --- | --- |
| `hive.json` | `$schema`, `version`, `id`, `name`, `seats` | lists `[]`; `policies` and `coordinator` their defaults |
| seat | `id`, `role`, `prompt`, `template` | `label` = `id`; `config` `{}`; `model`, `profile`, `agent_id`, `permissions` `null`; `limits` unset; `tools`, `mcp`, `skills`, `toolpacks`, `hooks`, `context` empty |
| desk | `id`, `name`, `members` | `description` `null`; `responder_mode` `lead` |
| goal | `id`, `description` | `acceptance`, `subgoals` `[]` |
| `policies` | nothing | `Policies::default()`, block by block and field by field |
| `coordinator` | nothing | `round_width` 1; conduct walls 6 and 60; `broadcast_budget` and retention `null` |
| `runtime` | nothing | `concurrency` 4; `session_store` `memory`; `memory_engine` `disabled`; `autonomy` `supervised`; `sandbox` `none`; `include_user_skills` and `start_scheduler` `false`; `deployment_id`, `workspace`, `max_agents`, `provider`, `model`, `permissions` `null`; `toolpacks` `[]`; `limits` unset |
| `providers[]` | `id` | `kind` `inherit`; `endpoint`, `credential` `null` |
| `models[]` | `id`, `name` | `provider`, `temperature`, `max_tokens` `null`; `limits` unset |
| `mcp[]` | `id`, `endpoint` | `transport` `stdio`; `args`, `env`, `headers`, `deny_tools` empty; `tools` `null` (every tool) |
| `skills[]` | `id` | nothing else |
| `tools[]` | `id`, `description`, `command` | `args` `{"type":"object"}`; `argv` `[]`; `stdin` `json`; `output` `text`; `timeout_ms` 60000; `env` `{}`; `side_effects` `write`; `cwd` `workspace` |
| `toolpacks[]` | `id` | `description` empty; `tools`, `mcp`, `skills` `[]`; `groups` `{}` |
| `permissions[]` | `id` | `access` `supervised`; `sandbox` `none`; `allow_tools`, `send_destinations`, `send_operations` `null`; `deny_tools` `[]`; `tool_rules` `null` |
| `profiles[]` | `id` | every seat integration field as for a seat; `subagents` `[]`; `bare_prompt` `false`; `definition_base` `null` |
| `hooks[]` | `id`, `run` | `event` `pre_tool_use`; `matcher` `null` (every tool); `fail_closed` `false`; `timeout_ms` `null` (the tool's) |
| `session` | nothing | every field `null`, so the harness default applies |
| `jev` | nothing | `ranker` `jev`; `route` `auto`; `top_k` 3; `base_url` `null` |
| `features` | nothing | `{}`; each of `mcp`, `skills`, `script_tools`, `hooks` is on unless `false` |
| `workflows[]` | `id`, `schedule`, `target`, `prompt` | `enabled` `true`; `retries` 0; `single_flight` `true` |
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

A package without any integration section lowers exactly as before. The
sections and what they mean are in [Integrations](Integrations); the executable
tool fields are in [Executable tools](Executable-tools). A secret is never a
default: a `credential`, an MCP `env` or `headers` value and a tool's `env`
value must be a reference, `{"env": "NAME"}` or `{"store": "key"}`.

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
