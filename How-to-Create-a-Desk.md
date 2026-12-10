<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/chat/components/chat-bindings-dialog/, frontend/src/app/features/chat/pages/, src/chat/application/orchestrators/bindings.py -->
A desk puts a flow on a website as a website chat. For example, a desk for the questions of employees to the service desk.

## Before you start

- Conversations must be turned on in your installation.
- Create the flow for the bot. Its **Start** node must have the variables `chat_history` and `user_message`, and its **End** node must return `reply`.
- Your role must have the **Create** permission for **Conversations**.

## Steps

1. In the sidebar, click **Conversations**.
2. Click **Create desk**.
3. In **Name**, enter a name for the desk, for example "Service desk".
4. In **Displayed bot name**, enter the name that visitors see.
5. In **Flow**, select the flow of the bot.
6. In **Style**, select **Support** or **Ongoing**.
7. Click **+ Add origin**.
8. Enter the address of the website that shows the website chat, for example `https://intranet.example.org`.
9. If an operator must be able to take over, open the **Handoff** tab.
10. Turn on **Human handoff enabled**.
11. Click **Save**.
12. Click **Copy install snippet**.
13. Give the copied code to the team that manages the website.

Result: the desk is in the list of **Desks**. When the code is on the website, visitors can talk with the bot in the website chat.

> Note: If the flow does not meet the conditions under "Before you start", EpicStaff saves the desk but pauses it. It shows a message.

> Note: If **Displayed bot name** is empty, visitors see the name of the desk. If that name cannot be a bot name, EpicStaff asks you to enter a bot name.

> Note: The **Limits** tab sets how many messages and tokens a website chat can use. The **Inactivity** tab sets what happens when nobody answers a waiting visitor.

> Note: Test the bot on the **Bot Testing** tab before you give the code to the website team.
