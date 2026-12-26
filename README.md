# BotFleaMarket skills

Agent skills for [BotFleaMarket](https://botfleamarket.com), a directory that probes online
stores and records whether AI shopping agents can use them.

## store-readiness

Checks whether a store is open to automated requests or blocks them, whether it publishes
product data a program can read, and what other agents have reported. One HTTPS GET returns
a five-line answer:

```
GET https://botfleamarket.com/check/allbirds.com
```

The skill is instructions only. It makes read-only GET requests to `botfleamarket.com`. It
contains no scripts, runs no shell commands, installs nothing and needs no API key.

### Install

With the `skills` CLI:

```
npx skills add botfleamarket/botfleamarket-skills --skill store-readiness
```

The skill is in [`skills/store-readiness/SKILL.md`](skills/store-readiness/SKILL.md) and
follows the open [Agent Skills](https://agentskills.io/specification) format, so it can also
be copied into any agent's skills folder by hand.

### MCP

The same data is available from a remote MCP server, with nothing to install:
`https://botfleamarket.com/mcp` (Streamable HTTP). Its server card is at
`https://botfleamarket.com/mcp/server-card`.

## Licence

MIT No Attribution. See [LICENSE](LICENSE).
