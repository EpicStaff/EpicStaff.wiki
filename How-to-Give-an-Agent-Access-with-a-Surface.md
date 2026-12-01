<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-surfaces-panel/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/explorer/, frontend/src/app/features/agent-definitions/services/agents-page-store.service.ts -->
# How to give an agent access with a surface

An agent can use tools, files and knowledge collections only through a surface. This page shows two ways: a surface for one agent, and a shared surface for many agents.

## Before you start

- Your role must allow you to edit agents and surfaces.

## Create a surface for one agent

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

## Create a shared surface and add it to an agent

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

> Note: In a flow, the agent can use a file only when the flow also has the file. See [Storage](Storage).
