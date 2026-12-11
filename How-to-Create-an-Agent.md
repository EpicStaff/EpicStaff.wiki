<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/, frontend/src/app/features/agent-definitions/services/agents-page-store.service.ts, frontend/src/app/shared/models/llms/llm-config-selection.model.ts, src/django_app/agents/serializers/agent_definition_serializers.py -->
This page shows how to create an agent with a model and instructions, so that you can use it in a flow.

## Before you start

- Your organization must have a default model for agents, or a model configuration for the agent. See [How to create a model configuration](How-to-Create-a-Model-Configuration).
- Your role must allow you to create agents.

## Steps

1. In the sidebar, click **Agents**.
2. Click **Create agent**.

<p align="center"><img src="images/agents-create-button.png" width="800" alt="The Agents page with the Create agent button."></p>

3. In **Agent Name**, enter a name, for example "Inspection report reader". The name must be unique in your organization.
4. Press Enter.
5. If the agent must use a model other than the default model for agents, select its model configuration in **Model configuration**.
6. Optional: in **Fallback LLM**, select a fallback model.
7. In **About this Agent**, describe the agent for your team.
8. Under **Instructions**, click **Create Markdown**.

<p align="center"><img src="images/create-agent-page.png" width="800" alt="The page of a new agent with its name, the model configuration and the Create Markdown buttons for instructions."></p>

9. Write how the agent must work, for example "Find each defect in the report and list it with its location."
10. Give the agent tools, files or knowledge collections with a surface. See [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface).

Result: the agent is in the **Agents** section on the left side of the page. You can use it in a flow.

> Note: EpicStaff creates the agent when you press Enter in **Agent Name** or click outside the field. It saves the other fields when you leave them. The page has no save button.

> Note: If your organization has no default model for agents, you cannot select **Use Default**. For more information, see [AI models](AI-Models#default-models).

> Note: You can also take the instructions from a file. **Extract Text from Storage** takes the text from a file in Storage. **Extract Text from PC** takes it from a file on your computer.

> Note: For a Claude model from Anthropic, Bedrock, Vertex AI or Azure AI, the **Advanced** tab of **Additional Settings** has **Prompt Caching**. For more information, see [Agents](Agents#additional-settings).

> Note: An agent needs a voice model for Agent Chats. The voice model is on the **Voice** tab of **Additional Settings**. The tab shows only existing voice configurations. See [Create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration).
