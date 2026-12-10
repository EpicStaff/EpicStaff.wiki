<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/plugins/pages/plugins-admin-page/, frontend/src/app/features/plugins/components/plugin-upload-dialog/, frontend/src/app/features/plugins/components/plugin-review-panel/, frontend/src/app/features/plugins/components/plugin-grant-dialog/ -->
This page shows how a superadmin installs a plugin and gives it to an organization.

## Before you start

- You must be a superadmin.
- Plugins must be turned on in your installation.
- Get the plugin package. It is a `.esplugin` file.

## Steps

1. Open the [Administration](Administration) page.
2. Click the **Plugins** tab.
3. Click **Upload plugin**.
4. Drag the package into the dialog, or click the area and select the package.
5. Click **Upload**.
6. In **Review plugin package**, read each section, for example **Access to EpicStaff** and **Outbound hosts**.
7. If you accept an **Untrusted** package, select **I understand the risk and want to install this untrusted package.**
8. Approve the package.
9. Open the plugin.
10. Click the **Organizations** tab.
11. Click **Grant**.
12. In **Organization**, select the organization.
13. Click **Grant**.

Result: the members of the organization see the plugin under **Apps** in the sidebar, if their role has its **View** permission.

> Note: **Grant** is available only while the plugin runs.

> Note: If you do not accept what the plugin may do, click **Reject**. EpicStaff deletes the package.
