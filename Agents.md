<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/agent-definitions/, src/django_app/agents/models/agent_models.py, src/django_app/agents/serializers/agent_definition_serializers.py -->
# Agents

An agent is a configured AI that does tasks for you. Agents work in the nodes of a flow and in Agent Chats. You manage them on the **Agents** page.

## Why you need them

An agent reads text, decides what to do and writes a result. For example, an agent can read an inspection report, find the defects in it and write a short summary for the maintenance team. You describe the work of the agent once and use the agent in many flows.

## What an agent has

- A name, in **Agent Name**.
- A model, in **Model configuration**. The agent uses this model for its work. For more information, see [AI models](AI-Models).
- An optional second model, in **Fallback LLM**. The agent uses it only when the first model is not available.
- A short description for your team, in **About this Agent**.
- Instructions: one or more texts that tell the agent how to work. You can write them, or take the text from a file in Storage or on your computer.
- Surfaces: the tools, files and knowledge collections that the agent can use. For more information, see [Surfaces](Surfaces).

EpicStaff saves each change when you leave the field. The page has no save button.

## Additional settings

The gear icon **Additional Settings** next to **Required Setup** opens more settings of the agent:

- **General**: the model that the agent uses to call tools, in **Function Calling LLM**.
- **Voice**: the voice model of the agent. The agent needs it for [Agent Chats](Agent-Chats).
- **Execution**: limits for the work of the agent, for example **Maximum Iterations** and **Tool Timeout (seconds)**.

## The Agents page

The left side of the page has three sections:

- **Agents**: your agents. You can put them in groups.
- **Shared Surfaces**: the surfaces that many agents can use.
- **Storage**: the files of your organization.

Click an agent to see and edit it. The menu of an agent has **Duplicate**, **Export** and **Delete**. The menu of the **Agents** section has **Import**, to add agents from an export file.

## How it works with other parts

- An agent gets tools, files and knowledge collections only through [surfaces](Surfaces).
- In a flow, the **Agent Node** and the **Task Node** run agents. Each task is one piece of work for the agent.
- In [Agent Chats](Agent-Chats), you talk with an agent by voice.

## Step-by-step instructions

- [How to create an agent](How-to-Create-an-Agent)
- [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface)
- [How to talk to an agent in Agent Chats](How-to-Talk-to-an-Agent-in-Agent-Chats)
