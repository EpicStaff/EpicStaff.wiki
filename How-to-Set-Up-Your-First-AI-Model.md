<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/quickstart-section/, frontend/src/app/features/configure-models/pages/settings-page/, src/django_app/tables/services/quickstart_service.py -->
# How to set up your first AI model

Agents need an AI model to work. The **Quickstart** tab of **Settings** sets up models from one provider in one step. It uses the provider key that you enter.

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
7. In the **Default Models** section, make sure that each entry has a model configuration.

Result: EpicStaff has model configurations for this provider. They are the default models of your agents.

> Note: The **Recommended Provider** list shows only the providers that Quickstart supports: OpenAI, Gemini, Cohere and Mistral.

> Note: If you activate Quickstart again with a different key or provider, EpicStaff asks if it must replace the default models with the new ones.
