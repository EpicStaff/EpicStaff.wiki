<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/flows/pages/flows-list-page/, frontend/src/app/features/flows/components/import-flow-options-popover/, frontend/src/app/features/flows/components/import-result-dialog/, frontend/src/app/features/flows/components/import-review-dialog/, frontend/src/app/shared/services/export-options-dialog/, src/django_app/tables/import_export/strategies/graph.py -->
This page shows how to export a flow to a file and how to import it into an organization.

## Export a flow

### Before you start

- Your role must have the **Export** permission for **Flows**.
- The flow must not use a virtual environment with custom libraries. Otherwise the export fails. See [Import and export](Import-and-Export#what-an-export-does-not-contain).

### Steps

1. In the sidebar, click **Flows**.
2. Open the menu of the flow.
3. Click **Export**.

<p align="center"><img src="images/flow-menu-export.png" width="800" alt="The menu of a flow on the Flows page with Export."></p>

4. If the flow uses knowledge collections and the other organization does not have them, keep **Include knowledge data** selected.
5. Click **Export**.

<p align="center"><img src="images/flow-export-dialog.png" width="460" alt="The Export 1 flow dialog with Include knowledge data."></p>

Result: EpicStaff shows "Export started. Follow it in Exports and imports." When the file is ready, your browser downloads it.

## Export several flows

### Steps

1. In the sidebar, click **Flows**.
2. Click **Export** at the top of the page.

<p align="center"><img src="images/flows-export-button.png" width="800" alt="The Flows page with the Export button."></p>

3. Select the check box of each flow.
4. Click the export button. Its label shows the number of flows, for example **Export 2 flows**.

<p align="center"><img src="images/flows-export-several.png" width="800" alt="Two selected flows and the Export 2 flows button."></p>

5. If the flows use knowledge collections and the other organization does not have them, keep **Include knowledge data** selected.
6. Click **Export**.

Result: EpicStaff exports the flows into one file. When the file is ready, your browser downloads it.

## Import a flow

### Before you start

- Get the export file. It is a ZIP file, or a JSON file from an earlier release.
- Your role must have the **Create** permission for **Flows**.
- Your role must also have the **Create** permission for each other kind of item that the import creates, for example agents and tools. If one is missing, EpicStaff imports nothing. See [Import and export](Import-and-Export#how-an-import-works).
- For **Replace existing**, your role must also have the **Edit** permission for **Flows**.
- If the file has trigger nodes, your role must also have the **Use** permission for **Flows**. See [Permissions reference](Permissions-Reference#the-use-permission-for-flows).

### Steps

1. In the sidebar, click **Flows**.
2. Click **Import**.

<p align="center"><img src="images/flows-import-button.png" width="800" alt="The Flows page with the Import button."></p>

3. Select the file.
4. If EpicStaff shows **Review Import**, open each code block and read the code.
5. If EpicStaff shows **Review Import**, open each model configuration and check its address and its secrets.
6. If EpicStaff shows **Review Import**, click **Import**.
7. When the import is done, read the list of **Created** and **Reused** items.
8. Open each imported model configuration and select its provider key.
9. Open each **Schedule Trigger** of the flow and turn on **Is active**.

Result: the flow is on the **Flows** page.

> Note: EpicStaff shows **Review Import** only when the file has code or model configurations with an address or secrets. Otherwise the import starts when you select the file. If you click **Import** before you open all code blocks, EpicStaff asks you to confirm.

> Note: A flow with trigger nodes needs the **Use** permission for **Flows**. Code that reads secrets needs the **Use** permission for **Secrets**.

## Import options

The cog icon (1) next to **Import** opens **Import options** (2). EpicStaff keeps your choices for your next imports in this browser. **Reset to defaults** sets them back.

<p align="center"><img src="images/import-options.png" width="800" alt="The import options of the Flows page with three choices."></p>

| Option | What it does |
|---|---|
| **Preserve Flow UUIDs** | The flow keeps its ID from the other installation. The default is **No**. |
| **Replace existing** | The import replaces the flow with the same ID in this organization. It also replaces the subflows in the file. The flow keeps its sessions and flow versions. EpicStaff first saves the old flow as a flow version named "Before import". You see this option only when **Preserve Flow UUIDs** is **Yes** and your role has the **Edit** permission for **Flows**. |
| **Import labels** | The import adds the labels of the flow. A replaced flow gets exactly the labels from the file. The default is **Yes**. |

The **Import** button of **Import options** also asks you to select the file, the same as step 3.

For what an export contains and what it does not contain, see [Import and export](Import-and-Export).
