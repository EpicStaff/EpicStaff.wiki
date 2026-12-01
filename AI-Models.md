<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/configure-models/pages/, frontend/src/app/features/configure-models/components/, frontend/src/app/features/configure-models/constants/, frontend/src/app/shared/components/llm-dialogs/model-config-dialog/, src/django_app/ai_models/, src/django_app/tables/models/secret_models.py, src/django_app/tables/models/llm_models.py -->
# AI models

An AI model is a model from a provider, for example OpenAI, that agents use to understand text and to write answers. EpicStaff does not include its own models. It connects to the models of your providers.

## Why you need them

Agents cannot work without a model. Each agent uses a model to read its task, to decide which tools to call and to write the result. For example, an agent that summarizes inspection reports sends each report to its model. Other parts of EpicStaff, for example knowledge collections and voice, also need models.

## Model configurations

A model configuration is a saved set of settings for one model. It contains:

- A name, for example "Reports – accurate".
- The provider and the model.
- The provider key, which comes from a secret.
- Settings for the model, for example **Temperature** and **Max tokens**.

You can make several model configurations for the same model, with different settings. The configurations belong to your organization.

## The AI Models tab

You manage the model configurations on the **AI Models** tab of **Settings**. The tab has a section for each type of model:

- **LLM**: the models that agents use to work on their tasks.
- **Embeddings**: the embedding models. An embedding model turns text into numbers, so that agents can search a knowledge collection.
- **Voice**: the models that agents use to talk with people in real time.
- **System One**: the System One models. A System One model answers short decision questions with a probability for each answer. Only the **Classification Decision Table** node uses it.

In each section, the configurations are grouped by provider.

## Default models

The **Default Models** section at the end of the tab sets the models that agents use when you do not select one. It has two roles, **Agent LLM** and **Agent Function Calling LLM**. Select a configuration for each role. EpicStaff saves your choice at once.

The [first model setup](How-to-Set-Up-Your-First-AI-Model) with **Quickstart** fills in these roles for you.

## Providers

The **Provider** list shows the providers that EpicStaff supports for each type of model. The recommended providers are at the top of the list.

To use a model that runs on your own server, select a provider such as **Ollama** or **vLLM** and enter the address of the server in **Base URL**. If a model is not in the list, you can type its name in the search of the **Model** field.

## Secrets

A secret is a stored value that EpicStaff keeps hidden, for example a provider key. You manage secrets on the **Secrets** tab of **Settings**.

- EpicStaff encrypts the value of a secret. After you save it, nobody can see the value again. The list shows only its last four characters.
- You cannot change a secret. To change a provider key, create a new secret.
- The **USED BY** column shows which model configurations, tools and flows use the secret.
- When you delete a secret, it moves to the **Recycle Bin**. Everything that uses it stops working until you restore it.

## How it works with other parts

- Agents use the models of the **LLM** and **Voice** sections.
- Knowledge collections use the models of the **Embeddings** section.
- [Roles and permissions](Roles-and-Permissions) decide who can see and change model configurations and secrets.

## Step-by-step instructions

- [How to set up your first AI model](How-to-Set-Up-Your-First-AI-Model)
- [How to save a provider key as a secret](How-to-Save-a-Provider-Key-as-a-Secret)
- [How to create a model configuration](How-to-Create-a-Model-Configuration)
