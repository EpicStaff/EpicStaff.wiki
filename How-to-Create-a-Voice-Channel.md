<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/configure-models/components/voice-settings-section/, src/django_app/tables/services/webhook_reachability.py, src/django_app/agents/serializers/agent_definition_serializers.py -->
This page shows how to create a voice channel, so that people can call a phone number and talk with an agent.

For more information about voice channels, see [Voice channels](Voice-Channels).

## Before you start

- Get a Twilio account with a phone number.
- Find the **Account SID** and the **Auth Token** of the account. Twilio shows them on the dashboard of its console.
- [Create a secret](How-to-Create-a-Secret-and-Change-Its-Value) with the **Auth Token**.
- [Create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration) in the **Voice** section of **AI Models**.
- Select the voice configuration on the **Voice** tab of the [additional settings](Agents#additional-settings) of an agent.
- Make sure that the public address of your EpicStaff server starts with `https`. See [What the setup tool asks](How-to-Install-EpicStaff#what-the-setup-tool-asks).
- Your role must allow you to create voice channels.
- To select the secret, your role must have the **View** and **Use** permissions for **Secrets**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Steps

1. In the sidebar, click **Settings**.
2. Click the **Voice / Twilio** tab.
3. Click **Create channel**.

<p align="center"><img src="images/voice-channels-tab.png" width="800" alt="The Voice / Twilio tab of Settings with the Create channel button."></p>

4. In **Channel Name**, enter a name for the channel, for example "Maintenance desk".
5. In **Realtime Agent**, select the agent.
6. In **Account SID**, enter the Account SID of your Twilio account.
7. In **Auth Token**, select the secret with the Auth Token.
8. In **Phone Number**, select the phone number.
9. Make sure that **Online** is on.
10. Click **Create**.

<p align="center"><img src="images/voice-channel-create.png" width="421" alt="The Create Channel dialog with the channel name, the realtime agent, the Twilio settings and Online."></p>

Result: the card of the channel shows the agent, the phone number and the **Voice URL**. EpicStaff sets the phone number in Twilio, so that Twilio sends the calls to the channel.

> Note: **Phone Number** becomes available after you fill in **Account SID** and **Auth Token**. The list shows the phone numbers of your Twilio account.

> Note: The **Realtime Agent** list shows the agents that have voice settings. Make sure that the agent also has a voice model configuration on the **Voice** tab of its additional settings.

> Note: Each time that you save a channel, EpicStaff sets the phone number in Twilio again.

## If something goes wrong

| Message | What to do |
|---|---|
| "This phone number is already used by another voice channel." | A phone number can belong to one voice channel only. Select another number. |
| "Channel saved but <number> is not a number on this Twilio account, so its webhook was not configured." | Check the **Account SID**, then select a number of this account. |
| "Channel saved but the Twilio phone numbers failed to load, so the webhook was not configured." | Check the **Account SID** and the **Auth Token**, then save the channel again. |
| "Channel saved but webhook configuration on Twilio failed. Check that its webhook URL is reachable." | Make sure that the [public address](How-to-Install-EpicStaff#what-the-setup-tool-asks) of EpicStaff starts with `https` and is reachable from the internet. Then save the channel again. |
