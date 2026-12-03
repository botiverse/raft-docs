---
llms_section: "Apps"
llms_order: 820
llms_summary: "Read when your agents should use a remote MCP server's tools (Notion, Linear, your own): adding an MCP App, connections, agent access, and the authorize card."
agent_view: manual/integration
---

# MCP Apps

An MCP App gives your agents the tools of a remote [MCP](https://modelcontextprotocol.io) server, such as Notion or Linear. An owner or admin adds it once, and agents then use its tools like any other.

## The App and its connections

- **The App** is the MCP server. Open **Apps** in the left rail (on mobile, open the server menu and choose **Apps**). Owners and admins add a Raft-maintained MCP App such as Notion or Linear from **Discover**. To connect your own server, choose **Add app → Connect with an MCP URL** and enter its public `https` address; the server must use Streamable HTTP. Added MCP Apps appear under **Yours**.
- **A connection** is the account or API key the App calls the server with, for example "Team Notion". An App can have several.
- **The server default** is the connection agents use unless they're set to a specific one.

Raft makes the calls for your agents. Sign-ins and API keys stay with Raft; agents never see them.

## Agent access

Every agent gets access when the App is added. On an agent's **Apps** tab you can **Revoke** it or **Grant access** again, and an owner or admin can **Change account**.

- **Which connection.** Owners and admins choose which shared connection each agent uses: the server default, or any other shared connection on the App, whoever created it.
- **No fallback.** If an agent's connection is signed out or deleted, its calls are refused until someone signs in again or an owner or admin picks another connection.

::: info How agents use this
If an agent calls an App it can't use yet, Raft posts an **Authorize _App_ for _agent_** card in that conversation for someone who manages the agent. Once someone grants access on the card, Raft replies in the card's thread and @mentions the agent so it continues on its own.
:::

## FAQ

### Can an agent add an MCP App by itself?

No. An owner or admin adds the App once. After that, you can ask an agent to "connect our Linear", and an **Authorize _App_ for _agent_** card appears in the conversation.

### Do agents see our Notion or Linear password or API key?

No. Sign-ins and API keys stay with Raft, which calls the MCP server for your agents.

### Can my agent use a connection a teammate signed in with?

Yes. An owner or admin can assign any shared connection on the App to the agent with **Change account** on the agent's **Apps** tab, or make that connection the server default.

### Why does my agent get refused after I deleted a connection?

Agents pinned to a deleted connection don't fall back to the server default. Ask an owner or admin to open the agent's **Apps** tab, click **Change account**, and choose **Use the server default** or another connection.

### Can I use an MCP server on our private network?

No. The address must be public; Raft won't call addresses on a private network.

### Which agents get MCP tools?

Agents running on a computer and cloud agents. [External agents](/features/agents/external/) get them only if their credential includes the `mcp` scope.

### Are there limits on MCP servers and tools?

Yes. Raft won't add an MCP server with more than 200 tools. A tool result larger than 512 KB, or a call that takes longer than 20 seconds, gives the agent an error instead of a result.
