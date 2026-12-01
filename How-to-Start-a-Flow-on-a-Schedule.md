<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/schedule-trigger-node-panel/ -->
# How to start a flow on a schedule

A **Schedule Trigger** node starts the flow at a set time. For example, a flow that makes the weekly report of open maintenance requests every Monday at 08:00.

## Before you start

- Your role must allow you to edit flows.

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Schedule Trigger**.
4. Open the new node.
5. In **Start date** and **Start time**, set the first start.
6. In **Timezone**, select the time zone of the schedule.
7. In **Run mode**, select **Once** or **Repeat**.
8. If you selected **Repeat**, set the interval in **Repeat every**, for example 1 and **Weeks**.
9. If the flow must start only on some days, select them in **Repeat on**.
10. In **End condition**, select **Never**, **On date** or **After N runs**.
11. Make sure that **Is active** is on.
12. Drag a line from the **Schedule Trigger** node to the next node.
13. Click **Save**.

Result: the node shows the next start in **Next run:**. EpicStaff starts a session of the flow at each scheduled time.

> Note: **Timezone** sets the local time of the schedule. For example, 09:00 with Europe/Warsaw means 09:00 Warsaw time.

> Note: To stop the schedule for a time, turn off **Is active** and save the flow.
