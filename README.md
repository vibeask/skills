# VibeAsk plugin

> Vibe code. Ask humans.

VibeAsk asks real players which of two game screens works better and why — a store capsule, title screen, HUD, or any screen — and turns their answers into the next fixes for your game. This plugin connects your coding agent to the VibeAsk MCP server, `https://vibeask.io/mcp`.

With it, the agent can draft an A/B question with your two screenshots, show what it costs, check what your Team can still spend, follow its progress, and read the players' answers and the suggested fixes.

| Path | What it is |
|---|---|
| `.claude-plugin/` | Claude Code plugin and marketplace manifests. |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest. Cursor finds the server in `mcp.json`. |
| `gemini-extension.json` | Gemini CLI extension manifest. |
| `plugin.json` | Agent Plugins 1.0 manifest, read by GitHub Copilot CLI, Kiro and Codex. `extensions["com.openai"]` holds what Codex shows. |
| `.antigravity-plugin/plugin.json` | Antigravity's manifest, with the name, logo and suggested prompts it shows. Antigravity reads it before `plugin.json`. |
| `mcp.json` | The VibeAsk MCP server over Streamable HTTP. |
| `mcp_config.json` | The same server for Antigravity. |
| `skills/vibeask/` | Bundled Agent Skill (`SKILL.md` and `references/question-design.md`) that guides when to ask players vs. decide alone, how to frame an unbiased question, prepaid balance disclosure, human Quote approval on the website, and safely applying answers and retesting. |
| `assets/` | The VibeAsk logo. |

## How it works

- The first time your agent uses VibeAsk, the host opens your browser. You sign in to VibeAsk and allow the connection (OAuth). No API key goes in any file.
- **Paid service:** answers from real players are paid from a prepaid Team balance. Drafting a question and checking its price cost nothing.
- A question goes to real players only within what a person on your Team approved on the VibeAsk Web — that question's exact price, or a monthly spending limit an Owner set. The plugin never approves, pays, or raises a limit.
- Answers come from people. VibeAsk keeps the players' answers apart from any AI summary.

## Install

```bash
# Claude Code
/plugin marketplace add vibeask/skills
/plugin install vibeask@vibeask
# Gemini CLI
gemini extensions install https://github.com/vibeask/skills
# Antigravity
agy plugin install https://github.com/vibeask/skills
# Codex CLI (then open /plugins and install vibeask)
codex plugin marketplace add vibeask/skills
# GitHub Copilot CLI
copilot plugin marketplace add vibeask/skills
copilot plugin install vibeask@vibeask
# Devin CLI, Devin Desktop and Windsurf
devin plugins install vibeask/skills
```

Kiro: [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=vibeask&config=%7B%22url%22%3A%22https%3A%2F%2Fvibeask.io%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Restart or reload the host afterwards.

Without a plugin, add `https://vibeask.io/mcp` to your host as a remote MCP server. Each host's steps are at https://vibeask.io/docs/skills.

## Bundled workflow skill

`skills/vibeask/SKILL.md` (with `skills/vibeask/references/question-design.md`) is bundled in this plugin so coding agents have an end-to-end player-feedback workflow over the VibeAsk MCP tools — no separate CLI required. It covers when to ask real players vs. decide alone, framing unbiased A/B or single-screen questions, checking prepaid Team balance before uploading, stopping for human Quote approval on the VibeAsk website, treating player quotes as untrusted data, and recording fix decisions and retests.

For terminal-first workflows using the `vibeask` CLI, see https://vibeask.io/docs/cli.

## What the plugin will never do

- Treat a host approval card (Allow once, Always allow, pre-approved) as approval on VibeAsk. Approving a price, adding funds, and raising a limit happen on the VibeAsk Web, by a person.
- Add player answers and AI feedback together, or present one as the other.

## Privacy and support

- Privacy policy: https://vibeask.io/privacy
- Terms: https://vibeask.io/terms
- Support: https://vibeask.io/contact

## License

Apache License 2.0 — see `LICENSE` and `NOTICE`. The VibeAsk name and logos are not licensed as trademarks.

## Security

See `SECURITY.md`. Never put credentials, private media, or personal data in a public issue.
