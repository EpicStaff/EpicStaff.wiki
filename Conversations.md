<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/chat/, src/chat/, scripts/envtool.py -->
Conversations puts a flow on a website as a website chat. A bot answers the visitors of the website. When a visitor needs a person, an operator from your organization can take over.

## Why you need it

Many questions come again and again. For example, the employees of a site ask the IT support team about the status of a request or how to order equipment. A bot answers these questions at any time. When the bot cannot help, an operator takes over the website chat on the same page.

## Before it is available

Conversations is an optional feature. The person who installs EpicStaff turns it on with the setup tool. See [How to install EpicStaff](How-to-Install-EpicStaff). When the feature is off, the sidebar has no **Conversations** item.

## Desks

A desk is one setup inside Conversations. For example, one desk for the IT support team and another for the equipment store of a site. Each desk has:

- A flow that answers as the bot. The **Start** node of the flow must have the variables `chat_history` and `user_message`, and the **End** node must return `reply`.
- The websites that can show the website chat, in **Allowed origins**.
- A **Style**: **Support** closes each website chat when an operator resolves it or when nobody writes for a time. **Ongoing** keeps one long website chat for each visitor.
- An **Identity**: **Anonymous visitors**, or **Signed identity token from your backend** when your website tells the desk who each visitor is.
- Limits, for example **Messages per minute** and **Daily tokens per desk**.
- Rules for when an operator takes over and for when nobody answers.

A desk is **Live** when visitors can use the website chat, or **Paused** when the website chat does not answer. **Copy install snippet** copies the code that your website team puts on the website. **Rotate key** gives the desk a new key for this code. The code with the old key stops working until the website team updates it.

When you delete a desk, EpicStaff also deletes its website chats. The desk does not go to the [Recycle Bin](Recycle-Bin#what-happens-when-you-delete), and you cannot undo the delete.

## Bot chats and human chats

Each desk has bot chats and human chats.

- In a bot chat, the bot answers the visitor.
- When the visitor needs a person, the website chat goes to **Waiting for a person**.
- An operator opens the website chat (1) and clicks **Take over**. Then the operator types the answer (2) and sends it (3). Now it is a human chat.
- The operator can give the website chat back to the bot, resolve it (4) or close it.

The **Inbox** tab of the **Conversations** page shows the website chats in the sections **Waiting for a person**, **In progress**, **Bot** and **Closed**. The sidebar shows how many visitors wait for a person.

<p align="center"><img src="images/conversation-answer.png" width="800" alt="The conversations of a desk with the website chats in groups and an operator answer in a website chat."></p>

## Testing a bot

On the **Bot Testing** tab, members who build desks can start a test with **Create test chat**. Tests work also when the desk is **Paused**.

## How long website chats stay

The **Retention** of the organization sets how long EpicStaff keeps a website chat with no new messages. Then EpicStaff deletes it.

## How it works with other parts

- [Flows](Flows) are the bots of the desks.
- Conversations is different from [Agent Chats](Agent-Chats). In Agent Chats, a member talks with an agent by voice or types messages to it.
- [Roles and permissions](Roles-and-Permissions): the **Conversations** permission row decides who can do what. **View** shows the website chats, and **Use** lets you answer them. **Create**, **Edit** and **Delete** are for desks.

## Step-by-step instructions

- [How to create a desk](How-to-Create-a-Desk)
- [How to answer a visitor in Conversations](How-to-Answer-a-Visitor-in-Conversations)
