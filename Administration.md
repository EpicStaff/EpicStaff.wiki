<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/role-base-access/pages/, frontend/src/app/features/role-base-access/components/user-sidebar-menu/, frontend/src/app/layouts/main-layout/sidenav/sidenav.component.html, src/django_app/rbac/governance/ -->
# Administration

Administration is the page where you manage the organizations of EpicStaff, their members, their roles and their API keys.

## Why you need it

EpicStaff keeps the work of each organization apart. Flows, agents, files and secrets belong to one organization, and only its members can use them. For example, the maintenance department and the logistics department can each have their own organization. On the Administration page, you decide who works in which organization and what each person can do there.

## How to open it

At the bottom of the sidebar, click the name of your organization. A menu opens. In the menu, click **Administration**.

You see the menu item only if a role of yours gives you access to the page, in at least one organization.

## The tabs of the page

The page heading is **Overview**. You see a tab only if your role has the permission for it.

- **Main**: numbers for the whole installation and a card for each organization. Only a superadmin sees this tab.
- **Organizations**: the list of organizations, with their administrators, their members, their data retention and their audit visibility.
- **Users**: the members of the organizations, with their role, their organization, their last activity and their status.
- **Roles**: the built-in roles and the custom roles. For more information, see [Roles and permissions](Roles-and-Permissions).
- **API Keys**: the API keys of all members, with their status. Here you can revoke or delete a key. You create your own keys on your profile.
- **Plugins**: the plugins of the installation. Only a superadmin sees this tab, and only when plugins are turned on.

## Users, accounts and members

A user has one account and can be a member of several organizations. In each organization, the member has exactly one role.

Only a superadmin can create an account. The superadmin sets the first password. The user must change it after they log in for the first time. EpicStaff does not make them do this. EpicStaff does not send an invitation email.

An organization administrator can add an existing user to an organization as a member. The administrator can also change the role of a member or remove the member. You cannot change your own role.

When a member is removed from an organization, EpicStaff deletes the API keys of that member in that organization.

## Organizations

Only a superadmin can create, deactivate or delete an organization. An organization administrator can edit the settings of the organization, for example its data retention.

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
- [AI models](AI-Models) and secrets belong to one organization.
- The [audit](Audit) of an organization shows what its members changed.

## Step-by-step instructions

- [How to add a member](How-to-Add-a-Member)
- [How to create a custom role](How-to-Create-a-Custom-Role)
- [How to create an API key](How-to-Create-an-API-Key)
