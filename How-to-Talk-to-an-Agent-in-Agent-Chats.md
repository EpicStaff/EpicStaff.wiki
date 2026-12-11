<!-- page-type: how-to -->
<!-- covers: frontend/src/app/pages/chats-page/, src/realtime/application/conversation_service.py -->
This page shows how to talk with an agent in Agent Chats, with your voice or with typed messages.

## Before you start

- [Create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration) in the **Voice** section of **AI Models**.
- Select the voice configuration on the **Voice** tab of **Additional Settings** of the agent.
- Your computer must have a microphone.

## Steps

1. In the sidebar, click **Agent Chats**.
2. In the list on the left, click the agent.
3. If your computer has more than one microphone, select the microphone next to **Start Speaking**.
4. Click **Start Speaking**.

<p align="center"><img src="images/agent-chat-start.png" width="800" alt="The Agent Chats page with an agent selected, the microphone list and Start Speaking."></p>

5. If your browser asks for the microphone, allow it.
6. Speak to the agent.
7. If the agent does not answer, say its wake word. See [Voice settings of an agent](Agent-Chats#voice-settings-of-an-agent).
8. To type a message, click the keyboard icon **Keyboard input**.
9. Enter the message in **Enter your message...**.
10. Press Enter.
11. To end the agent chat, click **End conversation**.

Result: the agent answers you, and the page shows the messages of the agent chat.

<p align="center"><img src="images/agent-chat-steps.png" width="800" alt="An agent chat on the Agent Chats page with a typed question, the answer of the agent and the Keyboard input and End conversation buttons."></p>

> Note: **Keyboard input** shows only after you click **Start Speaking**. Shift+Enter starts a new line in the message. The **Send message** button also sends it.

> Note: If the agent has a wake word, a typed message also needs it. For example, enter "Maintenance helper, the printer in room 210 shows error E-05."

> Note: While you talk, you can turn off your microphone with **Mute microphone**.

> Note: If the list of agents is empty, no agent has a voice model yet.
