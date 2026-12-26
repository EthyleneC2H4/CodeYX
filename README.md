<div align="center">

# CodeYX

**A Python coding agent for the terminal.** Inspect a repository, plan a patch and decide which edits and commands to allow.

[Get started](#get-started) · [Configuration](config.example.yaml) · [Guide](docs/guide.md) · [简体中文](README.zh-CN.md) · [![CI](https://github.com/EthyleneC2H4/CodeYX/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/EthyleneC2H4/CodeYX/actions/workflows/test.yml)

</div>

## Plan a change

```text
❯ /plan Add JWT auth to the API
  ✻ Planning… reads routes.py, auth.py, tests/
  ── Plan written to .codeyx/plans/bold-spark-0825-1432.md
  ── [1] YOLO  [2] Manual  [3] Feedback
```

In this example, you can ask for a revision or review the patch before execution. The [mode matrix](codeyx/permissions/modes.py) sets defaults. The [permission checker](codeyx/permissions/checker.py) also considers special tools, plan files, command rules and paths.

[![By default the agent asks before editing source or running a command. Plan mode denies those actions at the mode-matrix stage.](docs/assets/permission-modes.svg)](codeyx/permissions/modes.py)

## Get started

Install Python 3.11+ and [uv](https://docs.astral.sh/uv/). The help command works without a model key.

```bash
git clone https://github.com/EthyleneC2H4/CodeYX.git
cd CodeYX
uv sync --frozen
uv run codeyx --help
mkdir -p .codeyx
test -e .codeyx/config.yaml || cp config.example.yaml .codeyx/config.yaml
```

The example reads `ANTHROPIC_API_KEY` from your environment. Set that variable or select another provider and model in the local configuration. A live session may incur provider charges.

```bash
uv run codeyx --mode plan -p "Find the entry point and describe the test layout"
```

## Follow a tool call

| Stage | Implementation |
| --- | --- |
| Load user and project settings | [Configuration](codeyx/config.py) · [CLI](codeyx/__main__.py) |
| Choose and schedule tools | [Agent loop](codeyx/agent.py) · [Runtime](codeyx/runtime/) |
| Evaluate an action | [Permissions](codeyx/permissions/) · [Hooks](codeyx/hooks/) |
| Retain working context | [Context](codeyx/context/) · [Memory](codeyx/memory/) |
| Coordinate parallel work | [Agent definitions](codeyx/agents/builtins/) · [Teams](codeyx/teams/) · [Worktrees](codeyx/worktree/) |

Run `uv run pytest tests -m "not integration"` for local checks, including security and permission tests. Live integration tests require a manual workflow run and configured credentials.

[Commands, MCP and team setup](docs/guide.md) · [Known issues](docs/known-issues.md) · [Changelog](CHANGELOG.md) · [MIT](LICENSE)
