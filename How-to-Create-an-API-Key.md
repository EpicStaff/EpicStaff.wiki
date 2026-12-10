<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/role-base-access/pages/profile-page/api-keys-tab/, frontend/src/app/features/role-base-access/components/create-api-key-dialog/, frontend/src/app/features/role-base-access/pages/overview-page/api-keys-tab/, src/django_app/rbac/identity/api_keys/ -->
An API key lets another system use EpicStaff in your name. For example, the system that receives maintenance requests can run a flow for each new request. The key acts as you, with your permissions, in the organization where you created it.

## Before you start

- Open the organization where the key must work. Each member can have at most five active keys in one organization.

## Steps

1. At the bottom of the sidebar, click the name of your organization.
2. In the menu, click your name.
3. Click the **API Keys** tab.
4. Click **Create API key**.
5. In **Name**, enter a name for the key. It must have 3 to 30 characters.
6. In **Expiration**, select how long the key stays valid.
7. If you selected **Custom...**, enter the number of days in **Number of days**.
8. Click **Create API key**.
9. Copy the key from **Your new API key** and keep it in a safe place.
10. Click **Done**.

Result: the key is on the **API Keys** tab of your profile.

> Note: EpicStaff shows the key only one time. If you lose it, create a new key.

> Note: When you change your password, EpicStaff revokes all your API keys.

> Note: A member with the **Org Admin** role can see the keys of all members on the [Administration](Administration) page. On its **API Keys** tab, this member can revoke or delete them.
