<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/files/components/add-to-flow-dialog/, frontend/src/app/features/files/components/select-storage-files-dialog/, frontend/src/app/features/files/components/storage-details-dialog/, frontend/src/app/visual-programming/components/flow-files-button/, src/django_app/tables/services/base_node_payload_service.py -->
This page shows how to add files and folders from Storage to a flow, in the flow editor or in Storage.

A flow can use only the files and folders that you add to it. An agent in the flow also needs a surface that gives access to them. See [Surfaces](Surfaces#files-in-flows).

## Before you start

- Upload the files to Storage. See [How to upload files to Storage](How-to-Upload-Files-to-Storage).
- Your role must allow you to edit flows and to view files.

## Add files in the flow editor

### Steps

1. Open the flow in the flow editor.
2. Click **Add files**.
3. Select the check box of each file or folder for the flow.

4. Click the save icon at the top of the dialog. Its tooltip is **Save changes**.

<p align="center"><img src="images/select-files-from-storage.png" width="800" alt="The Select Files From Storage dialog in the flow editor with one folder and one file selected."></p>

Result: EpicStaff shows "Files updated successfully". The flow has these files.

## Add a file or a folder in Storage

### Steps

1. In the sidebar, click **Storage**.
2. On the **Files** tab, open the menu of the file or the folder.
3. Click **Add to flow**.
4. In **Flow**, select the flows.
5. Click **Add**.

Result: the selected flows have the file or the folder.

> Note: When you add a folder, the flow has all files in it, also the files that you add to the folder later.

> Note: **View details** of a file shows the flows that use it, under **USED IN FLOWS**. **Remove from flow** (1) there takes the file out of a flow.

<p align="center"><img src="images/file-details.png" width="430" alt="The details of a file with the flows that use it."></p>
