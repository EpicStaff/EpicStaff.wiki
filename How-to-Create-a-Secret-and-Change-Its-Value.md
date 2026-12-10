<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/secrets-section/, frontend/src/app/features/configure-models/components/add-secret-dialog/, frontend/src/app/shared/utils/secret-name.util.ts, src/django_app/tables/serializers/model_serializers/secret_serializers.py, src/django_app/tables/models/secret_models.py, src/django_app/tables/validators/secret_name_validator.py -->
This page shows how to save a value as a secret, for example a provider key, and how to change the value later.

Model configurations, webhook triggers and other parts of EpicStaff do not take these values directly. They use a secret that contains the value. For more information, see [Secrets](Secrets).

## Create a secret

### Before you start

- Get the value that you want to keep. For example, get the provider key from your provider. For a webhook trigger, agree on a value with the people who manage the other system.
- Your role must allow you to create secrets.

### Steps

1. In the sidebar, click **Settings**.
2. Click the **Secrets** tab.
3. Click **Create secret**.
4. In **Name**, enter a name for the secret, for example "OpenAI provider key - reports" or "Maintenance system webhook".
5. In **Value**, paste the value.
6. Click **Create secret**.

Result: the secret is in the list. The **PREVIEW** column shows at most the last four characters of the value.

> Note: The name can contain only letters, digits, spaces, `_`, `-` and `.`. It must be unique in the organization.

> Note: A webhook trigger for Telegram needs a value with only letters, digits, `_` and `-`, and up to 256 characters. Telegram sets this rule.

## Change the value of a secret

You cannot see the old value, but you can replace it. Everything that uses the secret gets the new value. You cannot change the name of a secret.

### Before you start

- Your role must have the **Edit** permission for **Secrets**.

### Steps

1. In the sidebar, click **Settings**.
2. Click the **Secrets** tab.
3. In the row of the secret, click the edit icon (pencil). The **Change value** dialog opens.
4. In **Value**, paste the new value.
5. Click **Save**.

Result: the **UPDATED** column shows the time of the change. The **PREVIEW** column shows at most the last four characters of the new value.
