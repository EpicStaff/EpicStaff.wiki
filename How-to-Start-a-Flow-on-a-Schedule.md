<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/schedule-trigger-node-panel/, frontend/src/app/shared/components/number-stepper/, src/django_app/tables/validators/schedule_trigger_validator.py, src/django_app/tables/migrations/0301_deactivate_unschedulable_schedule_triggers.py -->
This page shows how to start a flow at set times with a **Schedule Trigger** node. For example, a flow that makes the weekly report of open maintenance requests every Monday at 08:00.

## Before you start

- Your role must have the **Edit** and **Use** permissions for **Flows**. Without **Use**, the node menu does not show the trigger nodes. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Schedule Trigger**.

<p align="center"><img src="images/schedule-node-menu.png" width="800" alt="The node menu on the canvas with Schedule Trigger."></p>

4. Open the new node.
5. In **Start date** and **Start time**, set the first start.
6. In **Timezone**, select the time zone of the schedule.
7. In **Run mode**, select **Once** or **Repeat**.
8. If you selected **Repeat**, set the interval in **Repeat every**, for example 1 and **Weeks**.

<p align="center"><img src="images/schedule-trigger.png" width="453" alt="A Schedule Trigger with the start, the time zone, the run mode and the interval."></p>

9. If you selected **Weeks**, select the days of the week in **Repeat on**.
10. In **End condition**, select **Never**, **On date** or **After N runs**.
11. If you selected **On date**, set the end of the schedule in **End date** and **End time**.
12. If you selected **After N runs**, enter the number of starts in **Max runs**.
13. Turn on **Is active**.

<p align="center"><img src="images/schedule-trigger-end.png" width="480" alt="A Schedule Trigger with the days of the week, the end condition and Is active."></p>

14. Drag a connection from the **Schedule Trigger** node to the next node.
15. Click **Save**.

Result: the panel of the node shows the next start in **Next run:**. EpicStaff starts a session of the flow at each scheduled time.

> Note: **Is active** is off in a new **Schedule Trigger** node. You can turn it on only after you set **Start date** and **Start time**.

## Limits of the interval

The interval in **Repeat every** is at most one year:

| Unit | Smallest value | Largest value |
|---|---|---|
| **Seconds** | 60 | 31536000 |
| **Minutes** | 1 | 525600 |
| **Hours** | 1 | 8760 |
| **Days** | 1 | 365 |
| **Weeks** | 1 | 52 |
| **Months** | 1 | 12 |

If the value is too large, the field shows "Maximum value is" and the largest value. EpicStaff does not save the flow until you correct the value. It shows `Fix the highlighted fields in "<node name>" first.`

EpicStaff turned off each active schedule that had an interval of more than one year. To turn such a schedule on again, set a valid interval.

> Note: An interval in **Weeks** or **Months** is counted from the start date and time. For example, every 2 weeks from a Wednesday means every second Wednesday after the start date. If a monthly schedule starts on the 29th, 30th or 31st, it also runs in shorter months.

> Note: **Timezone** sets the local time of the schedule. For example, 09:00 with Europe/Warsaw means 09:00 Warsaw time.

> Note: When **Is active** is off and the flow is saved, the schedule does not start the flow. You can turn it on again later.

> Note: With **After N runs**, the panel shows how many starts are left in **Runs left:**.
