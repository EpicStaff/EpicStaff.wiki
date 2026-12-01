<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/, frontend/src/app/features/agent-definitions/services/agents-page-store.service.ts, src/django_app/agents/serializers/agent_definition_serializers.py -->
# How to create an agent

## Before you start

- Create a model configuration for the agent. See [How to create a model configuration](How-to-Create-a-Model-Configuration).
- Your role must allow you to create agents.

## Steps

1. In the sidebar, click **Agents**.
2. Click **Create agent**.
3. In **Agent Name**, enter a name, for example "Inspection report reader".
4. Press Enter.
5. In **Model configuration**, select the model configuration for the agent.
6. In **About this Agent**, describe the agent for your team.
7. Under **Instructions**, click **Create Markdown**.
8. Write how the agent must work, for example "Find each defect in the report and list it with its location."
9. Give the agent tools, files or knowledge collections with a surface. See [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface).

Result: the agent is in the **Agents** section on the left side of the page. You can use it in a flow.

> Note: EpicStaff creates the agent when you press Enter in **Agent Name** or click outside the field. It saves the other fields when you leave them. The page has no save button.

> Note: You can also take the instructions from a file. Use **Extract Text from Storage** for a file in Storage, or **Extract Text from PC** for a file on your computer.

> Note: To use the agent in Agent Chats, set its voice model on the **Voice** tab of **Additional Settings**.
