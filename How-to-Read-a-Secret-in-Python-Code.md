<!-- page-type: how-to -->
<!-- covers: src/shared/epicstaff_secrets/, src/shared/secret_scrubber.py, src/django_app/tables/serializers/model_serializers/python_serializers.py, src/django_app/tables/services/secrets/, frontend/src/app/visual-programming/components/node-secrets-field/, frontend/src/app/user-settings-page/tools/custom-tool-editor/create-custom-tool-dialog/ -->
This page shows how the code of a **Python Node** or a custom tool reads the value of a secret.

For example, the code needs the key of the maintenance system to send a request about the printer in room 210. You keep the key in a secret, not in the code.

## Before you start

- Save the value as a secret. See [How to create a secret and change its value](How-to-Create-a-Secret-and-Change-Its-Value).
- Your role must have the **View** and **Use** permissions for **Secrets**. Without **Use**, you cannot select secrets, and code that reads secrets is read-only.
- For a **Python Node**, your role must have the **Edit** permission for **Flows**. For a custom tool, it must have the **Edit** permission for **Tools**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Read a secret in a Python node

### Steps

1. Open the flow in the flow editor.
2. Open the **Python Node**.
3. In **Secrets**, select each secret that the code reads.
4. Below the list of secrets, click **Save**.
5. In the code, call `get_secret` with the name of the secret in quotes.
6. Click **Save**.

```python
def main(request_text):
    key = get_secret("Ticket system key")
    headers = {"Authorization": "Bearer " + key}
    # Send the request with these headers to the maintenance system.
    return {"status": "ok"}
```

<p align="center"><img src="images/python-secret.png" width="800" alt="A Python node with one selected secret, a get_secret call in the code and the Save button."></p>

Result: each time the code runs, `get_secret` gives the value of the secret as text.

> Note: In the code editor of the **Python Node**, press Ctrl+Space (⌘I on macOS) to insert `get_secret` with the name of a secret.

## Read a secret in a custom tool

### Steps

1. In the sidebar, click **Tools**.
2. Click the **Custom** tab.
3. Open the custom tool.
4. In **Secrets**, select each secret that the code reads.
5. Below the list of secrets, click **Save**.
6. In the code, call `get_secret` with the name of the secret in quotes.
7. Click the save icon (✓) at the top of the dialog.

<p align="center"><img src="images/custom-tool-secret.png" width="800" alt="A custom tool with one selected secret and a get_secret call in the code."></p>

Result: each time an agent calls the tool, `get_secret` gives the value of the secret as text.

## What you must know

- You do not need an import for `get_secret`.
- The code can read only the secrets that are selected in **Secrets**. If the code names another secret in quotes, EpicStaff does not save the node or the tool. The message names the secrets that are missing.
- If the code reads a secret that is not selected, the code stops with the message `Secret '<name>' was not declared for this node.`
- If you delete a selected secret, the code cannot read it until you restore it. See [Secrets](Secrets#delete-a-secret).
- In a production installation, EpicStaff replaces the value of a secret with `[REDACTED]` when the code prints it or returns it.

For the messages, see [Secrets](Python-Code-Reference#secrets) and [Messages](Python-Code-Reference#messages) in the Python code reference.
