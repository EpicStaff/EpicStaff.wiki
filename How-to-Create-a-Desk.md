<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/chat/components/chat-bindings-dialog/, frontend/src/app/features/chat/components/chat-contract-fix/, frontend/src/app/features/chat/pages/, src/chat/application/orchestrators/bindings.py -->
A desk puts a flow on a website as a website chat. For example, a desk for the questions of employees to the IT support team.

## Before you start

- Conversations must be turned on in your installation.
- Create the flow for the bot. Its **Start** node must have the variables `chat_history` and `user_message`, and its **End** node must return `reply`.
- Your role must have the **Create** permission for **Conversations**.

## Steps

1. In the sidebar, click **Conversations**.
2. Click **Create desk**.

<p align="center"><img src="images/desk-create-button.png" width="800" alt="The Conversations page with the Create desk button."></p>

3. In **Name**, enter a name for the desk, for example "Service desk".
4. In **Displayed bot name**, enter the name that visitors see.
5. In **Flow**, select the flow of the bot.
6. In **Style**, select **Support** or **Ongoing**.

<p align="center"><img src="images/desk-create-dialog.png" width="486" alt="The Create desk dialog with the name, the displayed bot name, the flow and the style."></p>

7. In **Allowed origins**, enter the address of the website that shows the website chat, for example `https://intranet.example.org`.
8. To add another address, click **+ Add origin**.
9. If your website tells the desk who each visitor is, in **Identity**, select **Signed identity token from your backend**.
10. If the dialog shows **Apply to flow**, click it.
11. Click **Save**.

<p align="center"><img src="images/desk-create-origins.png" width="486" alt="The lower part of the Create desk dialog with an allowed origin, Add origin, Identity and Save."></p>

12. If EpicStaff shows **Identity secret (shown once)**, copy the secret to a safe place.
13. If EpicStaff shows **Identity secret (shown once)**, click **Done**.
14. Click **Copy install snippet**.

<p align="center"><img src="images/desk-copy-snippet.png" width="800" alt="A desk with the Copy install snippet button in its header."></p>

15. Give the copied code to the team that manages the website.
16. If you copied an identity secret, give it to the same team.

Result: the desk is in the list of **Desks**. When the code is on the website, visitors can talk with the bot in the website chat.

> Note: **Fix flow** shows when the flow does not meet the conditions under "Before you start". **Apply to flow** adds only the missing variables and changes nothing else in the flow. If your role does not have the **Edit** permission for **Flows**, someone who can edit the flow must apply the changes. If you save before the flow meets the conditions, EpicStaff saves the desk but pauses it.

> Note: EpicStaff shows the identity secret only once. When you change **Identity** back to **Signed identity token from your backend** later, EpicStaff makes a new secret.

> Note: If **Displayed bot name** is empty, visitors see the name of the desk. If that name cannot be a bot name, EpicStaff asks you to enter a bot name.

> Note: In the settings of the desk, the **Limits** tab sets how many messages and tokens a website chat can use. The **Inactivity** tab sets what happens when nobody answers a waiting visitor.

> Note: Test the bot on the **Bot Testing** tab before you give the code to the website team.

## Let an operator take over

A new desk has only the general settings. The other settings are in the settings of the desk.

1. In **Desks**, click the desk.
2. Click the settings icon. Its tooltip is **Settings**.
3. Click the **Handoff** tab.
4. Turn on **Human handoff enabled**.
5. Click **Save**.

<p align="center"><img src="images/desk-handoff.png" width="447" alt="The Handoff tab of the desk settings with Human handoff enabled turned on."></p>

Result: when the bot hands a visitor over, the website chat waits for a person in the **Inbox**.
