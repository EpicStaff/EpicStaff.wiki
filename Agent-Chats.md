<!-- page-type: concept -->
<!-- covers: frontend/src/app/pages/chats-page/, frontend/src/app/features/agent-definitions/pages/agent-definitions-page/components/agent-detail/agent-additional-settings-dialog/, src/django_app/tables/services/realtime_surface_service.py, src/django_app/tables/models/realtime_models.py, src/realtime/application/conversation_service.py, src/realtime/infrastructure/transcription/transcription_client_factory.py -->
Agent Chats is the page where you talk directly with an agent. One agent chat lasts from **Start Speaking** until you end it. You speak, and the agent answers with its voice in real time. You can also type your messages.

## Why you need it

Agent Chats lets you ask an agent a question without a flow. For example, a technician can ask an agent about the steps of a maintenance procedure while they work on the equipment.

## Which agents you can talk to

The page shows only the agents that have a voice model from OpenAI, ElevenLabs or Gemini. You set the voice model of an agent on the **Voice** tab of **Additional Settings**. The tab lists only the configurations that already exist in the **Voice** section of [AI models](AI-Models). See [Create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration). To find an agent in a long list, use the search field above the list.

In Agent Chats, the agent uses its surfaces for **Realtime (Voice)** and for every place. In this place, the agent cannot use MCP tools. It searches only one knowledge collection: the first one of all these surfaces.

## How it works

Click the agent in the list on the left (1). To start an agent chat, click **Start Speaking**. Before you start, you can select the microphone next to this button. After you start, you can turn on **Keyboard input** (2) and type your messages. You can also mute your microphone or end the agent chat (3).

When the agent calls a tool, the page shows the name of the tool. **Arguments** shows what the agent sent to the tool. **Output** shows the result of the tool.

<p align="center"><img src="images/agent-chat.png" width="800" alt="An agent chat on the Agent Chats page with a typed question, the answer of the agent and the Keyboard input and End conversation buttons."></p>

## Voice settings of an agent

The gear icon **Agent settings** next to an agent opens the voice settings of that agent. They include:

- **Voice Provider** and the model configuration of the provider.
- **Voice**: the voice of the agent.
- **Wake word** and **Stop word**.
- **Preferred Language**.
- **Voice recognition prompt**.

When you first select a voice model for an agent, EpicStaff sets the wake word to the name of the agent. With a wake word, the agent stays silent after you start. It answers after it hears one of the words of the wake word. This works only with an OpenAI voice configuration that has a **Transcription provider key**. With other voice configurations, the agent does not wait for the wake word. When **Wake word** is empty, the agent answers at once.

## How it works with other parts

- An [agent](Agents) appears on this page when it has a voice model.
- [Surfaces](Surfaces) decide what the agent can use while you talk with it.
- Agent Chats is different from Conversations. Conversations are website chats with visitors.

## Step-by-step instructions

- [How to talk to an agent in Agent Chats](How-to-Talk-to-an-Agent-in-Agent-Chats)
