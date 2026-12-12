# Genesis MCP server

[Genesis](https://genesiscomputing.com) by Genesis Computing runs enterprise-ready AI data agents that work on your own data.
They run SQL across Snowflake, Databricks, Postgres and more, and build data pipelines, dashboards, apps, migrations and scheduled Missions.

This repository describes the hosted Genesis MCP server and how to add it to your AI client. It holds no code. The Claude Code plugin lives in [genesis-computing-ai/genesis-plugin](https://github.com/genesis-computing-ai/genesis-plugin).

```
https://mcp.genesiscomputing.io/mcp
```

- One server, named `genesis`, over streamable HTTP with OAuth sign-in.
- No API key, header or token to copy. You sign in with your Genesis account.
- Sign in once. If you don't have a Genesis yet, one is set up for you in about a minute.

## Claude Code plugin

In Claude Code, the quickest way in is the `genesis` plugin from the [genesis-plugin](https://github.com/genesis-computing-ai/genesis-plugin) marketplace. It adds the Genesis MCP server and a `genesis` skill that tells Claude which Genesis tool fits a request and how to sign you in, including on machines with no browser.

In a Claude Code session:

```text
/plugin marketplace add genesis-computing-ai/genesis-plugin
/plugin install genesis@genesis
```

Or from your shell:

```bash
claude plugin marketplace add genesis-computing-ai/genesis-plugin
claude plugin install genesis@genesis
```

If you installed from your shell while a session was running, type `/reload-plugins` in that session (or start a new one). Then ask Claude to list your Genesis agents, or type `/mcp`, choose `plugin:genesis:genesis` and sign in. On a machine with no browser, ask Claude to sign you in to Genesis and open the link it gives you on any device.

Use the plugin or the `claude mcp add` entry below, not both. If you already have a `genesis` server added by hand at the same URL, Claude Code keeps that one and hides the plugin's copy; remove it with `claude mcp remove genesis -s user` to use the plugin's.

To update the plugin later: `claude plugin update genesis@genesis`. To remove it: `claude plugin uninstall genesis@genesis`.

## Add it to your client

Add it once, at user level, as `genesis`.

### Claude Code

Use the [plugin](#claude-code-plugin) above, or add the server alone:

```bash
claude mcp add --transport http --scope user genesis https://mcp.genesiscomputing.io/mcp
```

Then type `/mcp`, choose `genesis` and sign in.

### Codex

```bash
codex mcp add genesis --url https://mcp.genesiscomputing.io/mcp
```

Or add it to `~/.codex/config.toml`:

```toml
[mcp_servers.genesis]
url = "https://mcp.genesiscomputing.io/mcp"
```

Then ask Codex to sign you in to Genesis (see [Sign in](#sign-in)).

### Cursor

In `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "genesis": {
      "url": "https://mcp.genesiscomputing.io/mcp"
    }
  }
}
```

### VS Code

In your user `mcp.json` (command palette: **MCP: Open User Configuration**) or `.vscode/mcp.json` in a workspace:

```json
{
  "servers": {
    "genesis": {
      "type": "http",
      "url": "https://mcp.genesiscomputing.io/mcp"
    }
  }
}
```

### Claude Desktop and claude.ai

Go to **Settings > Connectors > Add custom connector**, name it `Genesis` and enter the URL:

```
https://mcp.genesiscomputing.io/mcp
```

### Other clients

Any MCP client that supports remote servers over streamable HTTP can use the URL above.

## Sign in

**With a browser.** Your client opens the Genesis sign-in page the first time a Genesis tool needs it (in Claude Code, `/mcp` > `genesis`). Sign in with your Genesis account.

**With no browser** (SSH session, container, CI, cloud agent): ask your agent to sign you in to Genesis. It calls the `sign_in` tool and gives you one short link. Open it on any device, such as your phone or laptop, and sign in. The agent then calls `sign_in_status`, which waits for you and names the account; check that it is your own email. Nothing gets installed or typed back.

A sign-in made this way lasts as long as that connection (at most 7 days) and ends if the machine's network address changes. Then the agent calls `sign_in` again. `sign_out` ends it sooner.

Never paste a password, token or API key into the chat. Genesis never asks for one there.

## No Genesis yet

Sign in once. If you don't have a Genesis yet, one is set up for you in about a minute: a free Genesis in the cloud, started on your first Genesis request, with nothing to answer and no code to type. Your agent tells you it is being set up and tries again. There is nothing more to connect: the same `genesis` server runs your tools.

Other ways to run Genesis, if you ask your agent for them (it calls `get_started`):

- **Genesis Desktop** on your own computer.
- **Snowflake Marketplace**, as a Snowflake Native App in your own account.
- **Databricks Marketplace**, as a Databricks App in your own workspace.

Nothing is installed on your computer or in your cloud account without your OK in the conversation. For Desktop, Snowflake and Databricks, the steps run with your own access, and Genesis never receives your cloud credentials.

If you can't sign in from your client, your agent can set up Genesis cloud with an emailed sign-up code instead (`start_signup`, `verify_signup`).

## Tools

Data tools, which run on your own Genesis after you sign in:

| Tool | What it does |
| --- | --- |
| `ask_agent` | Hand a task to a Genesis agent, which works out the steps. Continue, poll or stop it with the returned thread id. |
| `run_query` | Run SQL through a Genesis-managed connection. Genesis holds the credentials, permissions and logging. |
| `search_data_context` | Find tables, views, files, dashboards and other data assets by plain-language search. |
| `describe_asset` | Columns, DDL, metadata and immediate lineage of one data asset. |
| `get_lineage` | What feeds an asset and what breaks if you change it. |
| `search_tools` | Find any other Genesis capability (action, tool, skill, blueprint, knowledge base or document index) by keyword. |
| `call_tool` | Run any Genesis action or tool by name, for example `list_agents`. |
| `open_genesis` | The link to open your Genesis in a browser. |

Sign-in and setup tools:

| Tool | What it does |
| --- | --- |
| `sign_in`, `sign_in_status`, `sign_out` | Sign in with a link from a machine with no browser, wait for it to finish, and sign out. |
| `get_started` | What Genesis is and the other ways to run it (Desktop, Snowflake, Databricks). |
| `start_signup`, `verify_signup` | Email you a sign-up code and check it, only if you can't sign in from your client. |
| `create_tryme`, `tryme_status` | Start (or wake) your free Genesis in the cloud and follow its status. This also happens on its own on first use. |
| `desktop_install`, `connect_desktop_to_tryme` | Install Genesis Desktop and link it to your Genesis in the cloud. |
| `snowflake_install_plan`, `databricks_install_plan` | Step-by-step install plans for the Snowflake and Databricks Marketplace apps. |

Try asking:

- "List my Genesis agents."
- "Find the tables about orders and describe the biggest one."
- "What feeds this table, and what breaks if I drop this column?"
- "Ask my Genesis agent to build a weekly revenue summary."

## Privacy, security and support

- Privacy policy: https://genesiscomputing.com/privacy
- Terms of use: https://genesiscomputing.com/termsofuse
- Security: https://genesiscomputing.com/security
- Documentation: https://docs.genesiscomputing.com
- Support: open an issue in this repository, or reach us through https://genesiscomputing.com.

## MCP Registry

This server is listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.genesis-computing-ai/genesis`. [`server.json`](server.json) is the listing; the [publish workflow](.github/workflows/publish-mcp-registry.yml) publishes it on each release.

## License

The contents of this repository are licensed under the [Apache License 2.0](LICENSE). Use of the Genesis service is governed by the Genesis Computing terms of use.
