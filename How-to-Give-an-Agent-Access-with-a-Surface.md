<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-surfaces-panel/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/explorer/, frontend/src/app/features/agent-definitions/services/agents-page-store.service.ts -->
This page shows how to give an agent access to tools, files and knowledge collections with a surface. An agent can use these things only through a surface.

The page shows two ways: a surface for one agent, and a shared surface for many agents. It also shows how to fill in the settings of a custom tool.

## Before you start

- Your role must allow you to edit agents and surfaces.

## Create a surface for one agent

### Steps

1. In the sidebar, click **Agents**.
2. Click the agent.
3. Go to the **Surfaces** section of the agent.
4. In the place where the surface must apply, for example **Flow**, click **Create surface**.
5. Enter a name for the surface.
6. In **Instructions**, write how the agent must use the things in this surface.
7. On the **Tools** tab, click **Select tools**.
8. Select the tools that the agent can call.
9. On the **Files** tab, click **Select files**.
10. Select the files or folders.
11. For each file or folder, select what the agent can do: **List**, **View**, **Edit** or **Delete**.
12. On the **Knowledge Collections** tab, click **Select collections**.
13. Select the collections that the agent can search.

Result: the agent can use these tools, files and collections in the selected place. EpicStaff saves each change at once.

> Note: If a custom tool has a required setting, fill it in. See [Fill in the settings of a custom tool](#fill-in-the-settings-of-a-custom-tool).

> Note: In a flow, the agent can use a file or a folder of the surface only when the flow also has it, or a folder that contains it. See [Surfaces](Surfaces#files-in-flows).

## Create a shared surface and add it to an agent

### Steps

1. In the sidebar, click **Agents**.
2. In the **Shared Surfaces** section, click the plus icon (+).
3. Enter a name for the surface, for example "Equipment manuals – read".
4. Fill in **Instructions**, **Tools**, **Files** and **Knowledge Collections** as in steps 6–13 above.
5. Click the agent.
6. In the **Surfaces** section of the agent, find the place where the surface must apply.
7. Click **Add from shared**.
8. Select the shared surface.

Result: the agent uses the shared surface in the selected place. When you change the shared surface, the change applies to every agent that uses it.

> Note: You can also drag a shared surface onto an agent in the **Agents** section. Then the surface applies in all places.

## Fill in the settings of a custom tool

Each custom tool on a surface has one or more tool connections. A tool connection has its own name, description and settings. For more information, see [Surfaces](Surfaces#tool-connections).

### Steps

1. On the **Tools** part of the surface, click the name of the custom tool. Its tool connections show below it.
2. Click the tool connection.
3. Fill in the settings of the tool.
4. To take a value from a secret, click the key icon next to the setting. Its tooltip is **Use a secret**.
5. Click **Save**.

Result: the tool connection has its settings. The surface keeps them when you change other parts of the surface.

> Note: If a required setting is empty, EpicStaff does not save the tools of the surface. It shows "Fill in the required tool settings first."

> Note: **Add connection** connects the same tool once more, with its own name and settings.
