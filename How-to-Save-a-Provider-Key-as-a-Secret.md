<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/secrets-section/, frontend/src/app/features/configure-models/components/add-secret-dialog/, src/django_app/tables/serializers/model_serializers/secret_serializers.py, src/django_app/tables/models/secret_models.py -->
# How to save a provider key as a secret

A model configuration does not take a provider key directly. It uses a secret that contains the key. Save the key as a secret first.

## Before you start

- Get the provider key from your provider, for example from OpenAI.
- Your role must allow you to create secrets.

## Steps

1. In the sidebar, click **Settings**.
2. Click the **Secrets** tab.
3. Click **Create secret**.
4. In **Name**, enter a name for the secret, for example "OpenAI provider key – reports".
5. In **Value**, paste the provider key.
6. Click **Create secret**.

Result: the secret is in the list. The **PREVIEW** column shows only the last four characters of the key.

> Note: The name must be unique in the organization. It cannot contain these characters: `< > " ' & \`.

> Note: You cannot see or change the value after you save it. To use a new key, create a new secret and select it in the model configurations.
