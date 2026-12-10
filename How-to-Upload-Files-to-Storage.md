<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/files/components/create-folder-dialog/, frontend/src/app/features/files/services/storage-upload.service.ts, frontend/src/app/features/files/utils/upload-limits.utils.ts, frontend/src/app/features/files/utils/upload-error.utils.ts, src/django_app/tables/validators/file_upload_validator.py, src/django_app/tables/services/storage_service/archive_unpacking/inspection.py -->
This page shows how to upload files from your computer to Storage, and how to create an empty folder.

## Upload files

### Before you start

- Your role must have the **Create** permission for **Storage (Files)**.

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Files** tab.
3. Click **Add files**.
4. In **Destination folder**, select the folder for the files. If you select no folder, EpicStaff puts the files in the top folder.
5. To put the files into a new folder, enter its name in **Organize into folder**.
6. Drag the files into the dialog, or click the area and select the files.
7. Click the confirm icon (✓) at the top of the dialog.

Result: the files are on the **Files** tab. EpicStaff unpacks each compressed file into a new folder with the same name.

> Note: The dialog shows the largest size of a file and of a compressed file. Your administrator sets these limits.

> Note: If a file with the same name is already in the folder, EpicStaff asks you. **Replace** puts the new file in place of the old one. **Cancel** stops the whole upload.

> Note: EpicStaff does not accept program files and scripts, RAR and 7Z files, or compressed files with a password. **View all** in the dialog shows the full list.

> Note: A ZIP file must use the standard Deflate compression, or no compression. A ZIP file with bzip2 or LZMA compression shows **Rejected**.

## Create an empty folder

### Steps

1. On the **Files** tab, click the plus icon (+) next to **Folders**. Its tooltip is **Create folder**.
2. In **Organize into folder**, enter the name of the folder.
3. Click the confirm icon (✓).

Result: the new folder is on the **Files** tab.
