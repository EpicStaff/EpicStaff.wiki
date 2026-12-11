<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/role-base-access/pages/overview-page/roles-tab/, frontend/src/app/features/role-base-access/components/create-role-dialog/, frontend/src/app/features/role-base-access/components/copy-role-dialog/, frontend/src/app/features/role-base-access/components/permissions-table/, src/django_app/rbac/governance/roles.py, src/django_app/rbac/exceptions.py -->
A custom role is a role that an organization creates for itself. For example, a role for the people who only run the flows of the logistics department. This page shows how to create, edit, delete and copy a custom role.

## Create a custom role

### Before you start

- Your role must have the **Create** permission for **Roles** in the organization. The built-in role **Org Admin** has it. See [Permissions reference](Permissions-Reference#rows-for-organizations-and-access).

### Steps

1. Open the [Administration](Administration) page.
2. Click the **Roles** tab.
3. Click **Create role**.

<p align="center"><img src="images/roles-tab.png" width="800" alt="The Roles tab of Administration with the Create role button."></p>

4. In **Organization**, select the organization of the role.
5. In **Role Name**, enter a name. It must have 3 to 50 characters.
6. In **Description**, enter what the role is for. This field is optional.
7. In the table of permissions, select the actions that the role allows for each kind of item.
8. Click **Create**.

<p align="center"><img src="images/role-create.png" width="800" alt="The Create role dialog with the organization, the name, the description and two selected permissions."></p>

Result: the role is on the **Roles** tab. You can give it to members of the organization.

> Note: You can select only the permissions that you have yourself in that organization. The other check boxes are not available.

> Note: Some permissions need other permissions. Then the row shows "This also needs … to work correctly." **Enable** adds the other permissions. **Dismiss** closes the message.

## Edit a custom role

The change applies to all members with the role.

### Before you start

- Your role must have the **Edit** permission for **Roles** in the organization.

### Steps

1. On the **Roles** tab, find the custom role.
2. Click the edit icon of the role. Its tooltip is **Edit role**.

<p align="center"><img src="images/role-edit-icon.png" width="800" alt="The Roles tab with the edit icon of a custom role."></p>

3. Change the name, the description or the permissions.
4. Click **Save**.

<p align="center"><img src="images/role-edit.png" width="800" alt="The Edit role dialog with the name, the description, the permissions and Save."></p>

> Note: You cannot change the organization of a role. The dialog also has **Duplicate role**. It makes a copy of the role that you can change.

## Delete a custom role

When you delete a custom role, EpicStaff gives all members with this role the built-in role **Viewer**. The members stay in the organization. A deleted role does not go to the Recycle Bin.

### Before you start

- Your role must have the **Delete** permission for **Roles** in the organization.
- You cannot delete the role that you have yourself.

### Steps

1. On the **Roles** tab, find the custom role.
2. Click the delete icon of the role. Its tooltip is **Delete role**.
3. Read the list of members who will get the **Viewer** role.
4. Click **Delete**.

<p align="center"><img src="images/role-delete.png" width="560" alt="The Delete the role? dialog with the message about the members of the role."></p>

Result: the role is not on the **Roles** tab. The message tells how many members now have the **Viewer** role.

## Copy a role to another organization

### Steps

1. On the **Roles** tab, find the custom role.
2. Click the copy icon of the role. Its tooltip is **Copy to another organization**.
3. In **Name**, enter a name for the copy.
4. In **Assign to Organization**, select the organization.
5. Click **Duplicate**.

<p align="center"><img src="images/role-copy.png" width="600" alt="The Duplicate role dialog with the name of the copy and the organization."></p>

> Note: You cannot copy, edit or delete a built-in role.

For the actions and the built-in roles, see [Roles and permissions](Roles-and-Permissions) and the [Permissions reference](Permissions-Reference).
