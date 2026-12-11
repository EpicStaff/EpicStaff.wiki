<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/webhook-trigger-node-panel/, frontend/src/app/visual-programming/components/node-panels/shared/webhook-trigger-card/, frontend/src/app/shared/components/webhook-trigger-select/, frontend/src/app/shared/components/webhook-trigger-field/, frontend/src/app/shared/components/webhook-trigger-dialog/, frontend/src/app/shared/components/webhook-trigger-enabled-switch/, frontend/src/app/shared/components/webhook-legacy-url/, frontend/src/app/features/configure-models/components/webhook-triggers-section/, frontend/src/app/visual-programming/core/constants/default-node-data.ts, src/webhook/app/controllers/webhook_routes.py, src/django_app/tables/models/webhook_models.py, src/django_app/tables/services/webhook_trigger_service.py, src/crew/services/graph/nodes/webhook_trigger_node.py -->
This page shows how to start a flow when another system sends a request to the address of a webhook trigger.

A **Webhook Trigger** node uses a webhook trigger. For example, the system for maintenance requests can start the flow for each new request. Each webhook trigger has its own address. The address starts with the public address of your EpicStaff server.

## Before you start

- [Create a secret](How-to-Create-a-Secret-and-Change-Its-Value) for the trigger. The other system sends this value with each request. The value must have at least 32 characters.
- Your role must have the **Edit** and **Use** permissions for **Flows**. Without **Use**, the node menu does not show the trigger nodes.
- Your role must have the **Create** permission for **Webhooks**.
- To select the secret, your role must have the **View** and **Use** permissions for **Secrets**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Webhook Trigger**.

<p align="center"><img src="images/webhook-node-menu.png" width="800" alt="The node menu of the flow editor with Webhook Trigger."></p>

4. Open the new node.
5. Click the **Webhook Trigger** field.
6. If the webhook trigger that you need exists, select it in the list and go to step 15.
7. Click the plus icon (+) next to the search. The **Add Webhook Trigger** dialog opens.

<p align="center"><img src="images/webhook-trigger-list.png" width="650" alt="The open Webhook Trigger field with the list of triggers and the plus icon."></p>

8. In **Webhook Path**, enter a path, for example `maintenance-requests`.
9. In **Auth Strategy**, select **Webhook Node**.
10. In **Auth Secret**, select the secret.
11. In **Allowed senders**, select **Any sender** or **Only these addresses**.
12. If you selected **Only these addresses**, enter an address or a range of addresses.

<p align="center"><img src="images/add-webhook-trigger.png" width="356" alt="The dialog that creates a webhook trigger."></p>

13. To add more addresses, click **+ Add address**.
14. Click **Create**.
15. In the code of the node, write the function `main`. See [The code of the node](#the-code-of-the-node).
16. Drag a connection from the **Webhook Trigger** node to the next node.
17. In the panel of the node, click **Save**.
18. Click **Save** at the top of the flow editor.
19. Click the copy icon next to the address of the trigger.

<p align="center"><img src="images/webhook-trigger-panel.png" width="800" alt="A Webhook Trigger node with the address of its trigger."></p>

20. Give the address to the people who manage the other system.

Result: when the other system sends a request to the address, EpicStaff starts a session of the flow.

> Note: Several flows can use the same webhook trigger. Then one request starts a session in each flow that has a **Webhook Trigger** node with this trigger.

> Note: The path can contain only letters, digits, hyphens (`-`) and underscores (`_`). It must start with a letter or a digit. The form accepts more characters, but EpicStaff refuses them when you save. An organization can use each path only one time.

## The code of the node

The function `main` gets the request in `trigger_payload`. The function returns a dict. EpicStaff writes each value of the dict to the domain variable with the same name.

```python
def main(trigger_payload: dict, **kwargs):
    return {"request_text": trigger_payload["text"]}
```

In this example, the request has the field `text`. The code writes its value to the domain variable `request_text`. The next nodes read `request_text` from the domain.

Only the JSON body of the request gets to the flow. The headers of the request and its address do not. The other domain variables of the flow are in `kwargs`.

To test the node without the other system, enter an example body in **Test Input Payload**. Then click **Run with test payload**. EpicStaff starts a **Test** session with this body. To check only the code, click the run icon in the code editor. Its tooltip is **Run python code**. The result shows under the code, and no session starts.

## What the other system must send

- A `POST` request to the address of the trigger.
- A body that is one JSON object.
- The header `EPICSTAFF_API_KEY`, with the value of the secret.

## What the sender gets back

When EpicStaff accepts a request, the sender gets the answer 200 with the text `"message": "Webhook received"`. EpicStaff sends this answer before it starts the sessions. For this reason, the answer does not prove that a session started. For example, the sender gets the same answer when no flow uses the trigger. To make sure that the flow started, look at its sessions. See [Sessions](Sessions).

## When EpicStaff refuses a request

- If the address is wrong or the trigger is offline, the sender gets the error 404 (not found). No session starts.
- If the trigger accepts only some addresses and the sender is not one of them, the sender gets the error 403. EpicStaff does not check the secret of this request.
- If the header is missing or its value is wrong, the sender gets the error 401.
- If the body is not one JSON object, the sender gets the error 400.
- If EpicStaff is not ready to take requests, the sender gets the error 503. The answer asks the sender to try again after 30 seconds.

> Note: **Only these addresses** works only when EpicStaff knows the real address of the sender. If a load balancer or a tunnel is in front of EpicStaff, it must be in `NGINX_TRUSTED_PROXIES`. If it is not, EpicStaff refuses all requests. See [Behind a load balancer](How-to-Install-EpicStaff#behind-a-load-balancer).

## Take a webhook trigger offline

An offline webhook trigger starts no flow, and senders get the error 404. The trigger keeps its path, its secret and its address. When you turn it on again, the same address works again.

The **Online** switch is in three places:

- On the card of the trigger, on the **Webhook Triggers** tab of **Settings**.
- In the dialog of the trigger.
- Next to the address of the trigger, in the **Webhook Trigger** node and the **Telegram Trigger** node.

When you turn off the switch, EpicStaff asks for a confirmation. Click **Take offline**. The change applies at once, to all flows that use the trigger.

## Manage webhook triggers in Settings

The **Webhook Triggers** tab of **Settings** shows all webhook triggers of the organization. Each card shows the path of the trigger and its address in **Live URL**. **Create trigger** opens the same dialog as the plus icon in the node.

On a card, you can:

- Click the copy icon next to **Live URL** to copy the address.
- Click the edit icon (pencil) to change the trigger.
- Click **More actions**, then **View details**, to see the details of the trigger.
- Click the delete icon (×) to move the trigger to the [Recycle Bin](Recycle-Bin). Its path is free again while it is in the Recycle Bin.

You cannot change the **Auth Strategy** of an existing trigger. When you edit a trigger, leave **Auth Secret** empty to keep the current secret.

## Stop the old address of a trigger

A webhook trigger from an earlier release of EpicStaff can also have an old address. Its card then shows **Old URL still active**. The old address works until you stop it.

### Steps

1. Give the new address in **Live URL** to all systems that send requests to the trigger.
2. On the card of the trigger, click **Stop old URL**.
3. In the confirmation, click **Stop old URL**.

Result: senders that use the old address get the error 404.

> [!WARNING]
> You cannot undo **Stop old URL**. When you change the path of an old trigger, EpicStaff also stops its old address.
