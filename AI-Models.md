<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/configure-models/pages/, frontend/src/app/features/configure-models/components/, frontend/src/app/features/configure-models/constants/, frontend/src/app/shared/components/llm-dialogs/model-config-dialog/, frontend/src/app/shared/components/llm-model-selector/, frontend/src/app/shared/models/llms/llm-config-selection.model.ts, src/django_app/ai_models/, src/django_app/tables/models/secret_models.py, src/django_app/tables/models/llm_models.py -->
An AI model is a model from a provider, for example OpenAI, that agents use to understand text and to write answers. EpicStaff does not include its own models. It connects to the models of your providers.

## Why you need them

Agents cannot work without a model. Each agent uses a model to read its task, to decide which tools to call and to write the result. For example, an agent that summarizes inspection reports sends each report to its model. Other parts of EpicStaff, for example knowledge collections and voice, also need models.

## Model configurations

A model configuration is a saved set of settings for one model. It contains:

- A name, for example "Reports – accurate".
- The provider and the model.
- The provider key, which comes from a secret.
- Settings for the model, for example **Temperature**.

You can make several model configurations for the same model, with different settings. The configurations belong to your organization.

## The AI Models tab

You manage the model configurations on the **AI Models** tab of **Settings**. The tab has a section for each type of model:

- **LLM**: the models that agents use to work on their tasks.
- **Embeddings**: the embedding models. An embedding model turns text into numbers, so that agents can search a knowledge collection.
- **Voice**: the voice models. An agent uses a voice model to talk with people in real time. A voice configuration has its own dialog. See [Create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration).
- **System One**: the System One models. A System One model answers short decision questions with a probability for each answer. Only the **Classification Decision Table** node uses it.

<p align="center"><img src="images/ai-models.png" width="800" alt="The AI Models tab with the LLM section open, one model configuration card and the Create model button."></p>

Each model configuration has a card (1). In each section, the configurations are grouped by provider. The **Create** button of a section adds a configuration to that section. **Create model** (2) at the top of the tab opens a menu, where you select the type of the new configuration.

## Find and check configurations

- The search field at the top of the tab finds configurations by their name or by the name of their provider.
- The **All capabilities** filter shows only one section, for example **Embeddings**.
- The **Needs review** badge on a card shows that the configuration no longer matches what EpicStaff knows about the model. For example, the model is not in the list of models any more, or a setting is out of its range. The tooltip of the badge gives the reasons. The header of each section shows how many of its configurations need review. When you edit the configuration, the issues panel lists the same reasons.
- **Select** lets you select several configurations, or all configurations of a section. Then **Delete** deletes them. You need the permission to delete model configurations.
- **View details** in the **More actions** menu of a card shows who created the configuration and who changed it last.

## Default models

The **Default Models** section at the end of the tab sets a default model for each of these features:

- **Agent LLM**: the default model of your agents.
- **Flow Assistant LLM**: the default model of the Flow Assistant.
- **Classification Decision Table LLM**: the default model of the **Classification Decision Table** node.
- **Embedding Model**: the embedding model that EpicStaff selects first when you create a knowledge collection.

<p align="center"><img src="images/default-models.png" width="800" alt="The Default Models section with a card for each default model, its model list, the plus icon and the close icon."></p>

The header of the section shows how many of the four default models are set. A model configuration that is a default model has the **Default** badge on its card.

To set a default model, select a model configuration on its card (1). EpicStaff saves your choice at once. To remove the default model, click the close icon (×) on the card (3). The plus icon (+) on the card (2) opens the dialog that creates a model configuration.

The default models belong to your organization. To change them, your role must allow you to edit model configurations. Without this permission, you can see the default models, but you cannot change them. EpicStaff hides the section while you search or filter the tab.

When you delete a model configuration, EpicStaff deletes it permanently. It does not go to the [Recycle Bin](Recycle-Bin). The agents, Flow Assistants, **Classification Decision Table** nodes and RAGs that use it lose their model. If it is a default model, EpicStaff also removes it from the default models. Then all items with **Use Default** for that default lose their model too. See [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).

The [first model setup](How-to-Set-Up-Your-First-AI-Model) with **Quickstart** fills in the default models for you.

## Use Default

An agent, the Flow Assistant and a **Classification Decision Table** node can follow a default model. For this, select **Use Default** at the top of their model list. The field then shows the default model configuration next to **Use Default**.

With **Use Default**, the item keeps no model configuration of its own. Each time it starts its work, it uses the default model that is set at that moment. When you change a default model, all items with **Use Default** use the new model. You do not have to save them again.

If no default model is set, you cannot select **Use Default**. The list then tells you to set one in **AI Models**. A new agent starts with **Use Default** when your organization has a default model for agents.

## Favorite models

In the **Model** list of a model configuration, you can mark a model with a star. After you mark a model of a provider, the list of that provider shows **Favorites** first and then **All models**. Your favorite models are only for you. Other users do not see them. You can mark only the models of the **LLM** section.

## Providers

The **Provider** list shows the providers that EpicStaff supports for each type of model. The recommended providers are at the top of the list.

To use a model that runs on your own server, select a provider such as **Ollama** or **vLLM**. Then enter the address of the server in **Base URL**. Some providers need more connection fields. See [Connection fields](How-to-Create-a-Model-Configuration#connection-fields).

For some providers, for example **Ollama** or **OpenAI**, you can also type the name of a model that is not in the list. Type it in the search of the **Model** field. Other providers, for example **Anthropic**, accept only the models of the list.

## Secrets

A model configuration reads its provider key from a secret, a stored value that EpicStaff keeps hidden. For more information, see [Secrets](Secrets).

## How it works with other parts

- Agents use the models of the **LLM** and **Voice** sections. For more information, see [Agents](Agents).
- [Knowledge collections](Knowledge-Collections) use the models of the **Embeddings** section. A Graph RAG also uses a configuration of the **LLM** section.
- [Roles and permissions](Roles-and-Permissions) decide who can see and change model configurations and secrets.

## Step-by-step instructions

- [How to set up your first AI model](How-to-Set-Up-Your-First-AI-Model)
- [How to create a secret and change its value](How-to-Create-a-Secret-and-Change-Its-Value)
- [How to create a model configuration](How-to-Create-a-Model-Configuration)
