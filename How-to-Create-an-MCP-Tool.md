<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/tools/components/mcp-tool-dialog/, src/django_app/tables/models/mcp_models.py -->
# How to create an MCP tool

An MCP tool is a tool on an external server. EpicStaff calls it with the Model Context Protocol (MCP). Each MCP tool in EpicStaff is one tool on one server.

## Before you start

- Get the address of the MCP server and the name of the tool on it.
- If the server needs a key, save the key as a [secret](How-to-Save-a-Provider-Key-as-a-Secret).
- Your role must allow you to create tools.

## Steps

1. In the sidebar, click **Tools**.
2. Click the **MCP** tab.
3. Click **Create tool**.
4. In **Name**, enter a unique name, for example "Spare parts lookup".
5. In **Transport**, enter the address of the MCP server, for example `https://mcp-server.example.com/sse`.
6. In **Tool Name**, enter the name of the tool as the server registers it.
7. If the server needs a key, select the secret in **Auth**.
8. Click **Create**.

Result: the tool is on the **MCP** tab. To let an agent use it, add it to a [surface](How-to-Give-an-Agent-Access-with-a-Surface).

> Note: The address must start with `http://` or `https://`.

> Note: **Timeout (seconds)** is the longest time that EpicStaff waits for an answer from the tool. **Init Timeout (seconds)** is the longest time that it waits for the connection to the server.

> Note: When an agent talks in Agent Chats, it cannot use MCP tools.
