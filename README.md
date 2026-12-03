# MCP Help

A plugin with one skill, [Efficient Tool Use](plugins/mcp-help/skills/efficient-tool-use/SKILL.md), that makes agents use MCP servers and connectors efficiently: Code Mode when supported, direct calls for simple tasks, compact context, no loss of accuracy.

Works with ChatGPT, Codex, Claude, Antigravity and Gemini CLI.

## Install

### ChatGPT (workspace admin)

Admin console → **Plugins → Add → Import marketplace**:

| Field | Value |
| --- | --- |
| Source | `https://github.com/Otna993/mcp-help` |
| Path | *(empty)* |
| Branch | `main` |

Before importing, connect your GitHub account in ChatGPT (**Plugins → GitHub → ⋯ → Manage**). Then set the installation policy of **MCP Help** in the workspace.

### Codex

```sh
codex plugin marketplace add Otna993/mcp-help --ref main
codex plugin add mcp-help@mcp-help
```

### Claude

In **Customize → Plugins**, add the marketplace `Otna993/mcp-help`. In Claude Code:

```sh
claude plugin marketplace add Otna993/mcp-help
claude plugin install mcp-help@mcp-help
```

### Antigravity

From a clone: `agy plugin install ./plugins/mcp-help`

### Gemini CLI

```sh
gemini skills install https://github.com/Otna993/mcp-help.git --path plugins/mcp-help/skills/efficient-tool-use
```

## Repository layout

```text
.agents/plugins/marketplace.json     ChatGPT and Codex marketplace
.claude-plugin/marketplace.json      Claude marketplace
plugins/mcp-help/
├── plugin.json                      Portable manifest (ChatGPT, Codex)
├── .claude-plugin/plugin.json       Claude manifest
├── .antigravity-plugin/plugin.json  Antigravity manifest
└── skills/efficient-tool-use/SKILL.md    The skill
```

Keep `version` identical in every manifest when releasing.

## License

[MIT](LICENSE)
