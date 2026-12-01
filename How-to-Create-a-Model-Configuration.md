<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/llm-library-header/, frontend/src/app/shared/components/llm-dialogs/model-config-dialog/, src/django_app/ai_models/data/parameter_registry.yaml -->
# How to create a model configuration

A model configuration is a saved set of settings for one model. This page shows how to create one for the **LLM** section. The **Embeddings** section works the same way.

## Before you start

- [Save the provider key as a secret](How-to-Save-a-Provider-Key-as-a-Secret).
- Your role must allow you to create model configurations.

## Steps

1. In the sidebar, click **Settings**.
2. Click the **AI Models** tab.
3. Click **Create model**.
4. Click **LLM**.
5. In **Configuration Name**, enter a name, for example "Reports – accurate".
6. In **Provider**, select the provider.
7. In **Model**, select the model.
8. In **Provider key**, select the secret with the provider key.
9. If the provider needs the address of a server, enter it in **Base URL**.
10. In the **Settings** section, change the settings of the model if necessary.
11. Click **Create configuration**.

Result: the configuration is in the **LLM** section, under its provider. Agents can use it.

> Note: **Temperature** is from 0 to 2. **Max tokens** is at least 500.

> Note: For an embedding model, **Provider key** is necessary. For the **LLM** section, it is optional, for example for a model on your own server.

> Note: To make the configuration the default for agents, select it in the **Default Models** section at the end of the tab.

## Edit a configuration

1. On the card of the configuration, click the pencil icon.
2. Change the fields.
3. Click **Save changes**.

## Delete a configuration

1. On the card of the configuration, click the close icon (×).
2. Confirm the deletion.

Result: the configuration moves to the **Recycle Bin**.
