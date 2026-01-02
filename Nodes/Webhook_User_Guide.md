# 🚀 Webhook User Guide

This guide explains how to use Webhook Triggers to start your [[flows|About-Flows]] from external applications or services.

## What is a Webhook Trigger?

A Webhook Trigger provides a unique, public URL for one of your flows. When any external application (like Stripe, GitHub, or a custom script) sends data (via an `HTTP POST` request) to this URL, it instantly triggers your flow to run.

The `WebhookTriggerNode` is a special node you add to your flow. It serves two purposes:
1.  **It's the Link:** The node's unique ID is used in the public URL to identify which flow to run.
2.  **It's the Processor:** It acts as the starting point of your flow and runs Python code to process, validate, or transform the incoming data before passing it to the rest of your workflow.

## How to Set Up Your Webhook

The process involves five main steps:
1.  **Get Ngrok key** from official website ([learn more](<https://ngrok.com/>)).
2.  **Provide Ngrok key to system** via .env file.
3.  **In the Flow Editor:** Add and configure the `WebhookTriggerNode`.
4.  **Get Your Public Webhook URL** into external service.
5.  **Send Data to the URL** and process it inside EpicStaff flow.

---
### Step 1: Get Ngrok key

1. Go to ngrok [website](<https://ngrok.com/>)
    1.1. If you are using it first time, you will need to **sign up**. 
    1.2. If you already have an account, use **log in** option
2. Go to [dashboard](https://dashboard.ngrok.com/get-started/setup/) page.
3. Look for **ngrok config add-authtoken Here-Is-Your-Ngrok-Key** line. Copy the key.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/webhook_1.png)

### Step 2: Provide Ngrok key to system

Set up webhooks by following next steps:
1. Open file <your_path_to_epicstaff_repositry>/EpicStaff/src/.env
2. Find line **WEBHOOK_AUTH=""**
3. Provide your **ngrok** key inside ""

If you are building system for the first time, use next command:
*assuming that you are at /EpicStaff/src*
```
docker compose up --build
```

If you are making changes to already launched system, you will need to rebuild webhook image. 

*assuming that you are at /EpicStaff/src*
```
docker stop webhook
cd ../webhook && docker compose build webhook
cd ../src && docker compose up
```
Performing these steps will allow you to use webhook node.

### Step 3: Add and Configure the WebhookTriggerNode

1.  Open the flow you want to trigger.
2.  From the node menu, find and drag a **`WebhookTriggerNode`** onto your canvas.
3.  **This node must be set as the entrypoint (start/beginning) for your flow.**
4.  Select the node to configure its built-in Python code.
5.  Connect the `WebhookTriggerNode` to the next node in your workflow (e.g., an 'Project Node' or a 'Python Node') More info about nodes [[here|About-Nodes]].

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/webhook_2.png)

#### Understanding the Node's Python Code

The Python code inside the `WebhookTriggerNode` is designed to process the data sent to your webhook.

* **Receiving Data:** The JSON data from your `POST` request is automatically passed into your code in a variable named `trigger_payload`. For example, if an external service sends `{"customer_name": "Jane", "amount": 100}`, your code can access `trigger_payload["customer_name"]`.

* **Returning Data:** Your code **must** return a Python dictionary. This dictionary will become the new set of flow variables for all subsequent nodes.

**Example Code:**

Imagine you receive the following JSON payload:
`{"user": "alex", "event_type": "new_order", "item_id": "prod_123"}`

Your `WebhookTriggerNode`'s Python code could be:

```
def main(trigger_payload):
# The 'inputs' variable holds the JSON payload
    user_name = trigger_payload.get("user", "guest")
    event = trigger_payload.get("event_type", "unknown")
# You can process the data
    processed_message = f"Processing {event} for user {user_name}."
# The returned dictionary REPLACES the flow variables
    return {
    "message_for_llm": processed_message,
    "product_code": trigger_payload.get("item_id"),
    "original_payload": trigger_payload
}
```
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/webhook_3.png)

### Step 4: Get Your Public Webhook URL
The webhook service generates a unique public URL for you. You need to combine this Base URL with your Trigger ID.

Find your Base URL: The public-facing URL for the webhook service is logged to the console when the service starts. It will look something like this:

🌐 Tunnel endpoint is: [https://your-unique-subdomain.ngrok-free.dev/webhooks/](https://your-unique-subdomain.ngrok-free.dev/webhooks/)<custom_id>/
Your Base URL is https://your-unique-subdomain.ngrok-free.dev.

Find your Trigger ID: This is the ID of the WebhookTriggerNode you created in Step 2. You can find this by checking the node's details in the flow editor or via the API.

Combine them: Your final, public webhook URL will be:[Base URL]/webhooks/[Trigger ID]/

### Example:

Base URL: https://your-unique-subdomain.ngrok-free.dev

Trigger ID: 1

Final URL: https://your-unique-subdomain.ngrok-free.dev/webhooks/1/

### Step 5: Send Data to the URL
You can now configure your external service to send an HTTP POST request with a JSON body to your final URL.

You can use a simple curl command from your terminal to test it:

#### Replace with your actual URL and desired JSON data
```
curl -X POST "https://your-unique-subdomain.ngrok-free.dev/webhooks/1" \
-H "Content-Type: application/json" \
-d "{\"event\": \"test\", \"user\": \"test_user\"}"
```
If successful, this will immediately start your flow, and the `WebhookTriggerNode` will execute its Python code on the `{"event": "test", "user": "test_user"}` data.