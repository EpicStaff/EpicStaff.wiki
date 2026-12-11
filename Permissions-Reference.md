<!-- page-type: reference -->
<!-- covers: src/django_app/rbac/access/catalog.py, src/django_app/rbac/access/builtin_roles.json, frontend/src/app/features/role-base-access/components/permissions-table/, frontend/src/app/features/role-base-access/constants/permission-table.constant.ts, frontend/src/app/shared/utils/role-display-name.util.ts, frontend/src/app/services/auth/permissions.service.ts, frontend/src/app/visual-programming/services/flow-readonly.service.ts, src/django_app/tables/services/trigger_nodes.py, src/django_app/tables/services/secrets/secret_use_checks.py, src/django_app/tables/services/session_access.py -->
This page lists the permissions that a role can have, what each permission allows and what each task needs. Use it when you create a custom role or when you cannot do a task.

For what roles are and how they work, see [Roles and permissions](Roles-and-Permissions).

## The table of permissions

You see the table when you create, edit or view a role on the **Roles** tab of [Administration](Administration).

- Each row is one kind of item. Under its name, the row has a short description.
- Each column is one action: **View**, **Create**, **Edit**, **Delete**, **Export** and **Use**.
- A dash (—) in a cell means that the action does not apply to that row.
- The rows are in three groups: **Organizations & Access**, **Organization Resources** and **Configuration & Secrets**.
- An installed plugin can add its own group of rows.

Some permissions need other permissions. Then the row shows "This also needs … to work correctly." Click **Enable** to add the other permissions. Click **Dismiss** to keep the role as it is.

## Rows for organizations and access

| Row | Actions | What the actions allow |
|---|---|---|
| **Organizations** | **View**, **Edit** | **View**: see the organization on the **Organizations** tab. **Edit**: rename the organization and change its settings. |
| **Memberships** | **View**, **Create**, **Edit**, **Delete** | **View**: see the members on the **Users** tab. **Create**: add a member. **Edit**: change the role of a member. **Delete**: remove a member. |
| **Roles** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete the custom roles of the organization. |
| **API Keys** | **View**, **Delete** | **View**: see the API keys of the members. **Delete**: revoke them. |
| **Flow Session Audit** | **View**, **Export** | **View**: open the **Sessions** tab of [Audit](Audit). **Export**: export its events. |
| **User Actions Audit** | **View**, **Export** | **View**: open the **User Actions** tab of [Audit](Audit). **Export**: export its events. |
| **Dashboard** | **View** | Open the [Dashboard](Dashboard). The row is in the table only when the Dashboard is turned on. |

Only a superadmin can create, deactivate or delete an organization. No row gives these actions.

## Rows for organization resources

| Row | Actions | What the actions allow |
|---|---|---|
| **Flows** | **View**, **Create**, **Edit**, **Delete**, **Export**, **Use** | **View**: see flows. **Delete**: delete flows and sessions. **Use**: run a flow, stop a session, and add or change trigger nodes. |
| **Agents** | **View**, **Create**, **Edit**, **Delete**, **Export** | See, create, edit, delete and export agents. |
| **Tools** | **View**, **Create**, **Edit**, **Delete**, **Export** | See, create, edit, delete and export custom tools and MCP tools. |
| **Surfaces** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete surfaces. |
| **Knowledge** | **View**, **Create**, **Edit**, **Delete**, **Export** | See, create, edit, delete and export knowledge collections. |
| **Storage (Files)** | **View**, **Create**, **Edit**, **Delete**, **Export** | **Create**: upload files and create folders. **Edit**: rename, copy and replace files. **Export**: download files. |
| **Projects** | **View**, **Create**, **Edit**, **Delete**, **Export** | An import checks the **Create** permission of this row. |
| **Key-Value Tables** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete key-value tables. |
| **Venvs** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete virtual environments. |
| **Custom Libraries** | **View**, **Create**, **Edit**, **Delete** | See, upload, edit and delete custom libraries. |
| **Conversations** | **View**, **Create**, **Edit**, **Delete**, **Use** | **View**: see the desks and the website chats. **Create**, **Edit**, **Delete**: manage desks. **Use**: answer visitors. The row is in the table only when Conversations is turned on. |

## Rows for configuration and secrets

