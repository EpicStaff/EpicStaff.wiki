<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/role-base-access/pages/overview-page/roles-tab/, frontend/src/app/features/role-base-access/components/create-role-dialog/, frontend/src/app/features/role-base-access/components/permissions-table/, frontend/src/app/features/role-base-access/constants/permission-table.constant.ts, src/django_app/rbac/access/catalog.py, src/django_app/rbac/access/builtin_roles.json, src/django_app/rbac/governance/roles.py, frontend/src/app/services/auth/permissions.service.ts -->
A role is a set of permissions. A permission allows one action on one kind of item, for example to create flows. Each member has exactly one role in each organization.

## Why you need them

Different people do different work. For example, a technician can run the flows that create maintenance reports, while an engineer builds and changes these flows. Roles let you give each member the access that their work needs, and no more.

## Built-in roles

EpicStaff has four built-in roles. Nobody can change or delete them.

- **Superadmin**: has full access to all organizations and to the settings of the installation.
- **Org Admin**: has full administration rights in one organization.
- **Editor**: builds and edits the resources of an organization, for example flows and agents, but does not manage the organization.
- **Viewer**: can only view the resources of an organization.

The **Editor** role has clear limits. It cannot delete most items, cannot see secrets and cannot create model configurations or knowledge collections. The **Viewer** role cannot run flows. For the full list, see [What the built-in roles can do](Permissions-Reference#what-the-built-in-roles-can-do).

## Custom roles

An organization can create its own roles. A custom role belongs to one organization. You can copy a custom role to another organization.

When you edit a custom role, the change applies to all members with that role. When you delete a custom role, its members get the built-in role **Viewer**. You cannot delete the role that you have yourself.

## Permissions

The permissions of a role are a table. Each row is one kind of item, for example **Flows** (1), **Agents** or **Secrets**. Each column is one action:

- **View**
- **Create**
- **Edit**
- **Delete**
- **Export**
- **Use**

Not every action applies to every kind of item. The rows are in three groups: **Organizations & Access**, **Organization Resources** and **Configuration & Secrets**.

<p align="center"><img src="images/create-role.png" width="800" alt="The Create role dialog with the table of permissions and a suggestion to add a related permission."></p>

Some permissions work only together with other permissions. Then the row shows which other permissions it needs. **Enable** (2) selects them. **Dismiss** hides the message.

The **Dashboard** row in **Organizations & Access** has only **View**. It decides who can open the [Dashboard](Dashboard). The built-in role **Org Admin** has it. If the Dashboard is turned off in your installation, the row is not in the table.

You can give a custom role only the permissions that you have yourself in that organization. EpicStaff does not let you select the other permissions.

For each row and action, and for the permissions that each task needs, see the [Permissions reference](Permissions-Reference).

## What a member sees

EpicStaff shows only what the role of the member allows. For example, a member with neither the **View** nor the **Create** permission for **Secrets** does not see the **Secrets** tab of **Settings**. A member who cannot see a page does not see its item in the sidebar.

## How it works with other parts

- On the [Administration](Administration) page, you give each member a role.
- An [API key](How-to-Create-an-API-Key) acts with the permissions of the member who created it.
- The [Dashboard](Dashboard) shows the activity of an organization to the members with the **Dashboard** permission.
- The [Permissions reference](Permissions-Reference) lists all permissions and what each task needs.

## Step-by-step instructions

- [How to create a custom role](How-to-Create-a-Custom-Role)
- [Edit a custom role](How-to-Create-a-Custom-Role#edit-a-custom-role)
- [Delete a custom role](How-to-Create-a-Custom-Role#delete-a-custom-role)
- [How to add a member](How-to-Add-a-Member)
