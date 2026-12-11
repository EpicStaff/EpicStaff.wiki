<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/tools/components/mcp-tool-dialog/, src/django_app/tables/models/mcp_models.py, src/django_app/tables/validators/mcp_transport_validator.py, src/agent/app/tools/mcp/client_factory.py -->
This page shows how to add a tool from an external MCP server, so that agents can call it.

## Before you start

- Get the address of the MCP server and the name of the tool on it.
- If the server asks for credentials, save them as a [secret](How-to-Create-a-Secret-and-Change-Its-Value).
- Your role must allow you to create tools.
- To select the secret, your role must have the **View** and **Use** permissions for **Secrets**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Steps

1. In the sidebar, click **Tools**.
2. Click the **MCP** tab.
3. Click **Create tool**.

<p align="center"><img src="images/tools-mcp-tab.png" width="800" alt="The MCP tab of the Tools page with the Create tool button."></p>

4. In **Name**, enter a unique name, for example "Spare parts lookup".
5. In **Transport**, enter the address of the MCP server. It must start with `http://` or `https://`, in lower case.
6. In **Tool Name**, enter the name of the tool as the server registers it.
7. If the server asks for authorization, select the secret in **Auth**.

<p align="center"><img src="images/add-mcp-tool.png" width="389" alt="The Add MCP Tool dialog with the address of the server and a secret for authentication."></p>

8. Click **Create**.

Result: the tool is on the **MCP** tab. To let an agent use it, add it to a [surface](How-to-Give-an-Agent-Access-with-a-Surface).

> Note: EpicStaff selects the transport from the address. If the address ends with `/sse`, for example `https://mcp-server.example.com/sse`, EpicStaff uses SSE. For all other addresses, it uses Streamable HTTP.

> Note: EpicStaff sends the value of the **Auth** secret to the server in the `Authorization` header, as `Bearer <value>`.

> Note: **Timeout (seconds)** is the longest time that EpicStaff waits for an answer from the tool: 1 to 1800 seconds, 30 by default. **Init Timeout (seconds)** is the longest time that it waits for the connection to the server: 1 to 120 seconds, 10 by default.

> Note: When an agent talks in Agent Chats, it cannot use MCP tools.
