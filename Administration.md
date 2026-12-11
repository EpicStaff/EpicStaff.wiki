<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/role-base-access/pages/, frontend/src/app/features/role-base-access/components/user-sidebar-menu/, frontend/src/app/features/role-base-access/components/create-organization-dialog/, frontend/src/app/features/role-base-access/utils/delete-impact-message.util.ts, frontend/src/app/layouts/main-layout/sidenav/sidenav.component.html, src/django_app/rbac/governance/ -->
Administration is the page where you manage the organizations of EpicStaff, their members, their roles and their API keys.

## Why you need it

EpicStaff keeps the work of each organization apart. Flows, agents, files and secrets belong to one organization, and only its members can use them. For example, the maintenance department and the logistics department can each have their own organization. On the Administration page, you decide who works in which organization and what each person can do there.

## How to open it

At the bottom of the sidebar, click the name of your organization (1). A menu opens. In the menu, click **Administration** (2). The list of organizations (3) in the same menu changes the organization that you work in.

<p align="center"><img src="images/account-menu.png" width="800" alt="The account menu at the bottom of the sidebar, with Administration, Dashboard and the list of organizations."></p>

You see the menu item only if a role of yours gives you access to the page, in at least one organization. Under **Administration**, the same menu can also show **Dashboard**. For more information, see [Dashboard](Dashboard).

## The tabs of the page

The page heading is **Administration**. The tabs (1) are at the top of the page. You see a tab only if your role has the permission for it.

- **Main**: numbers for the whole installation and a card for each organization. Only a superadmin sees this tab.
- **Organizations**: the list of all organizations that you have access to. It shows the members with the **Org Admin** role, the number of members, the data retention and the audit visibility.
- **Users**: the members of the organizations, with their role, their organization and the status of the account. The icons in the row of a user (2) edit, deactivate and delete the account.
- **Roles**: the built-in roles and the custom roles. For more information, see [Roles and permissions](Roles-and-Permissions).
- **API Keys**: the API keys of all members, with their status. Here you can revoke or delete a key. You create your own keys on your profile.
- **Plugins**: the plugins of the installation. Only a superadmin sees this tab, and only when plugins are turned on.

<p align="center"><img src="images/administration-users.png" width="800" alt="The Administration page on the Users tab, with the tabs at the top and the action icons of a user."></p>

## Users, accounts and members

A user has one account and can be a member of several organizations. In each organization, the member has exactly one role.

Only a superadmin can create an account. The superadmin sets the first password. Tell the user to change it after they log in for the first time. EpicStaff does not force the change. EpicStaff does not send an invitation email.

A member with the **Org Admin** role can add an existing user to the organization as a member. This member can also change the role of a member or remove the member. You cannot change your own role.

Only a superadmin can deactivate an account or delete it permanently. A deactivated user cannot log in, but keeps the memberships. A superadmin can reactivate the account later. A permanent delete also removes all memberships and API keys of the user. You cannot restore the account. See [Deactivate or reactivate an account](How-to-Add-a-Member#deactivate-or-reactivate-an-account) and [Delete an account permanently](How-to-Add-a-Member#delete-an-account-permanently).

When a member is removed from an organization, EpicStaff deletes the API keys of that member in that organization.

## Organizations

Only a superadmin can create, deactivate or delete an organization. A member with the **Org Admin** role can edit the organization in the **Edit organization** dialog. This dialog changes the name of the organization, its members and their roles, and these settings:

<p align="center"><img src="images/edit-organization.png" width="800" alt="The Edit organization dialog with the retention, audit visibility and dashboard update settings."></p>

- The data retention (1). See [Audit](Audit#data-retention).
- **Audit visibility for members** (2). See [Audit](Audit#audit-visibility).
- **Dashboard updates** (3): how often EpicStaff updates the data of the [Dashboard](Dashboard).

> [!WARNING]
> When a superadmin deletes an organization, EpicStaff deletes all its data permanently. This includes its flows, files, virtual environments, custom libraries and website chats. You cannot restore the organization or its data.

When a superadmin deactivates an organization, EpicStaff keeps all its data. Its members cannot use the organization until a superadmin activates it again.

You cannot delete these organizations:

- The first organization, which EpicStaff creates together with the first superadmin.
- The last active organization.

Before the delete, EpicStaff shows the number of items of each kind that it deletes. To confirm, you type `delete-` and the name of the organization, for example `delete-Maintenance`. If EpicStaff cannot delete the files of the organization, it does not delete the organization. Try again later.

If you are a member of several organizations, you work in one of them at a time. To change the organization, open the menu at the bottom of the sidebar. In the **Organizations** section, click the organization.

## Your profile

Your profile shows your organizations and your role in each of them. To open it, open the menu at the bottom of the sidebar and click your name.

On the profile, you can:

- Change your name and your picture with **Edit**.
- Change your password with **Change password**.
- Create and manage your API keys on the **API Keys** tab.

> Note: When you change your password, EpicStaff logs you out in all other browsers and revokes all your API keys. Other systems that use these keys stop working until you create new keys.

## How it works with other parts

- [Roles and permissions](Roles-and-Permissions) set what each member can do.
- The [Dashboard](Dashboard) shows the activity of an organization.
- [AI models](AI-Models) and secrets belong to one organization.
- The [audit](Audit) of an organization shows what its members changed.

## Step-by-step instructions

- [How to add a member](How-to-Add-a-Member)
- [How to create a custom role](How-to-Create-a-Custom-Role)
- [How to create an API key](How-to-Create-an-API-Key)
