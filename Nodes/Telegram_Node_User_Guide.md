# 🚀 Telegram Trigger Node User Guide

This guide explains how to use Telegram Node to start your [[flows|About-Flows]] by sending message to telegram bot.

---

### **Configuration Fields**

When you add a Telegram Trigger Node, you’ll see these fields:

| Field | What it does |
| ----- | ----- |
| Trigger name | A unique name for this node inside the flow (helps you identify it) |
| Telegram bot key | Key that used in telegram bot that have to trigger flow |
| Webhook | Ngrok webhook. Needs to be set up by providing key in .env file |
| Fields for output in results | Mock data from telegram bot API |

---

### **Setting up node**

#### **Step 1: Set up Nrgok Tunnel**
1.  **Get Ngrok key** from official website ([learn more](<https://ngrok.com/>)).
2.  **Provide Ngrok key to system** via .env file.


#### **Step 2: Set up telegram bot**
You need to create ([Telegram bot](<https://core.telegram.org/bots>)) that will be used to trigger flows.

#### **Step 3: Set up Telegram Trigger node**
1. **Create node** in your flow
2. Provide **Telegram bot key** into node
3. Select **Fields for output** that will be stored as variables after node execution

Fields for output will mock data from Telegram API. You can learn more ([here](<https://core.telegram.org/bots/api#available-types>)) it.
Variable can be saved only if checbox in front of it is checked and variable path provided. Unchecked variables or variables without path won't be saved.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/tg_node.png)

You can find a detailed explanation about variables here: [Variables](<../wiki/About-Variables>)

#### **Step 4: Run flow by Telegram Trigger**
1. Implement **flow logic** that will be executed after Telegram Trigger
2. **Ensure** that Telegram Bot is running
3. Send any messge to Telegram Bot

If successful, this will immediately start your flow, and the `Telegram Trigger Node` will save all selected variables for further use.