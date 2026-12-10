<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/plugins/, frontend/src/app/features/configure-models/pages/settings-page/settings-page.component.ts, src/django_app/plugins/, scripts/envtool.py -->
A plugin is an addition to EpicStaff that a superadmin installs, with its own pages or its own backend. For example, a plugin can add a page for a task that your organization needs and that EpicStaff does not have.

## Why you need them

Each organization has its own processes. A plugin adds a function to EpicStaff without a change to EpicStaff itself. The members open the plugin from the sidebar of EpicStaff, and they log in with their EpicStaff account.

## Before it is available

Plugins are an optional feature. Your administrator turns them on with the setup tool of EpicStaff. Plugins need EpicStaff on a host name with HTTPS, not on an IP address. See [How to install EpicStaff](How-to-Install-EpicStaff).

## Who does what

- A superadmin installs plugins and gives them to organizations. This is on the **Plugins** tab of the [Administration](Administration) page.
- Members of an organization open a plugin from **Apps** in the sidebar. A member sees a plugin only if their role has its **View** permission.

## The review before an install

A plugin comes as a `.esplugin` file. Before EpicStaff installs it, a superadmin reviews what the plugin may do:

- **Access to EpicStaff**: the items that the plugin can read or change.
- **Permissions for people**: the permissions that the plugin adds to the roles.
- **Outbound hosts**: the internet addresses that the backend of the plugin can reach. All other addresses are refused.
- **Signature**: if the package is not signed by a key that your installation trusts, it is **Untrusted**. Then the superadmin must confirm the risk before the install.

If the plugin can create or edit flows, tools, virtual environments or custom libraries, the review shows a warning. Through these items, the plugin can run code of its choice in EpicStaff. The outbound hosts do not apply to that code.

## Plugin activity

The **Plugin activity** tab of **Settings** shows which plugins act in the organization and what they changed. You see it if your role has the **View** permission for the audit.

## Stop or remove a plugin

- **Suspend…** stops a plugin in one organization. **Resume** starts it again.
- **Uninstall…** stops it in all organizations. EpicStaff keeps its data for some time, so that you can reinstall it.
- **Delete permanently…** deletes the plugin and its data. It does not go to the **Recycle Bin**.

## How it works with other parts

- [Roles and permissions](Roles-and-Permissions) decide which members see a plugin.
- [Audit](Audit): **Plugin activity** shows what plugins did in the organization.

## Step-by-step instructions

- [How to install a plugin](How-to-Install-a-Plugin)
