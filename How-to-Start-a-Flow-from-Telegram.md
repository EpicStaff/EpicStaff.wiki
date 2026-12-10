<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/telegram-trigger-node-panel/, frontend/src/app/visual-programming/components/telegram-trigger-editing-dialog/, frontend/src/app/shared/components/webhook-trigger-field/, src/django_app/tables/signals/telegram_signals.py, src/django_app/tables/services/telegram_trigger_service.py, src/django_app/tables/services/webhook_reachability.py, src/django_app/tables/validators/telegram_secret_token_validator.py, src/crew/services/graph/nodes/telegram_trigger_node.py -->
This page shows how to start a flow each time that a Telegram bot gets a message.

A **Telegram Trigger** node uses a Telegram bot and a webhook trigger. Telegram sends each message of the bot to the address of the webhook trigger. For example, technicians can report a defect to the bot, and the flow makes a maintenance request from the message.

## Before you start

- Get the bot key from Telegram.
- [Create a secret](How-to-Create-a-Secret-and-Change-Its-Value) with the bot key.
- Create a second secret for the webhook trigger. Its value can contain only letters, digits, `_` and `-`, and up to 256 characters.
- Make sure that the public address of your EpicStaff server starts with `https`. If it does not, EpicStaff does not save a webhook trigger for Telegram. See [How to install EpicStaff](How-to-Install-EpicStaff).
- Your role must allow you to edit flows and to create webhook triggers.

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Telegram Trigger**.
4. Open the new node.
5. In **Trigger Name**, enter a name for the node.
6. In **Telegram bot key**, select the secret with the bot key.
7. Click the **Webhook Trigger** field.
8. If a webhook trigger for Telegram exists, select it in the list and go to step 14.
9. Click the plus icon (+) next to the search. The **Add Webhook Trigger** dialog opens.
10. In **Webhook Path**, enter a path, for example `defect-reports`.
11. In **Auth Strategy**, select **Telegram Node**.
12. In **Auth Secret**, select the second secret.
13. Click **Create**.
14. Under **Fields for output in results**, click **Editing**.
15. In the **Editing Fields** dialog, select the check box of each field that the flow needs.
16. For each selected field, enter a domain variable in **ASSIGNED NAME**.
17. Click the confirm icon (✓).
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

A bot sends its messages to one address only. If the bot is registered at a different address, **Telegram registration** tells you. Click **Register** to send the messages of the bot to this node. The other address then gets no more messages.

If you change the bot key or the webhook trigger of the node and save the flow, EpicStaff moves the bot to the new address. If you delete the node, EpicStaff removes the registration of the bot.

For more information about webhook triggers, see [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger).
