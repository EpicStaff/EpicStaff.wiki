<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/agent-definitions/, frontend/src/app/visual-programming/components/node-panels/agent-node-panel/, frontend/src/app/visual-programming/components/node-panels/task-node-panel/, src/django_app/agents/models/agent_models.py, src/django_app/agents/serializers/agent_definition_serializers.py, src/django_app/agents/services/prompt_caching.py -->
An agent is a configured AI that does tasks for you. Agents work in the nodes of a flow and in Agent Chats. You manage them on the **Agents** page.

## Why you need them

An agent reads text, decides what to do and writes a result. For example, an agent can read an inspection report, find the defects in it and write a short summary for the maintenance team. You describe the work of the agent once and use the agent in many flows.

## What an agent has

- A name, in **Agent Name**.
- A model, in **Model configuration**. The agent uses this model for its work. For more information, see [AI models](AI-Models).
- An optional fallback model, in **Fallback LLM**. The agent uses it only when its main model is not available.
- A short description for your team, in **About this Agent**.
- Instructions: one or more texts that tell the agent how to work. You can write them, or take the text from a file in Storage or on your computer.
- Surfaces: the tools, files and knowledge collections that the agent can use. A custom tool on a surface can have more than one tool connection. For more information, see [Surfaces](Surfaces).

EpicStaff saves each change when you leave the field. The page has no save button.

## The model of an agent

In **Model configuration**, you select a model configuration or **Use Default**. With **Use Default**, the agent uses the default model for agents that is set in **AI Models**. When that default model changes, the agent uses the new model without more changes. A new agent starts with **Use Default** when your organization has a default model for agents. For more information, see [AI models](AI-Models#use-default).

The fallback model helps when the main model is not available. For example, the provider has an outage, or the provider key is wrong. A prompt that is too long still fails. You can select a fallback model only after you select the main model. The fallback model cannot be the same model configuration as the main model.

## Additional settings

The gear icon **Additional Settings** next to **Required Setup** opens more settings of the agent. The dialog has these tabs:

- **Voice**: the voice model of the agent and its voice. The agent needs a voice model for [Agent Chats](Agent-Chats). You select the provider in **Voice Provider**, and then the model configuration of that provider.
- **Execution**: limits for the work of the agent, for example **Maximum Iterations**, **Maximum Retry Limit** and **Tool Timeout (seconds)**.
- **Advanced**: the **Prompt Caching** switch.

Prompt caching is only for Claude models from Anthropic, Bedrock, Vertex AI or Azure AI. Claude keeps the unchanged start of the prompts of the agent for five minutes, so the next calls cost less. It does not change the answers. EpicStaff shows the **Advanced** tab only when the main model or the fallback model of the agent can use prompt caching.

## The Agents page

The left side of the page has three sections:

- **Agents**: your agents. You can put them in groups.
- **Shared Surfaces**: the surfaces that many agents can use.
- **Storage**: the files of your organization.

Click an agent to see and edit it. The menu of an agent has these items:

- **Duplicate**: makes a copy of the agent.
- **View details**: shows who created the agent and who changed it last.
- **Export**: saves the agent to an export file.
- **Delete**: deletes the agent.

The menu of the **Agents** section has **Import**, to add agents from an export file, and **Export…**, to export agents.

## How it works with other parts

- An agent gets tools, files and knowledge collections only through [surfaces](Surfaces).
- In a flow, the **Agent Node** and the **Task Node** use agents. Each task is one piece of work for the agent. In the agent list of these nodes, the arrow icon **Open agent in new tab** opens the agent on the **Agents** page.
- In [Agent Chats](Agent-Chats), you talk with an agent by voice or type your messages.

## Step-by-step instructions

- [How to create an agent](How-to-Create-an-Agent)
- [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface)
- [How to talk to an agent in Agent Chats](How-to-Talk-to-an-Agent-in-Agent-Chats)
