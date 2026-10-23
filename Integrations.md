# Integrations

A [hive package](Hive-language) says who is in a hive and how it deliberates.
Its integration sections say what the agents run with: the provider and model,
MCP servers, skills, tools, permissions, scheduled workflows. They live in
`hive.json`, are checked by `check` like any other field, and lower to settings
OpenHuman can run. A setting OpenHuman cannot honour is a located diagnostic,
never silently dropped. Every section is optional, so a package without them is
unchanged. The accepted behavior is in the
[integrations specification](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/specs/hive-language-integrations.md)
and [ADR 0034](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/adr/0034-the-hive-language-defines-the-deployment.md).
Defaults are in [Hive language defaults](Hive-language-defaults).

The [`integrations`](https://github.com/tinyhumansai/tinyhivemind/tree/main/crates/tinyhivemind-lang/examples/hives/integrations)
example uses every section; the snippets below are taken from it.

## Secrets are references

A `credential`, an MCP `env` value or `headers` value, and a tool's `env` value
is `{"env": "NAME"}` (an environment variable of the deploying process) or
`{"store": "key"}` (the host's secret store). A bare string is a decode error.

## The sections

**`runtime`**: the runtime every seat shares, and the defaults they inherit.

```json
"runtime": { "deployment_id": "release-desk", "concurrency": 2,
  "provider": "openrouter", "model": "careful", "toolpacks": ["repo"],
  "limits": { "timeout_ms": 120000, "budget_usd": 0.5 } }
```

Also `workspace`, `session_store` (`memory`, `sqlite`, `host`; `sqlite` needs a
`workspace`), `memory_engine`, `autonomy` (`read_only`, `supervised`,
`autonomous`), `sandbox`, `max_agents`, `include_user_skills`,
`start_scheduler` and `permissions`. `deployment_id` names agent homes; change
it to start fresh transcripts.

**`providers`** and **`models`**: a provider is `openai` (any compatible
endpoint), `openrouter`, `anthropic` or `inherit`; a model names a provider's
model.

```json
"providers": [{ "id": "openrouter", "kind": "openrouter",
  "credential": { "env": "OPENROUTER_API_KEY" } }],
"models": [{ "id": "fast", "name": "openai/gpt-5-mini", "limits": { "iterations": 8 } }]
```

**`mcp`**: servers a seat connects to. `transport` is `stdio` or `http` (SSE is
rejected, not dropped). `tools` allowlists; `deny_tools` removes.

```json
"mcp": [{ "id": "issues", "transport": "http",
  "endpoint": "https://mcp.example.com/issues",
  "headers": { "Authorization": { "env": "ISSUES_TOKEN" } },
  "tools": ["search_issues", "get_issue"] }]
```

**`skills`**: a bundle shipped in the package. `{"id": "release-notes"}`
requires `skills/release-notes/SKILL.md`. The adapter installs the bundles
from the package's `skills/` directory and each seat selects its own.

**`tools`**: executable tools, see [Executable tools](Executable-tools).

**`toolpacks`**: a named bundle of tools, MCP servers, skills and harness tool
group modes (`advertised`, `withheld`, `off`).

```json
"toolpacks": [{ "id": "repo", "tools": ["grep_repo", "word_count"],
  "mcp": ["issues"], "groups": { "web3": "off", "scheduling": "off" } }]
```

A seat gets an executable tool only through a toolpack. The adapter rejects an
unknown group id, and a mode more exposed than the runtime's.

**`permissions`**: named sets, each narrowing a seat.

```json
"permissions": [{ "id": "read_only", "access": "read_only",
  "sandbox": "read_only", "deny_tools": ["shell"] }]
```

Also `allow_tools`, `send_destinations`, `send_operations` and `tool_rules`. A
tool in both `allow_tools` and `deny_tools` is refused.

**`profiles`**: a reusable seat integration (`model`, `permissions`,
`toolpacks`, `tools`, `mcp`, `skills`, `hooks`, `context`, `limits`) plus
`subagents`, `bare_prompt` and `definition_base`.

```json
"profiles": [{ "id": "editor", "skills": ["release-notes"], "subagents": ["summariser"] }]
```

A profile named in another's `subagents` is *delegated*: it runs inside its
parent's agent, so it cannot set a model, MCP servers, skills, toolpacks, hooks,
subagents, a timeout or a budget.

**`hooks`**: an executable tool bound to an event.

```json
"hooks": [{ "id": "no_force_push", "event": "pre_tool_use",
  "matcher": "shell", "run": "guard_shell", "fail_closed": true }]
```

Events are `pre_tool_use`, `post_tool_use` and `stop`. A `stop` hook takes no
`matcher` and only observes.

**`session`**: `compact_context`, `max_history_messages`,
`tool_result_budget_bytes`, `max_tool_iterations`, `parallel_tools`,
`agents_md`. Unset fields keep the harness default.

```json
"session": { "compact_context": true, "max_history_messages": 80 }
```

**`jev`**: tool search. `ranker` is `jev`, `auto`, `bm25` or `compare`; `route`
is `auto`, `tinyhumans`, `typesafe` or `openrouter`; plus `base_url` and `top_k`.

```json
"jev": { "ranker": "auto", "route": "auto", "top_k": 5 }
```

**`features`**: boolean flags, names `[a-z0-9_]+`.

```json
"features": { "script_tools": true, "verbose_tools": false }
```

Four names switch an integration off for the whole hive when `false`: `mcp`,
`skills`, `script_tools` and `hooks`. Every flag also reaches each tool and hook
as `THM_FEATURE_<NAME>=1|0`, so a script can branch on it without a restart.

**`workflows`**: scheduled prompts, run when `start_scheduler` is set.

```json
"workflows": [{ "id": "nightly-digest", "schedule": "0 6 * * *",
  "target": { "hive": "integrations" }, "prompt": "Summarise what changed" }]
```

`target` is `{"seat": id}` or `{"hive": this hive's id}`; `schedule` has five
fields; `enabled` and `single_flight` default to true.

## Seats and profiles

A seat gains `profile`, `agent_id` (default `<deployment_id>-<seat id>`),
`toolpacks`, `hooks`, `permissions`, `limits` and `context` (extra
`context/*.md` composed into its prompt). Its `model`, `mcp` and `skills`
reference the sections by id.

## Precedence

Lowest first: `runtime` defaults, the seat's profile, the seat. `lower`
resolves it into each seat's `integration`:

- a scalar such as `model` takes the most specific value;
- lists (`toolpacks`, `mcp`, `skills`, `hooks`, `context`, `tools.deny`)
  concatenate without repeats; permission sets all apply, broadest first;
- `limits` merge field by field: seat, profile, the seat's model, runtime;
- `tools.allow` is the most specific non-empty list;
- a toolpack expands into its tools, MCP servers, skills and groups first.

## Several packages, one deployment

`HiveDeployment::from_packages` takes several packages onto one runtime, one
hive each. A seat id declared by more than one is one agent. Its prompt, model,
profile, MCP, skills, tools, hooks, toolpacks and limits must agree, or
deployment fails with `ConflictingSeat` naming the seat. `permissions` and
`context` may differ and act as that hive's narrowing overlay. `runtime`, and a
provider, model, MCP server, skill, tool or permission set declared under one id
in several packages, must be identical (`ConflictingDeclaration`). Permission
narrowing and MCP agreement are checked at deployment, since they need every
package at once.

## Editing

The sections, a seat's integration fields and the files under `tools/` and
`skills/` belong to one [edit class](Hive-language-editing#patch-classes),
`integration`. Leave it out of the constitution's `permitted_edits` and a
self-editing hive cannot widen what its agents can run or reach.

## What `check` reports

Blank or duplicate ids (`identity`); references to anything undeclared
(`reference`); a skill without `SKILL.md` or a `tools/` file missing from the
package (`missing_document`); zero concurrency, timeouts, `top_k`, or a bad
cron expression (`bound`); and unrunnable shapes such as `sqlite` sessions with
no workspace (`integration`). The `broken/integrations` example pins one of each:

```sh
cargo run -p tinyhivemind-lang --example hive_check -- \
  crates/tinyhivemind-lang/examples/broken/integrations
```
