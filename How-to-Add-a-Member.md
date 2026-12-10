<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/role-base-access/pages/overview-page/users-tab/, frontend/src/app/features/role-base-access/components/create-user-dialog/, frontend/src/app/features/role-base-access/components/create-membership-dialog/, src/django_app/rbac/governance/memberships.py -->
A member is a user inside an organization. This page shows how to do two things:

- A superadmin creates an account for a new user and adds the user to organizations.
- A member with the **Org Admin** role adds a user who already has an account to an organization.

## Create an account for a new user

### Before you start

- You must be a superadmin.

### Steps

1. Open the [Administration](Administration) page.
2. Click the **Users** tab.
3. Click **Create User**.
4. In **Email**, enter the email address of the user.
5. In **Password**, enter a first password. It must have 8 to 40 characters.
6. In the table of organizations, select the check box of each organization for the user.
7. For each selected organization, select a role in **Select role**.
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

### Steps

1. Open the [Administration](Administration) page.
2. Click the **Users** tab.
3. Click **Add Membership**.
4. In **User**, find the user by name or email address, then select the user.
5. In the table of organizations, select the check box of the organization.
6. In **Select role**, select a role for the user.
7. Click **Add**.

Result: the user is a member of the organization. The user sees it in the **Organizations** section of the menu at the bottom of the sidebar.

> Note: If the user has no account, EpicStaff shows "User not found." Ask a superadmin to create the account.

> Note: You can give only a role whose permissions you have yourself in that organization.

## Change the role of a member

1. On the **Users** tab, find the member.
2. Click **Edit user**.
3. In **Select role**, select a different role.
4. Click **Save**.

> Note: You cannot change your own role.

## Remove a member

1. On the **Users** tab, find the member.
2. Click **Remove from your organizations**.
3. Click **Remove**.

Result: the user is no longer a member of your organizations. EpicStaff deletes the API keys of the user in these organizations.
