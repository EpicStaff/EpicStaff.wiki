<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/role-base-access/pages/overview-page/users-tab/, frontend/src/app/features/role-base-access/components/create-user-dialog/, frontend/src/app/features/role-base-access/components/create-membership-dialog/, src/django_app/rbac/governance/memberships.py -->
A member is a user inside an organization. This page shows how to add, change and remove members:

- A superadmin creates an account for a new user and adds the user to organizations.
- A member with the **Org Admin** role adds a user who already has an account to an organization.
- A superadmin or a member with the **Org Admin** role changes the role of a member or removes a member.
- A superadmin deactivates, reactivates or permanently deletes an account.

## Create an account for a new user

### Before you start

- You must be a superadmin.

### Steps

1. Open the [Administration](Administration) page.
2. Click the **Users** tab.
3. Click **Create User**.

<p align="center"><img src="images/admin-users-tab.png" width="800" alt="The Users tab of the Administration page with the Create User button."></p>

4. In **Email**, enter the email address of the user.
5. In **Password**, enter a first password. It must have 8 to 40 characters.
6. In the table of organizations, select the check box of each organization for the user.
7. For each selected organization, select a role in **Select role**.

<p align="center"><img src="images/create-new-user.png" width="800" alt="The Create New User dialog with two organizations selected and a role for each."></p>

8. Click **Create**.
9. Give the email address and the first password to the user.
10. Tell the user to change the password after they log in for the first time.

Result: the user can log in and work in the selected organizations.

> Note: EpicStaff does not send an email to the user. EpicStaff also does not make the user change the password. The user changes it with **Change password** on their profile.

> Note: The **Make Superadmin** switch gives the user full access to all organizations. A superadmin does not need organizations in the table.

> Note: If EpicStaff cannot load the organizations, the dialog shows an error and **Retry**. Until the organizations load, you can create only a superadmin.

## Add an existing user to an organization

### Before you start

- Your role must allow you to create memberships in the organization. The built-in role **Org Admin** allows it.
- If you are a superadmin, the **Users** tab shows **Create User** in place of **Add Membership**. Follow [Change the organizations of a user as a superadmin](#change-the-organizations-of-a-user-as-a-superadmin).

### Steps

1. Open the [Administration](Administration) page.
2. Click the **Users** tab.
3. Click **Add Membership**.

<p align="center"><img src="images/org-admin-users-tab.png" width="800" alt="The Users tab as an Org Admin sees it, with the Add Membership button."></p>

4. Click **User**.
5. Enter the email address of the user.
6. Click the line `Use "<email address>"` below the field.

<p align="center"><img src="images/add-membership-user.png" width="800" alt="The User field of the Add Membership dialog with an email address and the line to use it."></p>

7. In the table of organizations, select the check box of the organization.
8. In **Select role**, select a role for the user.
9. Click **Add**.

<p align="center"><img src="images/add-membership-org.png" width="800" alt="The Add Membership dialog with the organization selected, the role Viewer and the Add button."></p>

Result: the user is a member of the organization. The user sees it in the **Organizations** section of the menu at the bottom of the sidebar.

> Note: The list below **User** shows only the members of your organizations. Users from other organizations are not in it, so you enter their email address.

> Note: If the user has no account, EpicStaff shows "User not found." Ask a superadmin to create the account.

> Note: You cannot add a superadmin as a member. A superadmin has access to every organization. You also cannot add a deactivated account.

> Note: You can give only a role whose permissions you have yourself in that organization.

## Change the organizations of a user as a superadmin

### Before you start

- You must be a superadmin.

### Steps

1. Open the [Administration](Administration) page.
2. Click the **Users** tab.
3. In the row of the user, click the edit icon (pencil). Its tooltip is **Edit user**.

<p align="center"><img src="images/admin-user-edit-icon.png" width="800" alt="The edit icon in the Actions column of a user on the Users tab."></p>

4. To add the user to an organization, select the check box of the organization.
5. For each new organization, select a role in **Select role**.
6. To remove the user from an organization, clear the check box of the organization.
7. Click **Save**.

<p align="center"><img src="images/edit-user-add-org.png" width="800" alt="The Edit User dialog with a second organization selected and a role for it."></p>

Result: the user is a member of each selected organization, with the selected role.

## Change the role of a member

1. On the **Users** tab, find the member.
2. Click the edit icon (pencil) of the member. Its tooltip is **Edit user**.
3. In **Select role**, select a different role.
4. Click **Save**.

<p align="center"><img src="images/edit-user-role.png" width="800" alt="The Edit User dialog with the list of roles open for one organization."></p>

Result: the member has the new role in this organization.

> Note: You cannot change your own role.

## Remove a member from one organization

### Before you start

- Your role must have the **Delete** permission for **Memberships** in the organization. The built-in role **Org Admin** has it.

### Steps

1. On the **Users** tab, find the member.
2. Click the edit icon (pencil) of the member. Its tooltip is **Edit user**.
3. In the table of organizations, clear the check box of the organization.
4. Click **Save**.

<p align="center"><img src="images/edit-user-remove-org.png" width="800" alt="The Edit User dialog with the check box of one organization cleared."></p>

Result: the user is no longer a member of this organization. The other memberships of the user do not change. EpicStaff deletes the API keys of the user in this organization. The user is no longer the owner or the last editor of the items in this organization.

## Remove a member from all your organizations

### Before you start

- Your role must have the **Delete** permission for **Memberships** in the organizations.
- You must not be a superadmin. A superadmin does not see **Remove from your organizations**. A superadmin removes memberships with [Change the organizations of a user as a superadmin](#change-the-organizations-of-a-user-as-a-superadmin).

### Steps

1. On the **Users** tab, find the member.
2. Click the delete icon of the member. Its tooltip is **Remove from your organizations**.
3. Read the list of organizations in the dialog.
4. Click **Remove**.

<p align="center"><img src="images/remove-from-organizations.png" width="800" alt="The dialog that removes a member from your organizations, with the list of organizations."></p>

Result: the user is no longer a member of any organization where you can remove members. EpicStaff deletes the API keys of the user in these organizations. The user is no longer the owner or the last editor of the items in these organizations.

## Deactivate or reactivate an account

A deactivated user cannot log in. The account and its memberships stay, and you can reactivate the account later.

### Before you start

- You must be a superadmin.
- You cannot deactivate your own account.

### Steps

1. On the **Users** tab, find the user.
2. Click the pause icon of the user. Its tooltip is **Deactivate account**.
3. Click **Deactivate**.

<p align="center"><img src="images/deactivate-account.png" width="800" alt="The Deactivate account dialog."></p>

Result: EpicStaff shows "Account deactivated." The user cannot log in.

To reactivate the account, click the play icon of the user. Its tooltip is **Reactivate account**. Then click **Reactivate**.

## Delete an account permanently

A permanent delete removes the account, its memberships and its API keys. You cannot restore a deleted account.

### Before you start

- You must be a superadmin.
- You cannot delete your own account.

### Steps

1. On the **Users** tab, find the user.
2. Click the delete icon of the user. Its tooltip is **Delete account permanently**.
3. Read the dialog. It tells how many organizations the user loses and how many API keys stop working.
4. Type the text that the dialog shows: `delete-` and the email address of the user.
5. Click **Delete permanently**.

<p align="center"><img src="images/delete-account.png" width="800" alt="The Delete User Account dialog with the confirmation text entered."></p>

Result: EpicStaff shows "Account deleted permanently." The user is not on the **Users** tab.
