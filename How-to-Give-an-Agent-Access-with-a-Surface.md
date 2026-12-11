<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-surfaces-panel/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/explorer/, frontend/src/app/features/agent-definitions/services/agents-page-store.service.ts, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-surfaces-panel/surface-card/surface-knowledge-advanced/ -->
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

<p align="center"><img src="images/surface-create.png" width="800" alt="The Surfaces section of an agent with Create surface in the Flow place, and the name and instructions of the new surface."></p>

7. On the **Tools** tab, click **Select tools**.
8. Select the tools that the agent can call.
9. Click **Save changes**.

<p align="center"><img src="images/surface-select-tools.png" width="720" alt="The list of custom tools of a surface with one tool selected and the Save changes button."></p>

10. If a custom tool has a required setting, fill it in. See [Fill in the settings of a custom tool](#fill-in-the-settings-of-a-custom-tool).
11. On the **Files** tab, click **Select files**.
12. Select the files or folders.
13. Click **Save changes**.

<p align="center"><img src="images/surface-select-files.png" width="720" alt="The list of files of a surface with a folder selected and the Save changes button."></p>

14. For each file or folder, select what the agent can do: **List**, **View**, **Edit** or **Delete**.

<p align="center"><img src="images/surface-files-steps.png" width="800" alt="A surface in the Flow place with its name, instructions, the Tools, Files and Knowledge Collections tabs and the access of each file."></p>

15. On the **Knowledge Collections** tab, click **Select collections**.
16. Select the collections that the agent can search.
17. Click **Save changes**. **Advanced Settings For Knowledge Collections** shows the selected collections below the list.

<p align="center"><img src="images/surface-select-collections.png" width="783" alt="The list of knowledge collections of a surface with one collection selected."></p>

18. Click the tab of a collection.
19. In **RAG**, select **Naive RAG** or **Graph RAG**.
20. If necessary, change the search settings of the RAG.

<p align="center"><img src="images/surface-collection-rag.png" width="800" alt="The search settings of a collection on a surface, with Naive RAG selected."></p>

21. For each other collection that shows **Select RAG**, do steps 18 to 20.

Result: the agent can use these tools, files and collections in the selected place. EpicStaff saves each change at once.

> Note: In a flow, the agent can use a file or a folder of the surface only when the flow also has it, or a folder that contains it. See [Surfaces](Surfaces#files-in-flows).

> Note: A collection without a RAG is not saved on the surface. For more information, see [Search settings of a collection](Surfaces#search-settings-of-a-collection).

## Create a shared surface and add it to an agent

### Steps

1. In the sidebar, click **Agents**.
2. In the **Shared Surfaces** section, click the plus icon (+).
3. Enter a name for the surface, for example "Equipment manuals – read".

<p align="center"><img src="images/shared-surface-create.png" width="720" alt="The Shared Surfaces section with the plus icon and the name of a new shared surface."></p>

4. Do steps 6 to 21 of [Create a surface for one agent](#create-a-surface-for-one-agent).
5. Click the agent.
6. In the **Surfaces** section of the agent, find the place where the surface must apply.
7. Click **Add from shared**.
8. Select the shared surface.

<p align="center"><img src="images/shared-surface-add.png" width="800" alt="Add from shared in the place for chats of an agent, with a shared surface selected."></p>

Result: the agent uses the shared surface in the selected place. When you change the shared surface, the change applies to every agent that uses it.

> Note: You change a shared surface only on the **Shared Surfaces** list, not on the page of the agent. **Open in Shared Surfaces** on its card opens it there. For the other actions of a surface card, see [Surfaces](Surfaces#change-copy-and-delete-a-surface).

> Note: You can also drag a shared surface onto an agent in the **Agents** section. Then the surface applies in all places.

## Fill in the settings of a custom tool

Each custom tool on a surface has one or more tool connections. A tool connection has its own name, description and settings. For more information, see [Surfaces](Surfaces#tool-connections).

### Steps

1. On the **Tools** part of the surface, click the name of the custom tool. Its tool connections show below it.
2. Click the tool connection.
3. Fill in the settings of the tool.
4. To take a value from a secret, click the key icon next to the setting. Its tooltip is **Use a secret**.
5. Click **Save**.

<p align="center"><img src="images/surface-tool-connection.png" width="720" alt="The settings of a tool connection with a value, the key icon and the Save button."></p>

Result: the tool connection has its settings. The surface keeps them when you change other parts of the surface.

> Note: If a required setting is empty, EpicStaff does not save the tools of the surface. It shows "Fill in the required tool settings first."

> Note: **Add connection** connects the same tool once more, with its own name and settings.
