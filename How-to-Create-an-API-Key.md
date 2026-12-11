<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/role-base-access/pages/profile-page/api-keys-tab/, frontend/src/app/features/role-base-access/components/create-api-key-dialog/, frontend/src/app/features/role-base-access/pages/overview-page/api-keys-tab/, src/django_app/rbac/identity/api_keys/ -->
An API key lets another system use EpicStaff in your name. For example, the system that receives maintenance requests can run a flow for each new request. The key acts as you, with your permissions, in the organization where you created it. This page shows how to create, revoke and delete your API keys.

## Create an API key

### Before you start

- Open the organization where the key must work. Each member can have at most five active keys in one organization.

### Steps

1. At the bottom of the sidebar, click the name of your organization.
2. In the menu, click your name.

<p align="center"><img src="images/api-key-menu.png" width="720" alt="The menu of the organization at the bottom of the sidebar, with your name at the top."></p>

3. Click the **API Keys** tab.
4. Click **Create API key**.

<p align="center"><img src="images/api-keys-tab.png" width="800" alt="The API Keys tab of My Profile with the Create API key button."></p>

5. In **Name**, enter a name for the key. It must have 3 to 30 characters.
6. In **Expiration**, select how long the key stays valid. The default is **90 days**. With **Never**, the key does not expire.
7. If you selected **Custom...**, enter the number of days in **Number of days**, from 1 to 3650.
8. Click **Create API key**.
9. Copy the key from **Your new API key** and keep it in a safe place.

<p align="center"><img src="images/api-key-created.png" width="592" alt="The dialog that shows the new API key one time, with a warning to store it."></p>

10. Click **Done**.

Result: the key is on the **API Keys** tab of your profile.

> Note: EpicStaff shows the key only one time. If you lose it, create a new key.

> Note: When you change your password, EpicStaff revokes all your API keys.

> Note: A member with the **Org Admin** role can see the keys of all members on the [Administration](Administration) page. On its **API Keys** tab, this member can revoke or delete them.

## Revoke or delete an API key

When you revoke a key, it stops working at once. It stays in the list with its status. When you delete a key, it also stops working, and EpicStaff removes it from the list. You cannot undo either action. If another person can know a key, revoke it at once.

A revoked key does not count in the limit of five active keys.

### Steps

1. At the bottom of the sidebar, click the name of your organization.
2. In the menu, click your name.
3. Click the **API Keys** tab.
4. In the row of the key, click one of these icons:
   - To revoke the key, click the pause icon. Its tooltip is **Revoke API key**.
   - To delete the key, click the delete icon. Its tooltip is **Delete API key**.

<p align="center"><img src="images/api-key-actions.png" width="800" alt="The API Keys tab with the icons in the Actions column of a key."></p>

5. In the dialog, click **Revoke** or **Delete**.

Result: EpicStaff shows that the key was revoked or deleted. Other systems that use the key can no longer use EpicStaff with it.
