<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/llm-library-header/, frontend/src/app/features/configure-models/components/llm-library-card/, frontend/src/app/shared/constants/token-price.constants.ts, frontend/src/app/shared/components/llm-dialogs/model-config-dialog/, frontend/src/app/features/configure-models/components/realtime-config-dialog/, frontend/src/app/features/configure-models/components/realtime-config-form/, src/django_app/ai_models/data/parameter_registry.yaml, src/django_app/ai_models/data/catalog.json, src/django_app/ai_models/services/delete_services/ -->
This page shows how to create a model configuration, so that your agents can use a model of your provider.

A model configuration is a saved set of settings for one model. The first procedure is for the **LLM** section. The **Embeddings** section works the same way. The **Voice** section has its own dialog. See [Create a voice configuration](#create-a-voice-configuration).

## Before you start

- [Save the provider key as a secret](How-to-Create-a-Secret-and-Change-Its-Value).
- Your role must have the **Create** permission for **LLM Configs**. The built-in role **Editor** does not have it.
- To select the provider key, your role must have the **View** and **Use** permissions for **Secrets**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Create a configuration

### Steps

1. In the sidebar, click **Settings**.
2. Click the **AI Models** tab.
3. Click **Create model**.
4. Click **LLM**. For an embedding model, click **Embedding**.

<p align="center"><img src="images/create-model-menu.png" width="800" alt="The AI Models tab of Settings with the Create model menu open."></p>

5. In **Configuration Name**, enter a name, for example "Reports – accurate".
6. In **Provider**, select the provider.
7. In **Model**, select the model.
8. In **Provider key**, select the secret with the provider key. For OCI, the name of this field is **Private key**.

<p align="center"><img src="images/add-llm-configuration.png" width="533" alt="The dialog that adds an AI model configuration, with a name, the provider, the model and the secret with the provider key."></p>

9. In the **Connection** section, fill in the fields of your provider. See [Connection fields](#connection-fields).
10. In the **Settings** section, change the settings of the model if necessary.
11. Click **Create configuration**.

<p align="center"><img src="images/llm-configuration-settings.png" width="386" alt="The Header Configuration and the Settings section of the dialog, with the Create configuration button."></p>

Result: the configuration is in the **LLM** section, under its provider. Agents can use it.

> Note: The **Create** button on the header of each section also opens the dialog. The **Default Models** section at the end of the tab decides which configuration is a default model. See [AI models](AI-Models#default-models).

### Connection fields

The fields of the **Connection** section depend on the provider. The provider key is optional, for example for a model on your own server.

| Provider | Fields in the **Connection** section |
|---|---|
| Azure | **Base URL** (necessary), **API version**, **Deployment name** |
| Azure AI | **Base URL** (necessary), **API version** |
| Databricks, Hosted vLLM | **Base URL** (necessary) |
| watsonx | **Base URL** (necessary), **Project ID**, **Space ID** |
| OCI | **Region**, **User OCID**, **Key fingerprint**, **Tenancy OCID** and **Compartment OCID** (all necessary), **Base URL** |
| Bedrock, AWS SageMaker | **AWS access key ID**, **AWS secret access key**, **AWS session token**, **AWS region**, **Base URL** |
| Vertex AI | **Project**, **Location**, **Base URL** |
| All other providers | **Base URL**: the address of the server, for example for Ollama or vLLM on your own server |

**Header Configuration** is at the end of the section. **Add Header** adds an HTTP header that EpicStaff sends with each request to the provider, for example for a proxy.

### Other fields of the dialog

- **Model**: the star of a model adds it to your favorite models. They show under **Favorites** at the top of the list. Only models of the **LLM** section have a star. For some providers, you can also type the name of a model that is not in the list. Then the field shows "Not listed? Type the model's name in the search and pick it."
- **Timeout (seconds)**: how long EpicStaff waits for an answer of the model. Only the **LLM** section has it.
- **Settings**: the settings depend on the model. **Set defaults** puts back the default values.
- **Pricing**: the prices of the model, only in the **LLM** section. Fill in both prices or leave both empty. When they are empty, EpicStaff uses the published prices of the provider. Set them, for example, for a model on your own server. EpicStaff counts the cached input tokens at the input price. So the cost that EpicStaff shows does not include the cache discounts of the provider.
- **Show Issues**: shows at the top of the dialog when the configuration has issues. It opens the issues panel. The panel lists what is wrong with the configuration and what EpicStaff changed for the model.

## Create a voice configuration

An agent needs a configuration from the **Voice** section to talk in [Agent Chats](Agent-Chats) and in [voice channels](Voice-Channels).

### Steps

1. In the sidebar, click **Settings**.
2. Click the **AI Models** tab.
3. Click **Create model**.
4. Click **Voice**.
5. In **Configuration Name**, enter a name, for example "Workshop voice".
6. Under **Provider**, click **OpenAI**, **ElevenLabs** or **Gemini**.
7. In **Provider key**, select the secret with the provider key.
8. In **Model Name**, keep the model that EpicStaff entered, or enter another model of the provider.
9. Fill in the optional fields of the provider. See the table below.
10. Click **Create configuration**.

<p align="center"><img src="images/voice-configuration.png" width="386" alt="The Create Voice Configuration dialog with a name, the provider, the provider key, the model name and the optional fields."></p>

Result: the configuration is in the **Voice** section, under its provider. You can select it on the **Voice** tab of the [additional settings](Agents#additional-settings) of an agent.

| Provider | Optional fields |
|---|---|
| **OpenAI** | **Base URL (optional)**: the address of your own server. Leave it empty to use the server of OpenAI. **Transcription Model**. **Transcription provider key**: a separate provider key for speech recognition. The [wake word](Agent-Chats#voice-settings-of-an-agent) of an agent works only with this key. **Voice Recognition Prompt**: a text that helps the speech recognition. |
| **ElevenLabs** | **Language**: the code of the language, for example `en`, `de` or `fr`. |
| **Gemini** | **Voice Recognition Prompt**: a text that helps the speech recognition. |

> Note: The dialog saves a configuration without a provider key, but an agent cannot talk with it.

> Note: After you create the configuration, you cannot change its provider.

## Edit a configuration

### Steps

1. On the card of the configuration, click the pencil icon.

<p align="center"><img src="images/model-card-edit.png" width="700" alt="The card of a configuration with the pencil icon."></p>

2. Change the fields.
3. Click **Save changes**.

<p align="center"><img src="images/model-edit.png" width="800" alt="The dialog that edits an AI model configuration, with the Save changes button."></p>

Result: EpicStaff saves the changed configuration.

## Delete a configuration

> [!WARNING]
> EpicStaff deletes the configuration permanently. You cannot restore it. The agents, Flow Assistants, **Classification Decision Table** nodes and RAGs that use it lose their model. If it is a default model, all items with **Use Default** for that default also lose their model.

### Steps

1. On the card of the configuration, click the close icon (×).
2. Confirm the deletion.

<p align="center"><img src="images/model-delete.png" width="800" alt="The dialog that confirms the deletion of a configuration, with the places where it is used."></p>

Result: the configuration is not on the **AI Models** tab. It is not in the **Recycle Bin**.

> Note: Before the delete, the dialog lists the agents, flows and knowledge collections that use the configuration. For more information, see [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).
