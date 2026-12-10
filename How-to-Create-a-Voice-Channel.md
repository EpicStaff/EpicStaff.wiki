<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/voice-settings-section/, src/django_app/tables/services/webhook_reachability.py, src/django_app/agents/serializers/agent_definition_serializers.py -->
This page shows how to create a voice channel, so that people can call a phone number and talk with an agent.

For more information about voice channels, see [Voice channels](Voice-Channels).

## Before you start

- Get a Twilio account with a phone number.
- Find the **Account SID** and the **Auth Token** of the account. Twilio shows them on the dashboard of its console.
- [Create a secret](How-to-Create-a-Secret-and-Change-Its-Value) with the **Auth Token**.
- Give an agent a voice model, on the **Voice** tab of its [additional settings](Agents#additional-settings).
- Make sure that the public address of your EpicStaff server starts with `https`. See [How to install EpicStaff](How-to-Install-EpicStaff).
- Your role must allow you to create voice channels.

## Steps

1. In the sidebar, click **Settings**.
2. Click the **Voice / Twilio** tab.
3. Click **Create channel**.
4. In **Channel Name**, enter a name for the channel, for example "Maintenance desk".
5. In **Realtime Agent**, select the agent.
6. In **Account SID**, enter the Account SID of your Twilio account.
7. In **Auth Token**, select the secret with the Auth Token.
8. In **Phone Number**, select the phone number.
9. Make sure that **Online** is on.
10. Click **Create**.

Result: the card of the channel shows the agent, the phone number and the **Voice URL**. EpicStaff sets the phone number in Twilio, so that Twilio sends the calls to the channel.

> Note: **Phone Number** becomes available after you fill in **Account SID** and **Auth Token**. The list shows the phone numbers of your Twilio account.

> Note: The **Realtime Agent** list shows only the agents with a voice model.

> Note: Each time that you save a channel, EpicStaff sets the phone number in Twilio again.
