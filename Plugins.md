<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/plugins/, frontend/src/app/features/configure-models/pages/settings-page/settings-page.component.ts, src/django_app/plugins/, scripts/envtool.py -->
A plugin is an addition to EpicStaff that a superadmin installs, with its own pages or its own backend. For example, a plugin can add a page for a task that your organization needs and that EpicStaff does not have.

## Why you need them

Each organization has its own processes. A plugin adds a function to EpicStaff without a change to EpicStaff itself. The members open the plugin from the sidebar of EpicStaff, and they log in with their EpicStaff account.

## Before it is available

Plugins are an optional feature. The person who installs EpicStaff turns them on with the setup tool. Plugins need EpicStaff on a host name with HTTPS, not on an IP address. See [How to install EpicStaff](How-to-Install-EpicStaff).

## Who does what

- A superadmin installs plugins and gives them to organizations. This is on the **Plugins** tab of the [Administration](Administration) page.
- Members of an organization open a plugin from **Apps** in the sidebar. A member sees a plugin only if their role has its **View** permission.

## The review before an install

A plugin comes as a `.esplugin` file. Before EpicStaff installs it, a superadmin reviews what the plugin may do:

- **Access to EpicStaff**: the items that the plugin can read or change.
- **Permissions for people**: the permissions that the plugin adds to the roles.
- **Outbound hosts**: the internet addresses that the backend of the plugin can reach. All other addresses are refused.
- **Signature**: if the package is not signed by a key that your installation trusts, it is **Untrusted**. Then the superadmin must confirm the risk before the install.

If the plugin can create, edit or run flows, or create or edit tools, virtual environments or custom libraries, the review shows a warning. Through these items, the plugin can run code of its choice in EpicStaff. The outbound hosts do not apply to that code.

## Plugin activity

The **Plugin activity** tab of **Settings** shows which plugins act in the organization and what they changed. You see it if your role has the **View** permission for **Flow Session Audit**.

## Stop or remove a plugin

- **Suspend…** stops a plugin in one organization. **Resume** starts it again.
- **Delete data…** deletes everything that the plugin owns in one organization. It does not go to the **Recycle Bin**.
- **Uninstall…** stops the plugin in all organizations. Every flow that uses the items of the plugin also stops. The dialog shows the date until which EpicStaff keeps the data of the plugin. Until then, **Reinstall** brings the plugin back with its data.
- **Delete permanently…** deletes the plugin and its data. It does not go to the **Recycle Bin**.

An action that ends with "…" opens a dialog first. The dialog shows what the action stops or deletes.

## Upgrade a plugin

To upgrade a plugin, a superadmin uploads the new version with **Upload plugin**. The page of the plugin then has a button with the new version, for example "Upgrade to 1.2.0…". It opens the review of the new version, with what changes since the installed version. Before the upgrade changes the database of the plugin, EpicStaff makes a backup. If the upgrade fails, the page shows what you can do, for example **Retry**, **Cancel upgrade** or **Restore backup…**.

## Settings and limits of a plugin

A plugin with its own backend has more tabs on its page. **Settings** holds the values that the plugin needs. When you save them, the plugin starts again. **Limits** sets how many resources the plugin can use, up to the maximum of the installation.

## How it works with other parts

- [Roles and permissions](Roles-and-Permissions) decide which members see a plugin.
- [Audit](Audit): **Plugin activity** shows what plugins did in the organization.

## Step-by-step instructions

- [How to install a plugin](How-to-Install-a-Plugin)
