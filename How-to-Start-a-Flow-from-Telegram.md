<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/telegram-trigger-node-panel/, frontend/src/app/visual-programming/components/telegram-trigger-editing-dialog/, frontend/src/app/shared/components/webhook-trigger-field/, src/django_app/tables/signals/telegram_signals.py, src/django_app/tables/services/telegram_trigger_service.py, src/django_app/tables/services/webhook_reachability.py, src/django_app/tables/validators/telegram_secret_token_validator.py, src/crew/services/graph/nodes/telegram_trigger_node.py -->
This page shows how to start a flow each time that a Telegram bot gets a message.

A **Telegram Trigger** node uses a Telegram bot and a webhook trigger. Telegram sends each message of the bot to the address of the webhook trigger. For example, technicians can report a defect to the bot, and the flow makes a maintenance request from the message.

## Before you start

- Get the bot key from Telegram.
- [Create a secret](How-to-Create-a-Secret-and-Change-Its-Value) with the bot key.
- Create a second secret for the webhook trigger. Its value can contain only letters, digits, `_` and `-`, and up to 256 characters.
- Make sure that the public address of your EpicStaff server starts with `https` and is reachable from the internet. EpicStaff refuses `localhost` and private addresses. If the address is wrong, EpicStaff does not save a webhook trigger for Telegram. See [What the setup tool asks](How-to-Install-EpicStaff#what-the-setup-tool-asks).
- Your role must have the **Edit** and **Use** permissions for **Flows**. Without **Use**, the node menu does not show the trigger nodes.
- Your role must have the **Create** permission for **Webhooks**.
- To select the secrets, your role must have the **View** and **Use** permissions for **Secrets**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Telegram Trigger**.

<p align="center"><img src="images/telegram-node-menu.png" width="800" alt="The node menu of the flow editor with Telegram Trigger."></p>

4. Open the new node.
5. In **Trigger Name**, enter a name for the node.
6. In **Telegram bot key**, select the secret with the bot key.
7. Click the **Webhook Trigger** field.

<p align="center"><img src="images/telegram-trigger-panel.png" width="800" alt="The panel of a new Telegram Trigger node with its name, the bot key and the webhook trigger."></p>

8. If the webhook trigger that you need exists, select it in the list and go to step 14.
9. Click the plus icon (+) next to the search. The **Add Webhook Trigger** dialog opens.
10. In **Webhook Path**, enter a path, for example `defect-reports`.
11. In **Auth Strategy**, select **Telegram Node**.
12. In **Auth Secret**, select the second secret.
13. Click **Create**.

<p align="center"><img src="images/telegram-add-webhook.png" width="449" alt="The Add Webhook Trigger dialog with a path, the Telegram Node auth strategy and a secret."></p>

14. Under **Fields for output in results**, click **Editing**.
15. In the **Editing Fields** dialog, select the check box of each field that the flow needs.
16. For each selected field, enter a domain variable in **ASSIGNED NAME**.
17. Click the confirm icon (✓).

<p align="center"><img src="images/telegram-editing-fields.png" width="800" alt="The Editing Fields dialog with the text field selected and its assigned name."></p>

18. Drag a connection from the **Telegram Trigger** node to the next node.
19. Click **Save**.

Result: EpicStaff registers the bot with Telegram, at the address of the webhook trigger. When the bot gets a message, EpicStaff starts a session of the flow.

> Note: The path of the trigger can contain only letters, digits, hyphens (`-`) and underscores (`_`). It must start with a letter or a digit.

> Note: In **Allowed senders** of the trigger, **+ Add Telegram** adds the published addresses of Telegram. With **Only these addresses** and only this entry, the trigger accepts requests only from Telegram.

## What a message gives the flow

The node copies each selected field to its domain variable. The fields are in two groups: **Message items** and **Callback query items**. If a message does not have a selected field, the variable of that field is empty. For the meaning of each field, follow the link "Click here" under **Fields for output in results**. It opens the documentation of Telegram.

To test the node without Telegram, enter an example message in **Test Input Payload**. Then click **Run with test payload**.

## Telegram registration

**Telegram registration** in the node shows where Telegram sends the messages of the bot. Click **Check** to ask Telegram again.

A bot sends its messages to one address only. If Telegram sends the messages of the bot to a different address, **Telegram registration** tells you. Click **Register** to send the messages of the bot to this node. The other address then gets no more messages.

If you change the bot key or the webhook trigger of the node and save the flow, EpicStaff moves the bot to the new address. If you delete the node, EpicStaff removes the registration of the bot.

If the bot cannot be registered, **Telegram registration** shows the problem and how to fix it. For example, the webhook trigger is offline or in the Recycle Bin, or Telegram rejected the bot key.

For more information about webhook triggers, see [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger).
