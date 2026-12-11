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

- **Voice**: the voice model of the agent and its voice. The agent needs a voice model for [Agent Chats](Agent-Chats). You select the provider in **Voice Provider**, and then the model configuration of that provider. The list shows only existing configurations. See [Create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration).
- **Execution**: limits for the work of the agent. See [Limits of an agent](#limits-of-an-agent).
- **Advanced**: the **Prompt Caching** switch.

Prompt caching is only for Claude models from Anthropic, Bedrock, Vertex AI or Azure AI. Claude keeps the unchanged start of the prompts of the agent for five minutes, so the next calls cost less. The first call costs 25% more for the input. A repeated call within five minutes costs 5–10% of the input price. Prompt caching does not change the answers. EpicStaff shows the **Advanced** tab only when the main model or the fallback model of the agent can use prompt caching. When you change the agent to a model without prompt caching, the tab is hidden and prompt caching is off.

Unlike the page of the agent, the dialog does not save each change. Click **Save changes** to save the settings of all tabs.

## Limits of an agent

The **Execution** tab of **Additional Settings** has these limits. A new agent starts with the default values.

| Setting | What it limits | Range | Default |
|---|---|---|---|
| **Maximum Iterations** | The number of iterations of the agent before it stops. | 1–90 | 15 |
| **Maximum Execution Time (minutes)** | The time that the agent works before it stops. | 1–30 | 10 |
| **Maximum Requests Per Minute (RPM)** | The number of requests to the model in one minute. | 1–240 | 30 |
| **Maximum Retry Limit** | How many times the agent tries a failed request again. | 0–10 | 3 |
| **Schema Max Retries** | How many times the agent tries again when its answer does not match the necessary structure. | 0–20 | 2 |
| **Maximum Tool Calls** | The number of tool calls that the agent can make. | 1–300 | 15 |
| **Tool Timeout (seconds)** | How long the agent waits for the result of one tool call. | 10–1800 | 300 |
| **Maximum Consecutive Failures** | The number of failed tool calls in a row before the agent stops. | 1–20 | 3 |

## The Agents page

The left side of the page has three sections:

- **Agents** (1): your agents. You can put them in groups. **Create group** in the menu of the list or of an agent makes a group. **Move to group** in the menu of an agent puts the agent into a group. It shows when at least one group exists. **Rename** and **Ungroup** in the menu of a group change it. The filter icon above the list hides sections. Its tooltip is **Filter branches**.
- **Shared Surfaces** (2): the surfaces that many agents can use.
- **Storage** (2): the files of your organization.

Click an agent to see and edit it. The menu of an agent (3) has these items:

- **Duplicate**: makes a copy of the agent, for example "Inspection report reader #2". If the agent has its own surfaces, you also need the **Create** permission for **Surfaces**.
- **View details**: shows who created the agent and who changed it last.
- **Export**: saves the agent to an export file.
- **Delete**: moves the agent and its agent surfaces to the [Recycle Bin](Recycle-Bin). The delete takes the agent out of all Agent Nodes, Task Nodes and voice channels. A restore does not put it back into them. See [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).

<p align="center"><img src="images/agents-page.png" width="800" alt="The Agents page with the Agents, Shared Surfaces and Storage sections on the left and the menu of an agent open."></p>

The menu of the **Agents** section has **Import**, to add agents from an export file, and **Export…**, to export agents.

## How it works with other parts

- An agent gets tools, files and knowledge collections only through [surfaces](Surfaces).
- In a flow, the **Agent Node** and the **Task Node** use agents. Each task is one piece of work for the agent. In the agent list of these nodes, the arrow icon **Open agent in new tab** opens the agent on the **Agents** page.
- In [Agent Chats](Agent-Chats), you talk with an agent by voice or type your messages.

## Step-by-step instructions

- [How to create an agent](How-to-Create-an-Agent)
- [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface)
- [How to talk to an agent in Agent Chats](How-to-Talk-to-an-Agent-in-Agent-Chats)
