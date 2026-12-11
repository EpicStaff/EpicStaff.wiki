<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/audit/, frontend/src/app/features/role-base-access/components/create-organization-dialog/, frontend/src/app/features/role-base-access/utils/retention-options.util.ts, src/django_app/user_audit/, src/django_app/tables/views/audit_token_views.py, src/auditor/app/, scripts/envtool.py -->
Audit is the page that shows what happened in an organization. It has two tabs: **Sessions** shows what the flows did, and **User Actions** shows what the members changed.

## Why you need it

Organizations must often prove who did what and when. For example, an inspector asks who changed the flow that approves spare parts orders, and which sessions of the flow failed last month. The **Audit** page answers these questions without access to the server.

## Before it is available

The session audit trail and the user audit trail are optional features. The person who installs EpicStaff turns them on with the setup tool. See [How to install EpicStaff](How-to-Install-EpicStaff). You see a tab only if the feature is on and your role has the **View** permission for it. The **Sessions** tab needs **Flow Session Audit**. The **User Actions** tab needs **User Actions Audit**.

## Session audit

The **Sessions** tab shows each session with its nodes and their events. Each row shows, for example, the **Flow**, the **Node Type**, the **Status**, the **Date**, and the **Input** and **Output**. Click a value to see it in full.

## User audit

The **User Actions** tab shows who changed what, and when. It also shows who logged in, who logged out and who failed to log in. Each row shows the **User**, the **Action**, for example **Created**, **Updated** or **Moved to Recycle Bin**, and the item that changed. If a member used an API key, the row shows the name of the key.

## Filters and presets

On both tabs, **Filters** (1) finds the rows that you need, for example by date, by flow or by status. The filters in use show above the rows (2). You can save the filters as a preset. A preset in **My Presets** (3) is only for you. A preset in **Shared Presets** is for all members. **Create & apply preset** (4) saves the filters as a preset. **Apply filters** (5) uses the filters without a preset. **Move to Shared Presets** in the menu of your preset makes it available to all members. The search field above the rows searches all fields.

<p align="center"><img src="images/audit-filters.png" width="800" alt="The Audit page with the filters of the Sessions tab open."></p>

## Audit visibility

Audit visibility limits how far back members can see audit events, for example one year. It does not change how long EpicStaff keeps the events. A superadmin and the members with the **Org Admin** role always see all events. The setting is **Audit visibility for members** in the settings of the organization, on the [Administration](Administration) page.

## Data retention

Data retention is how long EpicStaff keeps data before it deletes it. Each organization has three settings under **Retention**:

- **Sessions**: how long EpicStaff keeps finished sessions and their messages. The files in Storage stay.
- **Audit events**: how long EpicStaff keeps audit events. A change applies only to events recorded after it.
- **Conversations**: how long EpicStaff keeps a website chat of Conversations with no new messages.

When you make a retention shorter, EpicStaff deletes the older data in the next nightly cleanup. You cannot get it back.

## How it works with other parts

- [Roles and permissions](Roles-and-Permissions): **View** opens a tab. **Export** allows the export of its rows.
- [Sessions](Sessions) of flows are the source of the session audit.

## Step-by-step instructions

- [How to export audit events](How-to-Export-Audit-Events)
