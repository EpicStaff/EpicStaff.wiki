<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/webhook-trigger-node-panel/, frontend/src/app/shared/components/webhook-trigger-select/, frontend/src/app/shared/components/webhook-trigger-field/, src/webhook/app/controllers/webhook_routes.py, src/django_app/tables/models/webhook_models.py, src/crew/services/graph/nodes/webhook_trigger_node.py -->
# How to start a flow with a webhook trigger

A **Webhook Trigger** node starts the flow when another system sends a request to its address. For example, the system for maintenance requests can start the flow for each new request.

## Before you start

- Save a secret for the trigger. The other system sends this value with each request. See [How to save a provider key as a secret](How-to-Save-a-Provider-Key-as-a-Secret).
- Your role must allow you to edit flows and webhook triggers.

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Webhook Trigger**.
4. Open the new node.
5. In **Webhook Trigger**, select an existing trigger. To create one, click **Create webhook trigger**.
6. If you create a trigger, enter its **Webhook Path**.
7. In **Auth Strategy**, select **Webhook Node**.
8. In **Auth Secret**, select the secret.
9. In the code of the node, read the request from `trigger_payload`.
10. Return the values for the domain from the function `main`.
11. Drag a line from the **Webhook Trigger** node to the next node.
12. Click **Save**.
13. Copy the address of the trigger with **Copy** and give it to the people who manage the other system.

Result: when the other system sends a request to the address, EpicStaff starts a session of the flow.

## What the other system must send

- A `POST` request to the address of the trigger.
- A body that is one JSON object.
- The header `EPICSTAFF_API_KEY`, with the value of the secret.

EpicStaff refuses a request without the correct header value.

> Note: To test the node without the other system, enter an example request in **Test Input Payload** and click **Run with test payload**.

> Note: You can see and manage all webhook triggers on the **Webhook Triggers** tab of **Settings**.

> Note: You cannot change the **Auth Strategy** of an existing trigger.
