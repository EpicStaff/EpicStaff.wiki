<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/role-base-access/pages/overview-page/roles-tab/, frontend/src/app/features/role-base-access/components/create-role-dialog/, frontend/src/app/features/role-base-access/components/copy-role-dialog/, frontend/src/app/features/role-base-access/components/permissions-table/, src/django_app/rbac/governance/roles.py -->
# How to create a custom role

A custom role is a role that an organization creates for itself. For example, a role for the people who only run the flows of the logistics department.

## Before you start

- Your role must allow you to create roles in the organization. The built-in role **Org Admin** allows it.

## Steps

1. Open the [Administration](Administration) page.
2. Click the **Roles** tab.
3. Click **Create role**.
4. In **Organization**, select the organization of the role.
5. In **Role Name**, enter a name. It must have 3 to 50 characters.
6. In **Description**, enter what the role is for. This field is optional.
7. In the table of permissions, select the actions that the role allows for each kind of item.
8. Click **Create**.

Result: the role is on the **Roles** tab. You can give it to members of the organization.

> Note: You can select only the permissions that you have yourself in that organization. The other check boxes are not available.

> Note: When you edit a custom role, the dialog also has **Duplicate role**. It makes a copy of the role that you can change.

## Copy a role to another organization

1. On the **Roles** tab, find the custom role.
2. Click the copy icon of the role. Its tooltip is **Copy to another organization**.
3. In **Name**, enter a name for the copy.
4. In **Assign to Organization**, select the organization.
5. Click **Duplicate**.

> Note: You cannot copy, edit or delete a built-in role.

For the actions and the built-in roles, see [Roles and permissions](Roles-and-Permissions).
