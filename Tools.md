<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/tools/, frontend/src/app/user-settings-page/tools/custom-tool-editor/, src/django_app/tables/models/mcp_models.py, src/django_app/rbac/access/catalog.py -->
A tool is a function that an agent can call. With tools, an agent can do more than write text. For example, it can read a value from an internal system, calculate a date or save a file.

## Why you need them

A model alone knows only what is in its prompt. Tools connect an agent with your data and your systems. For example, a tool can get the service history of a vehicle, so that the agent can plan its next maintenance.

## Three kinds of tools

- A built-in tool comes with EpicStaff. Nobody can change it. To change a built-in tool, open it and click **Create Editable Copy**. The copy is a custom tool.
- A custom tool runs Python code that your organization writes. It can use secrets, a virtual environment and the files in Storage. Its parameters are tool values that you set, or agent values that the agent sets when it calls the tool. If a tool value is empty, each [tool connection](Surfaces#tool-connections) sets it.
- An MCP tool is a tool on an external server. EpicStaff calls it with the Model Context Protocol (MCP).

## The Tools page

The **Tools** page has two tabs:

- **Custom**: the built-in tools and the custom tools. A built-in tool has the label **Built in**.
- **MCP**: the MCP tools.

On both tabs, you can search, filter, sort and mark tools as favorites. You can also put labels on tools. The menu of a tool has **Show used places**, which shows where the tool is used.

With **Export** and **Import**, you can move tools to another organization or another EpicStaff.

## How agents get tools

An agent can call a tool only when one of its [surfaces](Surfaces) contains the tool. The surface allows or denies each tool.

## How it works with other parts

- [Surfaces](Surfaces) give tools to agents.
- [Virtual environments](Virtual-Environments) give a custom tool the Python libraries that it needs.
- [Secrets](Secrets) give a tool the keys of other systems, without showing the keys in the code.

## Step-by-step instructions

- [How to create a custom tool](How-to-Create-a-Custom-Tool)
- [How to create an MCP tool](How-to-Create-an-MCP-Tool)
- [How to read a secret in Python code](How-to-Read-a-Secret-in-Python-Code)
- [How to read and write Storage files in Python code](How-to-Read-and-Write-Storage-Files-in-Python-Code)
