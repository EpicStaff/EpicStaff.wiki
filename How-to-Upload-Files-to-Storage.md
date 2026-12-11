<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/files/components/create-folder-dialog/, frontend/src/app/features/files/services/storage-upload.service.ts, frontend/src/app/features/files/utils/upload-limits.utils.ts, frontend/src/app/features/files/utils/upload-error.utils.ts, src/django_app/tables/validators/file_upload_validator.py, src/django_app/tables/services/storage_service/archive_unpacking/inspection.py -->
This page shows how to upload files from your computer to Storage, and how to create an empty folder.

## Upload files

### Before you start

- Your role must have the **Create** permission for **Storage (Files)**.
- To replace a file that is already in the folder, your role must also have the **Edit** permission for **Storage (Files)**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Files** tab.
3. Click **Add files**.

<p align="center"><img src="images/storage-add-files-button.png" width="800" alt="The Files tab of Storage with the Add files button."></p>

4. In **Destination folder**, select the folder for the files. If you select no folder, EpicStaff puts the files in the top folder.
5. To put the files into a new folder, enter its name in **Organize into folder**.
6. Drag the files into the dialog, or click the area and select the files.

7. Click the confirm icon (✓) at the top of the dialog.

<p align="center"><img src="images/add-files.png" width="800" alt="The Add files dialog with three files, one to unpack and one that EpicStaff does not accept."></p>

Result: the files are on the **Files** tab. EpicStaff unpacks each compressed file into a new folder with the same name.

> Note: The dialog shows the largest size of a file and of a compressed file. The person who installed EpicStaff sets these limits.

> Note: If a file with the same name is already in the folder, EpicStaff asks you. **Replace** puts the new file in place of the old one. Without the **Edit** permission, the button is **Skip and upload**: EpicStaff uploads only the other files. **Cancel** stops the whole upload.

> Note: Your organization has a storage quota, and files in the Recycle Bin also use it. If the files do not fit, the upload shows **Quota exceeded**, or EpicStaff permanently deletes the oldest items in the Recycle Bin. See [How much you can store](Storage#how-much-you-can-store).

> Note: EpicStaff does not accept program files and scripts, RAR and 7Z files, or compressed files with a password. **View all** in the dialog shows the full list. Such a file shows **Invalid file type** in the list. Remove it with the × icon before you click the confirm icon.

> Note: A ZIP file must use the standard Deflate compression, or no compression. A ZIP file with bzip2 or LZMA compression shows **Rejected**.

## Create an empty folder

### Steps

1. On the **Files** tab, click the plus icon (+) next to **Folders**. Its tooltip is **Create folder**.

<p align="center"><img src="images/storage-create-folder-icon.png" width="800" alt="The Create folder icon next to Folders on the Files tab."></p>

2. In **Organize into folder**, enter the name of the folder.
3. Click the confirm icon (✓).

<p align="center"><img src="images/storage-create-folder.png" width="800" alt="The Add files dialog with the name of a new folder."></p>

Result: the new folder is on the **Files** tab.
