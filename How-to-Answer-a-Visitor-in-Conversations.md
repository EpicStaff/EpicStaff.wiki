<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/chat/components/chat-thread-composer/, frontend/src/app/features/chat/utils/conversation-actions.util.ts, frontend/src/app/features/chat/services/chat-conversation-actions.service.ts -->
This page shows how an operator takes over a website chat from the bot and answers the visitor.

## Before you start

- Your role must have the **Use** permission for **Conversations**.

## Steps

1. In the sidebar, click **Conversations**.
2. On the **Inbox** tab, open a website chat in **Waiting for a person**.
3. Click **Take over**.
4. Enter your answer in **Type a message…**.
5. Click **Send**.
6. When you have answered the question, click **Resolve**.

Result: the website chat moves to **Closed**. The next message of the visitor starts a new website chat.

<p align="center"><img src="images/conversation-answer-steps.png" width="800" alt="An operator answers a visitor in the conversations of a desk: the website chat in In progress, the message field, Send and Resolve."></p>

> Note: On an **Ongoing** desk, the button is **Done** instead of **Resolve**. The bot takes the website chat back, and it stays open. **Close conversation** closes it. Then the next message of the visitor starts a new website chat, and you cannot open the closed one again.

> Note: On a **Support** desk, you can give the website chat back to the bot before you answer. Use **Hand Back to Bot** in the menu (⋯) of the website chat.

> Note: **Mine** shows only the website chats that you took over.

> Note: To set the name that visitors see on your answers, open **Operator name** on the desk.
