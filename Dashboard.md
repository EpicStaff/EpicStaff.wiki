<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/dashboard/, frontend/src/app/features/role-base-access/components/user-sidebar-menu/, frontend/src/app/features/role-base-access/components/create-organization-dialog/, src/django_app/dashboard/, src/django_app/rbac/access/catalog.py, src/django_app/rbac/access/builtin_roles.json, src/.env.example -->
The Dashboard is the page that shows the activity of an organization: its sessions, its token usage and its resources.

## Why you need it

The Dashboard shows in one place how the flows of your organization work. For example, you see how many sessions ended with an error in the last two weeks and how many tokens the flows used. With these numbers, you can find a flow that fails often or that uses too many tokens.

## How to open it

At the bottom of the sidebar, click the name of your organization. A menu opens. In the menu, click **Dashboard**. It is below **Administration**.

You see **Dashboard** only if your role has the **View** permission for **Dashboard**. The built-in role **Org Admin** has this permission, and a superadmin always sees the Dashboard. The built-in roles **Editor** and **Viewer** do not have it. For more information, see [Roles and permissions](Roles-and-Permissions).

The Dashboard shows only the data of the organization that you work in now.

## Before it is available

The Dashboard is on by default. The person who installed EpicStaff can turn it off for the whole installation. To do this, they set `DASHBOARD_ENABLED=false` in `src/.env` and run `docker compose up -d` in the `src` folder. Then nobody sees the Dashboard, and the **Dashboard** permission is not in the table of permissions.

## The tabs of the page

The tabs (1) are at the top of the page.

- **Overview**: the main numbers of the period in cards (3): **Sessions**, **Error rate**, **Active triggers** and **Tokens**. Below them are a chart of the sessions by status and the list of active triggers. **Resources** shows the totals of the organization, for example the numbers of **Agents**, **Flows** and **Files**.
- **Sessions**: the sessions of the period, by status and over time. **Duration per flow** shows how many times each flow ran, how many sessions ended without an error and how long they took. **Sessions by trigger** shows how the sessions started.
- **Tokens**: the token usage and the **Estimated cost** of the period. **Usage by flow** and **Usage by source** show which flows and which users or systems used the tokens. **Knowledge indexing** shows the tokens that indexing used for the current knowledge collections. This card shows all time, not the period.

<p align="center"><img src="images/dashboard.png" width="800" alt="The Overview tab of the Dashboard with the tabs, the period and Export, and the four main cards."></p>

Most cards compare their number with the period before. On the **Sessions** tab, **All**, **Live** and **Test** select the session type. For more information, see [Sessions](Sessions#session-type).

## Period and export

**Date** (2) sets the period, with a start date and an end date. By default, the period is the last 14 days. The dates are in UTC. The charts show the data by day, by month or by year, as the length of the period requires.

**Export** (2) downloads the data of the open tab as a CSV file.

## When the data updates

EpicStaff makes most data of the Dashboard on a schedule. Only **Live now** shows the sessions that run at this moment. It updates every 30 seconds. Under the title, the page shows "Updated …" and the time of the next update, "next update at …". Before the first update, the page shows "Your first report is being prepared".

A member with the **Org Admin** role sets the schedule in **Dashboard updates**. This field is in the settings of the organization on the [Administration](Administration) page. The choices are:

- The default of the installation. The list shows its interval, for example "Default (every 60 minutes)".
- **Every N minutes**: an interval in minutes, within the limits that the field shows.
- **Every day at**: one update each day, at a time in UTC.

## How it works with other parts

- [Sessions](Sessions) are the source of the numbers on the **Overview** and **Sessions** tabs.
- [Roles and permissions](Roles-and-Permissions): the **Dashboard** permission decides who can open the page.
- [Administration](Administration): the settings of the organization set how often the data updates.
