# Genesis plugin for Claude Code

[Genesis](https://genesiscomputing.com) by Genesis Computing runs enterprise-ready AI data agents that work on your own data. They run SQL across Snowflake, Databricks, Postgres and more, and build data pipelines, dashboards, apps, migrations and scheduled Missions.

This plugin adds two things to Claude Code:

- The hosted Genesis MCP server, `genesis`, at `https://mcp.genesiscomputing.io/mcp` (streamable HTTP with OAuth sign-in). No API key, header or token to copy.
- A `genesis` skill that tells Claude which Genesis tool fits a request (list agents, ask an agent, find and describe tables, lineage, SQL) and how to sign you in, including on machines with no browser.

## Install

```text
/plugin marketplace add genesis-computing-ai/genesis-mcp
/plugin install genesis@genesis
```

Or from your shell:

```bash
claude plugin marketplace add genesis-computing-ai/genesis-mcp
claude plugin install genesis@genesis
```

## Sign in

With a browser, type `/mcp`, choose `plugin:genesis:genesis` and sign in with your Genesis account. With no browser (SSH session, container, CI), ask Claude to sign you in to Genesis: it calls the `sign_in` tool and gives you one short link to open on any device.

No Genesis yet? Ask Claude to set up Genesis. The same server sets up a free Genesis in the cloud, or walks you through Genesis Desktop, Snowflake Marketplace or Databricks Marketplace. Nothing is created without your OK.

## What it sends where

The plugin runs no local code. Claude Code connects to `https://mcp.genesiscomputing.io/mcp`, and the requests you make through Genesis tools go to that server and to your own Genesis. See the [privacy policy](https://genesiscomputing.com/privacy) and [terms of use](https://genesiscomputing.com/termsofuse).

Full documentation, other clients and the tool list: [github.com/genesis-computing-ai/genesis-mcp](https://github.com/genesis-computing-ai/genesis-mcp).
