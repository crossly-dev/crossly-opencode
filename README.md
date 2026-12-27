<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>

<h1 align="center">Crossly for OpenCode</h1>

<p align="center">Run your Crossly store from OpenCode: the hosted Crossly MCP server (OAuth), five skills and three commands for crossposting, sales reports, offers and stock fixes.</p>

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/official-integration.svg" alt="official integration" height="28"></a><br>
  <a href="https://github.com/crossly-dev/crossly-opencode/actions/workflows/validate.yml"><img src="https://github.com/crossly-dev/crossly-opencode/actions/workflows/validate.yml/badge.svg" alt="validate" height="20"></a> <a href="https://github.com/crossly-dev/crossly-opencode/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-opencode" alt="License" height="20"></a>
</p>

<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/mcp-agent">Guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

Run your [Crossly](https://crossly.net) store from [OpenCode](https://opencode.ai): crosspost listings to eBay,
Poshmark, Mercari, Depop, Etsy and 40+ other marketplaces, get a daily sales report, answer buyer offers and fix
stock problems. This repo is a ready-made OpenCode setup: Crossly's hosted MCP server, five skills, three commands
and a short rules file.

## Quick start

**Into one project:** copy `opencode.json` (or merge its `mcp` and `instructions` keys into yours) and the
`.opencode/` folder into the project root.

```bash
npx degit crossly-dev/crossly-opencode my-store   # or: git clone https://github.com/crossly-dev/crossly-opencode
```

**For every project:** merge the `mcp.servers.crossly` entry into `~/.config/opencode/opencode.json`, copy
`.opencode/skills/*` to `~/.config/opencode/skills/` and `.opencode/commands/crossly/` to
`~/.config/opencode/commands/crossly/`. The skills alone also install with the skills CLI:

```bash
npx skills add crossly-dev/crossly-skills -a opencode -s crossly-setup -s crossly-crosspost-listing -s crossly-daily-sales-report -s crossly-handle-offers -s crossly-stock-fix
```

**Sign in:** run `opencode mcp auth crossly` (or `/mcps` in OpenCode and pick **crossly**). Your browser opens the
Crossly sign-in; approve the permissions. There is no API key to copy. Then try `/crossly/today` or
"Crosspost my newest 5 items to Mercari".

You need a Crossly account ([free sign-up](https://crossly.net/register)). Revoke access any time in Crossly under
Settings → API & developers → Connected apps.

### Older OpenCode versions

Releases before the `mcp.servers` config key use the server name directly under `mcp`:

```json
{ "mcp": { "crossly": { "type": "remote", "url": "https://crossly.net/mcp" } } }
```

### Token instead of OAuth

With a personal access token ([create one](https://crossly.net/settings/api/tokens/new)), send it as a header:

```json
{
  "mcp": {
    "servers": {
      "crossly": {
        "type": "remote",
        "url": "https://crossly.net/mcp",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:CROSSLY_PAT}" }
      }
    }
  }
}
```

Or run the server locally: `{ "type": "local", "command": ["npx", "-y", "@crossly/mcp"], "environment": { "CROSSLY_PAT": "{env:CROSSLY_PAT}" } }`.

## What's included

| Path | What it does |
| --- | --- |
| `opencode.json` | Adds Crossly's hosted MCP server (`https://crossly.net/mcp`, OAuth) and loads the rules file. |
| `.opencode/crossly-rules.md` | Read before writing; confirm before anything that changes listings, prices, offers or money. |
| `.opencode/skills/crossly-setup` | Confirm the connection, check marketplace health, connect missing marketplaces. |
| `.opencode/skills/crossly-crosspost-listing` | Preflight, fill required fields, confirm, crosspost one or many items, report results. |
| `.opencode/skills/crossly-daily-sales-report` | Today's checklist, sales and profit, split by marketplace, what needs a decision. Read-only. |
| `.opencode/skills/crossly-handle-offers` | Offers checked against each listing's floor price; responds only with your approval. |
| `.opencode/skills/crossly-stock-fix` | Failed delists after a sale, marketplace drift, recounts, channel caps, source-store resync. |
| `.opencode/commands/crossly/today.md` | `/crossly/today`: today's sales, orders to ship, open offers. Read-only. |
| `.opencode/commands/crossly/crosspost.md` | `/crossly/crosspost <item> <marketplaces>` |
| `.opencode/commands/crossly/offers.md` | `/crossly/offers [rule]`, for example `/crossly/offers never below 80%` |

## Links

- MCP and agent guide: https://crossly.net/docs/mcp-agent
- MCP server source: https://github.com/crossly-dev/crossly-mcp
- More skills for building on the Crossly API: https://github.com/crossly-dev/crossly-skills
- All Crossly developer tools: https://github.com/crossly-dev

## Support, privacy and terms

- Support: support@crossly.net
- Privacy policy: https://crossly.net/legal/privacy
- Terms of service: https://crossly.net/legal/terms

## License

[MIT](LICENSE)

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>
