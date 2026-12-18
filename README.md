# Hatbox Sheet Builder

Get the numbers you need in one clean sheet: businesses, prices, reviews, search volumes, social stats. No copy-paste, no formulas.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/sheets
```

Type it with the slash: `setup tryhatbox sheets` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/sheets`.
It asks for your email, connects Sheet Builder and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/sheets](https://tryhatbox.com/sheets).
Claude Code plugin: `/plugin marketplace add tryhatbox/sheets`, then `/plugin install hatbox-sheets@hatbox-sheets`, then say
`set up hatbox sheet builder`.

## What you can ask

- "Make me a sheet of the 10 best-reviewed coffee shops in Chicago with rating, reviews, phone and website, as a CSV I can open in Excel."
- "Put every roofer in Tampa in a sheet and show me who has no website."
- "Make a table of how many people search each month for 10 kinds of standing desks, with the ad cost per click."

## How it works

Sheet Builder is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:sheets:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/sheets) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
