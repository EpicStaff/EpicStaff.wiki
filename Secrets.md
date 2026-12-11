<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/configure-models/components/secrets-section/, frontend/src/app/features/configure-models/components/add-secret-dialog/, frontend/src/app/features/configure-models/components/secret-usage-dialog/, frontend/src/app/features/configure-models/models/secret-usage.model.ts, frontend/src/app/shared/services/secrets/secrets-storage.service.ts, frontend/src/app/shared/utils/secret-name.util.ts, src/django_app/tables/models/secret_models.py, src/django_app/tables/validators/secret_name_validator.py, src/django_app/tables/services/secrets/, src/shared/epicstaff_secrets/ -->
A secret is a stored value that EpicStaff keeps hidden, for example a provider key. You save the value one time, and many parts of EpicStaff can use it.

## Why you need secrets

Models, tools and other systems need keys and passwords. With a secret, you do not write these values into a model configuration, a tool or the code of a node. You select the secret by its name. EpicStaff encrypts the value and opens it only at the moment that it is used. Nobody can see the value after you save it.

## Where you find secrets

Secrets are on the **Secrets** tab of **Settings**. The list has these columns:

- **NAME**: the name of the secret.
- **PREVIEW** (1): the last four characters of the value, after `••••`. If the value has fewer than nine characters, the column shows only `••••••••`.
- **USED BY** (2): how many items use the secret. Click the number to open **Secret Usage**. It shows the items in four groups: **Flows**, **Tools**, **Model Configurations** and **Channels**. **Channels** are voice channels and webhook triggers. To find the secrets that nothing uses, select **Unused** in the filter of **USED BY**.
- **UPDATED**: when the secret changed last.

The edit icon (3) of a secret changes its value. See [How to create a secret and change its value](How-to-Create-a-Secret-and-Change-Its-Value).

<p align="center"><img src="images/secrets.png" width="800" alt="The list of secrets with the name, preview, usage and update time of each secret."></p>

If **USED BY** shows **Used** with no number, you do not have access to the items that use the secret. A member who can create secrets, but cannot view them, sees no list.

## Which parts of EpicStaff read secrets

- A model configuration reads its provider key from a secret, in **Provider key**.
- A webhook trigger checks the requests that it gets against a secret, in **Auth Secret**.
- A **Telegram Trigger** node reads the bot key from a secret, in **Telegram bot key**.
- A voice channel reads the **Auth Token** of Twilio from a secret.
- An MCP tool sends a secret to its server, in **Auth**.
- The code of a **Python Node**, a **Webhook Trigger** node and a custom tool reads the secrets that are selected in **Secrets**. The code before and after the table of a **Classification Decision Table** node also reads secrets. The code calls `get_secret("name")`.

When code prints or returns the value of a secret, EpicStaff shows `[REDACTED]` in its place. EpicStaff also hides the values of secrets that a tool of an agent opens, in the view of the session.

## Names and values

The name of a secret can contain letters, digits, spaces, `_`, `-` and `.`. Letters of all languages are allowed. The name can have up to 128 characters and must be unique in the organization. You cannot change the name after you create the secret.

The value can have up to 8192 bytes. You can change the value with **Change value**. For this, your role needs the **Edit** permission for **Secrets**. Everything that uses the secret gets the new value. For example, EpicStaff registers the Telegram bots that use the secret again.

## Delete a secret

When you delete a secret, it moves to the [Recycle Bin](Recycle-Bin). The items that use it stop working while it is there. They work again when you restore the secret. If the secret is deleted permanently, EpicStaff also removes it from these items.

The name of a deleted secret is free again. You can create a new secret with the same name.

## How it works with other parts

- [AI models](AI-Models): each model configuration reads its provider key from a secret.
- [Tools](Tools): custom tools and MCP tools use secrets for the keys of other systems.
- [Flows](Flows): the **Python Node**, the **Webhook Trigger** node and the **Telegram Trigger** node use secrets.
- [Voice channels](Voice-Channels) keep the **Auth Token** of Twilio in a secret.
- [Roles and permissions](Roles-and-Permissions) decide who can see, create, change and use secrets.

## Step-by-step instructions

- [How to create a secret and change its value](How-to-Create-a-Secret-and-Change-Its-Value)
- [How to read a secret in Python code](How-to-Read-a-Secret-in-Python-Code)
- [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger)
- [How to start a flow from Telegram](How-to-Start-a-Flow-from-Telegram)
