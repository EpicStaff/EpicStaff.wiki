<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/configure-models/components/voice-settings-section/, src/django_app/tables/models/webhook_models.py, src/django_app/tables/services/webhook_reachability.py, src/django_app/tables/migrations/0310_twilio_channels_leave_webhook_triggers.py, src/realtime/api/main.py -->
A voice channel is a phone number that connects callers with an agent by voice, through Twilio. People call the number and talk with the agent.

## Why you need voice channels

Some people cannot use a computer while they work. For example, a technician at a machine can call a number and ask an agent about the steps of a maintenance procedure. The agent answers by voice, as in [Agent Chats](Agent-Chats), but the caller needs only a phone.

## What a voice channel needs

- A Twilio account with a phone number. Twilio is the service that connects the phone calls with EpicStaff.
- The **Account SID** and the **Auth Token** of the Twilio account. EpicStaff keeps the **Auth Token** in a [secret](Secrets).
- An agent with a voice model. The **Realtime Agent** list shows the agents that have voice settings. You set the voice model of an agent on the **Voice** tab of its [additional settings](Agents#additional-settings). First, [create a voice configuration](How-to-Create-a-Model-Configuration#create-a-voice-configuration).
- A public address of your EpicStaff server with `https`. Twilio sends the calls to this address.

A voice channel does not need a webhook trigger.

## The Voice / Twilio tab

Voice channels are on the **Voice / Twilio** tab of **Settings**. Each channel has a card with these rows:

- **Agent**: the agent that answers the calls.
- **Phone**: the phone number of the channel.
- **Voice URL**: the address where Twilio sends the calls. An alert icon next to it shows when Twilio cannot reach the address. Point to the icon to see the reason.
- **Stream URL**: the address that carries the voice of the call.

If the public address is not `https`, the tab shows a warning above the list.

## Online and offline

The **Online** switch on the card makes the channel online or offline. EpicStaff refuses the calls to an offline channel. When you turn off the switch, EpicStaff asks for a confirmation with **Take offline**. To change the switch, your role needs the **Edit** permission for voice channels.

## The phone number in Twilio

When you save a channel with a phone number, EpicStaff sets the number in Twilio. After that, Twilio sends the calls to this number to the channel. If the public address is not `https`, EpicStaff saves the channel but does not set the number in Twilio.

## Delete a voice channel

When you delete a voice channel, it moves to the [Recycle Bin](Recycle-Bin). You can restore it from the **Voice channels** tab there. If the secret with the Auth Token is also in the Recycle Bin, restore the secret first. After a restore, check the phone number of the channel. EpicStaff removes the number if your Twilio account no longer has it or another channel uses it now.

## How it works with other parts

- [Agents](Agents): the agent of the channel answers the calls. Its voice model comes from the **Voice** section of [AI models](AI-Models).
- [Secrets](Secrets): the **Auth Token** of Twilio is in a secret.
- [Roles and permissions](Roles-and-Permissions) decide who can see, create and change voice channels.

## Step-by-step instructions

- [How to create a voice channel](How-to-Create-a-Voice-Channel)
