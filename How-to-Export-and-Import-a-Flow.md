<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/flows/pages/flows-list-page/, frontend/src/app/features/flows/components/import-flow-options-popover/, frontend/src/app/features/flows/components/import-result-dialog/, frontend/src/app/features/flows/components/import-review-dialog/, frontend/src/app/shared/services/export-options-dialog/, src/django_app/tables/import_export/strategies/graph.py -->
This page shows how to export a flow to a file and how to import it into an organization.

## Export a flow

### Before you start

- Your role must have the **Export** permission for **Flows**.

### Steps

1. In the sidebar, click **Flows**.
2. Open the menu of the flow.
3. Click **Export**.
4. If the flow uses knowledge collections and the other organization does not have them, keep **Include knowledge data** selected.
5. Click **Export**.

Result: EpicStaff shows "Export started. Follow it in Exports and imports." When the file is ready, your browser downloads it.

> Note: To export several flows, click **Export** on the **Flows** page, select the flows and click the export button.

## Import a flow

### Before you start

- Get the export file. It is a ZIP file, or a JSON file from an earlier release.
- Your role must have the **Create** permission for **Flows**.

### Steps

1. In the sidebar, click **Flows**.
2. Click **Import**.
3. Select the file.
4. If EpicStaff shows **Review Import**, open each code block and read the code.
5. In **Review Import**, open each model configuration and check its address and its secrets.
6. Click **Import**.
7. When the import is done, read the list of **Created** and **Reused** items.
8. Open each imported model configuration and select its provider key.
9. Open each **Schedule Trigger** of the flow and turn on **Is active**.

Result: the flow is on the **Flows** page.

> Note: The cog icon next to **Import** opens **Import options**. With **Preserve Flow UUIDs**, the flow keeps its ID from the other installation. With **Replace existing**, the import replaces the flow with the same ID in this organization. EpicStaff saves the old flow first as a flow version named "Before import".

> Note: A flow with trigger nodes needs the **Use** permission for **Flows**. Code that reads secrets needs the **Use** permission for **Secrets**.

For what an export contains and what it does not contain, see [Import and export](Import-and-Export).
