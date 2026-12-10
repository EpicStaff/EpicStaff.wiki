<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/llm-library-header/, frontend/src/app/shared/components/llm-dialogs/model-config-dialog/, src/django_app/ai_models/data/parameter_registry.yaml, src/django_app/ai_models/data/catalog.json -->
This page shows how to create a model configuration, so that your agents can use a model of your provider.

A model configuration is a saved set of settings for one model. The steps are for the **LLM** section. The **Embeddings** section works the same way.

## Before you start

- [Save the provider key as a secret](How-to-Create-a-Secret-and-Change-Its-Value).
- Your role must allow you to create model configurations.

## Create a configuration

### Steps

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

> Note: For an embedding model, the menu item in step 4 is **Embedding**. The **Create** button on the header of each section also opens the dialog.

> Note: The name of the field in step 8 comes from the provider. For OCI, it is **Private key**. The provider key is optional, for example for a model on your own server.

> Note: In the **Model** list, the star of a model adds it to your favorite models. They show under **Favorites** at the top of the list. Only models of the **LLM** section have a star.

> Note: The settings depend on the model. **Set defaults** puts back the default values of the settings. A configuration in the **LLM** section also has **Timeout (seconds)** and prices in the **Pricing** section.

> Note: When the configuration has issues, **Show Issues** is at the top of the dialog. It opens the issues panel. The panel lists what is wrong with the configuration and what EpicStaff changed for the model.

> Note: The **Default Models** section at the end of the tab decides which configuration is a default model. For more information, see [AI models](AI-Models#default-models).

## Edit a configuration

### Steps

1. On the card of the configuration, click the pencil icon.
2. Change the fields.
3. Click **Save changes**.

## Delete a configuration

### Steps

1. On the card of the configuration, click the close icon (×).
2. Confirm the deletion.

Result: the configuration moves to the **Recycle Bin**. EpicStaff also removes it from the default models.