| Row | Actions | What the actions allow |
|---|---|---|
| **LLM Configs** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete the model configurations of the **LLM**, **Embeddings** and **Voice** sections of **AI Models**. **Edit** also changes the default models. |
| **Secrets** | **View**, **Create**, **Edit**, **Delete**, **Use** | **View**: see the list of secrets. **Edit**: change the value of a secret. **Use**: see [The Use permission for secrets](#the-use-permission-for-secrets). |
| **Voice** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete voice channels. |
| **Webhooks** | **View**, **Create**, **Edit**, **Delete** | See, create, edit and delete webhook triggers. **Edit** also takes a webhook trigger online or offline. |

## The Use permission for flows

A trigger node starts sessions without a person. For this reason, these actions need the **Use** permission for **Flows**:

- Run a flow, and stop a session.
- Add a trigger node, or change it. Without the permission, the node menu does not show the trigger nodes.
- Import a flow file that has trigger nodes.
- Restore a flow that has trigger nodes.
- Take a webhook trigger online or offline when a flow uses it.

To delete a trigger node, you need only the **Edit** permission for **Flows**.

## The Use permission for secrets

These actions need the **Use** permission for **Secrets**:

- Select a secret in a model configuration, a voice model, a voice channel, an MCP tool, a webhook trigger or a **Telegram Trigger** node.
- Select the secrets of a **Python Node** or a custom tool.
- Change or copy Python code that reads secrets. Without the permission, the code is read-only.
- Restore code that reads secrets.

To select a secret from a list, you also need the **View** permission for **Secrets**.

## What the built-in roles can do

A superadmin can do everything in all organizations. The **Superadmin** role has no rows.

The **Org Admin** role has every action of every row.

| Row | **Editor** | **Viewer** |
|---|---|---|
| **Organizations**, **Memberships**, **Roles**, **API Keys** | — | — |
| **Flow Session Audit**, **User Actions Audit**, **Dashboard** | — | — |
| **Flows** | **View**, **Create**, **Edit**, **Use** | **View** |
| **Agents** | **View**, **Create**, **Edit** | **View** |
| **Tools** | **View**, **Create**, **Edit**, **Export** | **View** |
| **Surfaces** | **View**, **Create**, **Edit** | **View** |
| **Knowledge** | **View** | **View** |
| **Storage (Files)** | **View**, **Create**, **Edit**, **Export** | **View** |
| **Projects** | **View**, **Create**, **Edit** | **View** |
| **Key-Value Tables** | **View** | **View** |
| **Venvs** | **View**, **Create**, **Edit** | **View** |
| **Custom Libraries** | **View** | **View** |
| **Conversations** | **View**, **Use** | — |
| **LLM Configs** | **View** | **View** |
| **Secrets** | — | — |
| **Voice** | **View** | **View** |
| **Webhooks** | **View**, **Create**, **Edit**, **Delete** | **View** |

This is what the table means in your work:

- A member with the **Editor** role cannot delete items, except webhook triggers.
- A member with the **Editor** role cannot export flows or agents.
- A member with the **Editor** role cannot see secrets and cannot select a secret. For example, they cannot select the secret of a webhook trigger.
- A member with the **Editor** role cannot create model configurations, knowledge collections, key-value tables, voice channels or custom libraries.
- A member with the **Viewer** role cannot run flows.
- Members with the **Editor** or **Viewer** role cannot open [Administration](Administration), [Audit](Audit) or the [Dashboard](Dashboard).

If a role does not fit the work of a member, [create a custom role](How-to-Create-a-Custom-Role).

## What each task needs

| Task | Permissions |
|---|---|
| [Create a flow](How-to-Create-a-Flow) | **Create** for **Flows** |
| [Run a flow](How-to-Run-a-Flow) | **Use** for **Flows** |
| [Write a Python node](How-to-Write-a-Python-Node) | **Edit** for **Flows** |
| [Save a flow version](Flows#flow-versions) | **Edit** and **Create** for **Flows** |
| [Start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule) | **Edit** and **Use** for **Flows** |
| [Start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger) | **Edit** and **Use** for **Flows**, **Create** for **Webhooks**, **View** and **Use** for **Secrets** |
| [Start a flow from Telegram](How-to-Start-a-Flow-from-Telegram) | **Edit** and **Use** for **Flows**, **Create** for **Webhooks**, **View** and **Use** for **Secrets** |
| [Export a flow](How-to-Export-and-Import-a-Flow#export-a-flow) | **Export** for **Flows** |
| [Import a flow](How-to-Export-and-Import-a-Flow#import-a-flow) | **Create** for **Flows** and for each kind of item that the import creates. **Use** for **Flows** if the file has trigger nodes. |
| [Set up your first AI model](How-to-Set-Up-Your-First-AI-Model) | **Create** and **Edit** for **LLM Configs** |
| [Create a model configuration](How-to-Create-a-Model-Configuration) | **Create** for **LLM Configs**, **View** and **Use** for **Secrets** |
| [Create a secret](How-to-Create-a-Secret-and-Change-Its-Value) | **Create** for **Secrets** |
| [Read a secret in Python code](How-to-Read-a-Secret-in-Python-Code) | **View** and **Use** for **Secrets**, **Edit** for **Flows** or **Tools** |
| [Create an agent](How-to-Create-an-Agent) | **Create** for **Agents** |
| [Give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface) | **Edit** for **Agents** and **Surfaces** |
| [Create a custom tool](How-to-Create-a-Custom-Tool) | **Create** for **Tools** |
| [Create an MCP tool](How-to-Create-an-MCP-Tool) | **Create** for **Tools**. **View** and **Use** for **Secrets** if the server needs credentials. |
| [Create a virtual environment](How-to-Create-a-Virtual-Environment) | **Create** for **Venvs** |
| [Upload a custom library](How-to-Upload-a-Custom-Library) | **Create** for **Custom Libraries** |
| [Upload files to Storage](How-to-Upload-Files-to-Storage) | **Create** for **Storage (Files)**. **Edit** to replace a file. |
| [Create a knowledge collection](How-to-Create-a-Knowledge-Collection) | **Create** and **Edit** for **Knowledge** |
| [Create a key-value table](How-to-Create-a-Key-Value-Table) | **Create** for **Key-Value Tables** |
| [Create a voice channel](How-to-Create-a-Voice-Channel) | **Create** for **Voice**, **View** and **Use** for **Secrets** |
| [Create a desk](How-to-Create-a-Desk) | **Create** for **Conversations** |
| [Answer a visitor](How-to-Answer-a-Visitor-in-Conversations) | **Use** for **Conversations** |
| [Restore a deleted item](How-to-Restore-a-Deleted-Item) | **Create** for the kind of item. Sometimes also **Use** for **Flows** or **Secrets**. |
| [Export audit events](How-to-Export-Audit-Events) | **Export** for **Flow Session Audit** or **User Actions Audit** |
| [Create a custom role](How-to-Create-a-Custom-Role) | **Create** for **Roles** |
| [Add a member](How-to-Add-a-Member) | **Create** for **Memberships** |
