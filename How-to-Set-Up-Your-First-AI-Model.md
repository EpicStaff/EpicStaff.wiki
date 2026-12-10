<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/quickstart-section/, frontend/src/app/features/configure-models/pages/settings-page/, src/django_app/tables/services/quickstart_service.py -->
This page shows how to set up the models of one provider in one step, so that your agents can start to work.

The **Quickstart** tab of **Settings** creates the model configurations for you. It uses the provider key that you enter.

## Before you start

- Get a provider key from your provider, for example from OpenAI.
- Your role must allow you to create model configurations. If you do not see the **Quickstart** tab, ask an administrator.

## Steps

1. In the sidebar, click **Settings**.
2. Click the **Quickstart** tab.
3. In **Recommended Provider**, select your provider.
4. In **Provider key**, enter the provider key.
5. Click **Activate**.
6. When EpicStaff shows "Quickstart successfully activated", click **Review default models**.
7. In the **Default Models** section, make sure that each default model has a model configuration.

Result: EpicStaff has model configurations for this provider. They are the default models for agents, the Flow Assistant, the **Classification Decision Table** node and new knowledge collections.

> Note: The **Recommended Provider** list shows only the providers that Quickstart supports: OpenAI, Gemini, Cohere and Mistral.

> Note: Quickstart fills in only the default models that are empty. If other default models are already set, EpicStaff shows **Update default models?**. The **Update default models** button replaces them with the models of Quickstart, after you confirm.
