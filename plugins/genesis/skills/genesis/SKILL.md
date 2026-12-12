---
name: genesis
description: Use Genesis AI data agents through the genesis MCP server. Use when the person mentions Genesis or Genesis agents, asks to list their agents, wants a data agent to do a task, or asks data questions about Snowflake, Databricks or other warehouses (find tables, describe a table, lineage, run SQL).
---

# Genesis

Work through the tools of the `genesis` MCP server (in this plugin they are named like
`mcp__plugin_genesis_genesis__ask_agent`; a manually added server shows them as
`mcp__genesis__ask_agent`). Never invent a tool name. Follow the server's own instructions and
any tool answer that starts with `[sign_in]`, `[no_instance]` or `[waking]`.

## Map the ask to a tool

| The person asks | Call |
| --- | --- |
| List my agents | `call_tool` with `name: "list_agents"` |
| Ask or talk to an agent, hand it a task | `ask_agent` (continue, poll or stop with the returned thread id) |
| Find tables, views, dashboards or files | `search_data_context` |
| Describe a table | `describe_asset` |
| What feeds this, what breaks if I change it | `get_lineage` |
| Run SQL | `run_query` |
| Anything else Genesis can do | `search_tools`, then `call_tool` with the name it returns |
| Open Genesis in a browser | `open_genesis` |
| No Genesis yet, set it up | `get_started`, then follow the server's setup steps |

## Sign in

If a tool answer says the person is not signed in (`[sign_in]`), do not ask them about
browsers. Check this machine yourself with a quick shell command:

- `SSH_CONNECTION` or `SSH_TTY` is set, or
- `/.dockerenv` or `/run/.containerenv` exists, or
- it is Linux and neither `DISPLAY` nor `WAYLAND_DISPLAY` is set.

If any of these holds, there is no browser here: call `sign_in` and give the person the one
link it returns. They open it on any device, such as a phone or laptop. Then call
`sign_in_status`, which waits for them and names the account; confirm with the person that
it is their own email.

Otherwise (macOS, Windows or a Linux desktop), tell them to type `/mcp`, choose `genesis`
and sign in; a browser opens. If you cannot tell, call `sign_in`: the link works anywhere.

If the genesis tools are missing right after the plugin was installed, ask the person to run
`/reload-plugins` (or restart Claude Code with `claude --continue`).

## Rules

- Never post a sign-in link in a shared room, channel or ticket. Give it only to the person
  in this conversation.
- Never ask for a password, token or API key, and never write one to a file. The only code a
  person reads back is the emailed sign-up code during Genesis cloud setup.
- Never create an account or install anything without the person's OK in this conversation.
