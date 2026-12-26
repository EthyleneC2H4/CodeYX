<div align="center">

# CodeYX

**在终端中使用的 Python 编程智能体。** 阅读仓库、规划改动，并由你决定哪些文件可以修改、哪些命令可以运行。

[快速开始](#快速开始) · [配置示例](config.example.yaml) · [使用指南](docs/guide.zh-CN.md) · [English](README.md) · [![CI](https://github.com/EthyleneC2H4/CodeYX/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/EthyleneC2H4/CodeYX/actions/workflows/test.yml)

</div>

## 先看一份计划

```text
❯ /plan 给 API 加上 JWT 认证
  ✻ 规划中… 阅读 routes.py、auth.py、tests/
  ── 计划已写入 .codeyx/plans/bold-spark-0825-1432.md
  ── [1] YOLO  [2] 手动执行  [3] 反馈
```

在这个示例中，可以先要求修订计划，或逐项审阅改动。[模式矩阵](codeyx/permissions/modes.py)定义默认决策，[权限检查器](codeyx/permissions/checker.py)还会处理特殊工具、计划文件、命令规则和路径限制。

[![在模式矩阵中，默认模式写入和执行前先询问，计划模式拒绝这两类操作。两者均可读文件。](docs/assets/permission-modes.svg)](codeyx/permissions/modes.py)

## 快速开始

准备 Python 3.11+ 和 [uv](https://docs.astral.sh/uv/)。查看命令行帮助无需配置模型。

```bash
git clone https://github.com/EthyleneC2H4/CodeYX.git
cd CodeYX
uv sync --frozen
uv run codeyx --help
mkdir -p .codeyx
test -e .codeyx/config.yaml || cp config.example.yaml .codeyx/config.yaml
```

示例默认从环境变量 `ANTHROPIC_API_KEY` 读取密钥。也可以在本地配置中改用其他提供商与模型。调用在线模型可能产生费用。

```bash
uv run codeyx --mode plan -p "找出程序入口，说明测试目录是如何组织的"
```

## 跟踪一次工具调用

| 环节 | 实现 |
| --- | --- |
| 读取用户与项目设置 | [配置](codeyx/config.py) · [命令行入口](codeyx/__main__.py) |
| 选择并调度工具 | [智能体主循环](codeyx/agent.py) · [运行时](codeyx/runtime/) |
| 判断是否允许执行 | [权限](codeyx/permissions/) · [钩子](codeyx/hooks/) |
| 保留工作上下文 | [上下文](codeyx/context/) · [记忆](codeyx/memory/) |
| 协调并行任务 | [智能体定义](codeyx/agents/builtins/) · [团队](codeyx/teams/) · [工作树](codeyx/worktree/) |

运行 `uv run pytest tests -m "not integration"` 可执行包含权限和安全回归的本地测试。在线集成测试需要手动触发并配置凭据。

[命令、MCP 与团队配置](docs/guide.zh-CN.md) · [已知问题](docs/known-issues.md) · [更新记录](CHANGELOG.md) · [MIT](LICENSE)
