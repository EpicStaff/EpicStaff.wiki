<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-surfaces-panel/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/surface-summary-dialog/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/surface-usage-dialog/, frontend/src/app/features/agent-definitions/services/agents-page-store.service.ts, frontend/src/app/features/agent-definitions/models/surface-card.model.ts, src/django_app/agents/services/surface_combine_service.py, src/django_app/tables/services/realtime_surface_service.py, frontend/src/app/features/agent-definitions/models/surface-category.model.ts, frontend/src/app/visual-programming/components/node-panels/shared/local-surface-dialog/, src/django_app/agents/models/surface_models.py, src/django_app/tables/services/base_node_payload_service.py -->
A surface is a named set of tools, knowledge collections, files and instructions that an agent can use. An agent gets access to these things only through its surfaces.

## Why you need them

Surfaces control what each agent can do. For example, an agent that writes maintenance reports can read the equipment manuals but cannot delete files. Another agent can have more tools for the same files. Because access is always through a surface, you can see in one place what an agent can use.

## What a surface contains

A surface has a name (1). Its tabs **Tools**, **Files** and **Knowledge Collections** (3) hold most of its contents:

- **Instructions** (2): how the agent must use the things in this surface.
- **Tools**: the tools that the agent can call. You allow or deny each tool.
- **Files**: files and folders in Storage. For each one, you select what the agent can do: **List**, **View**, **Edit** or **Delete** (4). Each click on a permission changes it in this order: not set, allowed, denied.
- **Knowledge Collections**: the knowledge collections that the agent can search. Each collection needs a RAG. See [Search settings of a collection](#search-settings-of-a-collection).

<p align="center"><img src="images/surface-files.png" width="800" alt="A surface in the Flow place with its name, instructions, the Tools, Files and Knowledge Collections tabs and the access of each file."></p>

When an agent has more than one surface, a denied tool or a denied file permission is stronger than an allowed one.

## Three kinds of surfaces

- A shared surface is on the **Shared Surfaces** list of the **Agents** page. Many agents can use it. You change it only on this list. The change applies to all these agents.
- An agent surface belongs to one agent. You create it in the **Surfaces** section of the agent.
- A local surface belongs to one node or task in a flow. You set it in the **Surface** field of the **Agent Node** or the **Task Node**.

## Where a surface applies

On an agent, each surface applies in one place:

- **Every-Place Surface**: in all places.
- **Flow**: only when the agent works in a flow.
- **Realtime (Voice)**: only when you talk with the agent in [Agent Chats](Agent-Chats).

> Note: In **Realtime (Voice)**, the agent cannot use MCP tools. It searches only one knowledge collection: the first one of all its surfaces for **Realtime (Voice)** and **Every-Place Surface**.

**View summary** next to **Flow** or **Realtime (Voice)** shows the tools, files and collections that the agent gets in that place from all its surfaces.

## Tool connections

A tool connection is one use of a [custom tool](Tools) on a surface, with its own name, description and settings. Each custom tool that a surface allows has at least one tool connection.

On the **Tools** part of a surface, the column with the tooltip **Connections** shows how many tool connections each custom tool has. Click the name of the tool to see its tool connections. Open a tool connection to change these fields:

- **Name**: the name that the agent sees. If it is empty, the agent sees the name of the tool.
- **Description**: what the agent reads about the tool connection. If it is empty, the agent reads the description of the tool.
- The settings of the tool. The key icon next to a setting, **Use a secret**, takes the value from a [secret](Secrets).

**Add connection** connects the same tool once more, with its own name and settings. For example, one custom tool can read two maintenance systems, each with its own address. EpicStaff gives the tool connections of one tool numbered names.

If a required setting is empty, the tool connection shows a warning icon with the tooltip **Required settings are missing**. EpicStaff does not save the tools of the surface until you fill in the setting. It shows "Fill in the required tool settings first."

When you change other parts of the surface, the tool connections and their settings stay. For more information about the settings of a tool, see [How to create a custom tool](How-to-Create-a-Custom-Tool#parameters).

## Search settings of a collection

The agent searches a knowledge collection through a RAG. A RAG is search that gives the agent the relevant parts of the documents. On each surface, you select one RAG for each collection.

When you add a collection to a surface, **Advanced Settings For Knowledge Collections** opens. It has a tab for each collection. In **RAG**, you select **Naive RAG** or **Graph RAG**. The list shows only the RAGs that the collection already has. Below the list, you can change the search settings, for example **Search Limit** of a Naive RAG or **Search Type** of a Graph RAG.

Until you select a RAG, the collection shows **Select RAG**, and EpicStaff does not save it on the surface. If the collection has no RAG yet, the tab shows "No RAG has been built for this collection yet." Then the collection needs a RAG first. For more information, see [Knowledge collections](Knowledge-Collections#rags).

## Change, copy and delete a surface

The header of a surface card has these actions:

- **View usage**: shows the agents and flows that use the surface.
- **Delete surface**: moves the surface to the [Recycle Bin](Recycle-Bin#what-happens-when-you-delete).
- **More actions**: a menu with more actions. **View details** in this menu shows who created the surface and who changed it last.

On an agent surface, **More actions** also has these items:

- **Duplicate**: makes a copy of the surface for the same agent.
- **Make shared**: makes the surface a shared surface. The agent keeps it in the same place, and other agents can add it.

On the page of an agent, you cannot change a shared surface. Its card has these actions:

- **Open in Shared Surfaces**: opens the surface on the **Shared Surfaces** list, where you can change it.
- **Detach from this place**: removes the surface from this place of the agent. The surface continues to exist.
- **Make agent-specific copy** in **More actions**: gives this agent its own copy of the surface. Then you can change the copy for this agent only.
- The check boxes **Everywhere**, **Flow** and **Realtime** in **More actions**: select the places where the agent uses the surface.

You delete a shared surface on the **Shared Surfaces** list. The delete removes it from every agent and node that uses it. A restore does not add it back to them.

## Files in flows

A surface alone does not give access to a file in a flow. In a flow, the agent can use a file or a folder from a surface only when the flow also has it. A folder of the flow that contains it is also enough.

| The surface has | The flow has | Can the agent use it? |
|---|---|---|
| A folder | The same folder | Yes |
| A folder | Only one file from this folder | No, neither the folder nor the file |
| A file | The folder that contains the file | Yes |
| A file | The same file | Yes |

For example, a surface gives access to the folder "Inspection reports", but the flow has only one file from this folder. Then the agent cannot use the folder or the file through this surface. Add the whole folder to the flow, or give the surface access to that one file.

Outside a flow, for example in Agent Chats, only the surface decides. For more information, see [Storage](Storage).

## How it works with other parts

- [Agents](Agents) use surfaces.
- [Tools](Tools), knowledge collections and the files in [Storage](Storage) are the contents of a surface.
- [Roles and permissions](Roles-and-Permissions) decide who can create and change surfaces.

## Step-by-step instructions

- [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface)
