<!-- page-type: concept -->
<!-- covers: frontend/src/app/pages/chats-page/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-additional-settings-dialog/, src/django_app/tables/services/realtime_surface_service.py -->
Agent Chats is the page where you talk directly with an agent. You speak, and the agent answers with its voice in real time. You can also type your messages.

## Why you need it

Agent Chats lets you ask an agent a question without a flow. For example, a technician can ask an agent about the steps of a maintenance procedure while they work on the equipment.

## Which agents you can talk to

The page shows only the agents that have a voice model from OpenAI, ElevenLabs or Gemini. You set the voice model of an agent on the **Voice** tab of **Additional Settings**. The voice model comes from the **Voice** section of [AI models](AI-Models). To find an agent in a long list, use the search field above the list.

In Agent Chats, the agent uses its surfaces for **Realtime (Voice)** and for every place. In this place, the agent cannot use MCP tools, and it uses only the first knowledge collection of a surface.

## How a talk works

You start a talk with **Start Speaking**. Before you start, you can select the microphone next to this button. After the talk starts, you can turn on **Keyboard input** and type your messages. You can also mute your microphone or end the talk.

When the agent calls a tool, the page shows the name of the tool. **Arguments** shows what the agent sent to the tool. **Output** shows the result of the tool.

## Voice settings of an agent

The gear icon **Agent settings** next to an agent opens the voice settings of that agent. They include:

- **Voice Provider** and the model configuration of the provider.
- **Voice**: the voice of the agent.
- **Wake word** and **Stop word**.
- **Preferred Language**.
- **Voice recognition prompt**.

## How it works with other parts

- An [agent](Agents) appears on this page when it has a voice model.
- [Surfaces](Surfaces) decide what the agent can use while you talk with it.
- Agent Chats is different from Conversations. Conversations are website chats with visitors.

## Step-by-step instructions

- [How to talk to an agent in Agent Chats](How-to-Talk-to-an-Agent-in-Agent-Chats)
