# Executable tools

A tool an agent calls used to be Rust compiled into the harness. A hive package
can instead declare a tool as a program and an argument schema, in any language,
and the `tinyhivemind-exec` crate runs it. Edit a script and the next call runs
the edit: nothing is compiled, cached or restarted. Hooks use the same
convention, so a policy that refuses a call is a script too. The accepted
behavior is in the
[executable tools specification](https://github.com/tinyhumansai/tinyhivemind/blob/main/docs/specs/executable-tools.md).

## Declaring a tool

In `hive.json` under `tools`, with the script under `tools/`:

```json
{
  "id": "grep_repo",
  "description": "Search the repository for a pattern",
  "command": ["tools/grep_repo.sh"],
  "args": { "type": "object",
    "properties": { "pattern": { "type": "string" }, "path": { "type": "string" } },
    "required": ["pattern"] },
  "argv": ["{pattern}", "{path?}"],
  "stdin": "none",
  "timeout_ms": 20000,
  "side_effects": "read"
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `id`, `description`, `command` | required | The name the model calls (`[a-z0-9_]+`); what it is told; the program and fixed leading arguments |
| `args` | `{"type":"object"}` | JSON Schema of the call; must be a plain object schema |
| `argv` | `[]` | `"{name}"` is replaced by that argument, `"{name?}"` is dropped when absent; a placeholder must name a property of `args` |
| `stdin` | `json` | `json` writes the argument object to stdin; `none` closes it |
| `output` | `text` | `text` returns stdout; `json` requires stdout to parse |
| `timeout_ms` | 60000 | Wall clock; on expiry the process group is killed |
| `env` | `{}` | Extra environment, each value a [secret reference](Integrations#secrets-are-references) |
| `side_effects` | `write` | `read`, `write` or `network`; the permission gate classifies the call by it |
| `cwd` | `workspace` | The seat's workspace, or `package` for the package root |

Any `command` element starting with `tools/` is a package file: validation
requires it to exist, and the host resolves it against the package root, so
`["python3", "tools/word_count.py"]` works from any directory. A program that
is not one is found on `PATH`. A seat is given the tool through a
[toolpack](Integrations).

## The calling convention

1. The program and each fixed `tools/...` argument resolve against the package
   root; arguments substituted from `argv` are never rewritten.
2. It runs `command` then `argv`, placeholders substituted (a non-string
   argument as compact JSON).
3. The environment is cleared. It then holds `PATH`, `HOME`, `LANG`, the
   declared `env` resolved, and `THM_HIVE`, `THM_SEAT`, `THM_TOOL`,
   `THM_CALL_ID`, `THM_PACKAGE_ROOT` and `THM_FEATURE_<NAME>` per
   [feature flag](Integrations#the-sections).
4. With `stdin: json` the argument object is written to stdin and stdin closes.
5. Exit status 0: stdout is the result. Any other status fails the call with
   the exit code and the last 4 KiB of stderr, which the model reads as an error
   result. A timeout fails the call and kills the whole process group.
6. Stdout past 1 MiB is truncated and the result says so.

A Python tool, reading its arguments from stdin and printing JSON:

```python
import json, sys
text = json.load(sys.stdin)["text"]
json.dump({"words": len(text.split())}, sys.stdout)
```

The crate has no sandbox of its own: a program runs under the seat's OpenHuman
sandbox and permission layers, and `side_effects` feeds that gate.

## Hooks

A hook binds a declared tool to an event; it is called with the event as its
argument object.

| Event | Argument object | Stdout |
| --- | --- | --- |
| `pre_tool_use` | `{event, tool, arguments, seat, hive}` | `{"permission": "deny", "message": "..."}` refuses the call; the model sees the message |
| `post_tool_use` | `{event, tool, arguments, result, seat, hive}` | ignored |
| `stop` | `{event, reply, seat, hive}` | ignored by the adapter |

Hooks of an event run in declaration order and `pre_tool_use` stops at the first
refusal. `matcher` limits a tool event to tool names matching it (`*`
wildcards). A failing hook is ignored unless `fail_closed` is true, in which case
a failing `pre_tool_use` hook refuses the call. A hook's `timeout_ms` replaces
its tool's.

A `stop` hook observes the finished reply and cannot start another turn: a turn
is authorized by the coordinator's round, bounded by `round_width`, and a hook
that could inject one would bypass that bound. A script that wants follow-up
work sends it as a message, as any client does.

## Fast iteration

`run_package` calls a tool exactly as a seat's turn would, `pre_tool_use` hooks
first, with no model and no harness:

```sh
P=crates/tinyhivemind-lang/examples/hives/integrations
cargo run -p tinyhivemind-openhuman --example run_package -- $P
cargo run -p tinyhivemind-openhuman --example run_package -- $P --seat scout \
  --call word_count --args '{"text":"one two three"}'
cargo run -p tinyhivemind-lang --example hive_check -- $P
```

The first line summarises what each seat runs with; the second calls the tool;
the third checks the package. Edit `tools/word_count.py` and repeat the call; no
rebuild is involved. Editing a *declaration* in `hive.json` takes effect on the
next deployment, a fast restart because nothing compiles. `--live "message"`
deploys the package and sends it one message.
