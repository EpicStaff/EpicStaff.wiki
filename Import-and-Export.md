<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/transfer-jobs/, frontend/src/app/shared/services/export-options-dialog/, frontend/src/app/features/flows/components/import-result-dialog/, frontend/src/app/features/flows/components/import-review-dialog/, frontend/src/app/features/flows/services/import-flow-settings.service.ts, src/django_app/tables/import_export/, src/django_app/tables/services/transfer_jobs/ -->
Export makes a file from your flows, agents, tools or knowledge collections. Import creates them from such a file in an organization. With export and import, you move work between organizations or between installations of EpicStaff.

## Why you need it

You often build a flow in one place and use it in another. For example, you build and test a flow for inspection reports in a test installation. Then you export it and import it into the installation that the maintenance department uses.

## What you can export

| Item | Where |
|---|---|
| Flows | **Export** on the **Flows** page, **Export** in the menu of a flow, or **Export flow** in the flow editor |
| Agents | **Export…** in the menu of the **Agents** section, or **Export** in the menu of an agent |
| Tools | **Export** on the **Tools** page, or **Export** in the menu of a tool |
| Knowledge collections | **Export collections** on the **Knowledge** tab, or **Export** in the menu of a collection |

An export also contains the items that the exported item uses. For example, a flow takes with it its agents, surfaces, tools, virtual environments and model configurations. For flows and agents, **Include knowledge data** also adds the knowledge collections with their documents. Then the file can get large.

## What an export does not contain

- The values of secrets. After an import, select the secrets again, for example the provider key of each model configuration.
- The content of key-value tables. A **Key-Value** node uses the table with the same name in the new organization, if there is one.
- The files of the flow in Storage.
- Virtual environments that use custom libraries. EpicStaff does not export them.
- Items that you do not have the **Export** permission for. EpicStaff tells you which items it left out.

## How an import works

EpicStaff creates the main item of the file each time. For the items that it uses, EpicStaff looks in the organization first. If the same item is already there, EpicStaff uses it again. The result shows the numbers of **Created** and **Reused** items.

Before some imports, EpicStaff shows **Review Import**. It opens when the file contains one of these items:

- Code, for example a custom tool, a **Python Node** or the expressions of a **Classification Decision Table**.
- A model configuration with its own address, for example a **Base URL**.
- A model configuration that uses secrets.

After the import, the code runs in your organization, and the model configurations send requests to their addresses. Read the code and check each address before you import. A model configuration shows its address or the tag **Uses secrets**. Open it to see the **Model**, the address and the names of the secrets.

After an import, each **Schedule Trigger** is off. Turn it on again when the flow is ready.

## Exports and imports

An export and the import of a ZIP file run as a job in the background. **Exports and imports** in the sidebar shows your jobs and their status: **Queued**, **Running**, **Completed** or **Failed**.

When an export is ready, your browser downloads the file. You can also download it again from **Exports and imports** until the time in **Available until**. By default, EpicStaff keeps an export file for 24 hours.

## Files from other releases

Each export file has an export file version. EpicStaff imports files of its own export file version and of earlier versions. It does not import a file with a newer version. For example, a release that supports version 6 refuses a file of version 7 with "File version 7 is newer than supported 6".

To see the export file version of your installation, open **Help** in the sidebar and click **About EpicStaff**. The version is in **Import/export format**.

## How it works with other parts

- [Roles and permissions](Roles-and-Permissions): an export needs the **Export** permission for the item. An import needs the **Create** permission.
- [Flows](Flows), [Agents](Agents), [Tools](Tools) and [Knowledge collections](Knowledge-Collections) are the items that you move.

## Step-by-step instructions

- [How to export and import a flow](How-to-Export-and-Import-a-Flow)
