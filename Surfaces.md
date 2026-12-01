<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-surfaces-panel/, frontend/src/app/features/agent-definitions/models/surface-category.model.ts, frontend/src/app/visual-programming/components/node-panels/shared/local-surface-dialog/, src/django_app/agents/models/surface_models.py, src/django_app/tables/services/base_node_payload_service.py -->
# Surfaces

A surface is a named set of tools, knowledge collections, files and instructions that an agent can use. An agent gets access to these things only through its surfaces.

## Why you need them

Surfaces control what each agent can do. For example, an agent that writes maintenance reports can read the equipment manuals but cannot delete files. Another agent can have more tools for the same files. Because access is always through a surface, you can see in one place what an agent can use.

## What a surface contains

- **Instructions**: how the agent must use the things in this surface.
- **Tools**: the tools that the agent can call. You allow or deny each tool.
- **Files**: files and folders in Storage. For each one, you select what the agent can do: **List**, **View**, **Edit** or **Delete**.
- **Knowledge Collections**: the knowledge collections that the agent can search.

## Three kinds of surfaces

- A shared surface is on the **Shared Surfaces** list of the **Agents** page. Many agents can use it. When you change it, the change applies to all these agents.
- An agent surface belongs to one agent. You create it in the **Surfaces** section of the agent.
- A local surface belongs to one node or task in a flow. You set it in the **Surface** field of the **Agent Node** or the **Task Node**.

## Where a surface applies

On an agent, each surface applies in one place:

- **Every-Place Surface**: in all places.
- **Flow**: only when the agent works in a flow.
- **Realtime (Voice)**: only when you talk with the agent in [Agent Chats](Agent-Chats).

> Note: In **Realtime (Voice)**, the agent cannot use MCP tools. It uses only the first knowledge collection of the surface.

## Files in flows

A surface alone does not give access to a file in a flow. In a flow, the agent can use a file or a folder from a surface only when the flow has the same file or folder, or a folder that contains it.

For example, a surface gives access to the folder "Inspection reports". If the flow has this folder, the agent can use it. If the flow has only one file from this folder, the agent cannot use the folder or the file through this surface. Then add the whole folder to the flow, or give the surface access to that one file.

Outside a flow, for example in Agent Chats, only the surface decides.

For more information, see [Storage](Storage).

## How it works with other parts

- [Agents](Agents) use surfaces.
- [Tools](Tools), knowledge collections and the files in [Storage](Storage) are the contents of a surface.
- [Roles and permissions](Roles-and-Permissions) decide who can create and change surfaces.

## Step-by-step instructions

- [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface)
