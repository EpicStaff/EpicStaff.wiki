<!-- page-type: how-to -->
<!-- covers: src/shared/epicstaff_storage/, src/django_app/tables/services/converter_service.py, src/django_app/tables/services/base_node_payload_service.py, src/django_app/tables/services/code_run_targets.py, src/sandbox_new/worker/infrastructure/execution/code_wrapper.py, frontend/src/app/visual-programming/components/node-panels/shared/storage-grants-field/, frontend/src/app/visual-programming/core/helpers/storage-grants.util.ts, frontend/src/app/user-settings-page/tools/custom-tool-editor/create-custom-tool-dialog/ -->
This page shows how the code of a **Python Node** or a custom tool reads, writes and lists files on the **Files** tab of Storage.

For example, the code reads a list of printer error codes from Storage. Then it writes a short report about a request to the folder of the session.

## Before you start

- Upload the files to Storage. See [How to upload files to Storage](How-to-Upload-Files-to-Storage).
- For a **Python Node**, add the files or their folder to the flow. See [How to add files to a flow](How-to-Add-Files-to-a-Flow).
- For a custom tool, give the agent the files with a surface. See [Surfaces](Surfaces#what-a-surface-contains).
- If the agent of the custom tool runs in a flow, also add the same files or their folder to the flow. Otherwise the code gets `Access denied`. See [Files in flows](Surfaces#files-in-flows).

## Give the code access to Storage

### Steps for a Python node

1. Open the flow in the flow editor.
2. Open the **Python Node**.
3. In **File access**, select the actions that the code needs: **Read**, **Write** or **Delete**.

4. Click **Save**.

<p align="center"><img src="images/python-file-access.png" width="800" alt="The File access field of a Python node with Read and Write selected."></p>

Result: the code of the node can use the files of the flow with the selected actions. It can use the folder of its session with all actions.

### Steps for a custom tool

1. In the sidebar, click **Tools**.
2. Click the **Custom** tab.
3. Open the custom tool.
4. Turn on **Enable Storage**.
5. Click the save icon (✓) at the top of the dialog.

<p align="center"><img src="images/custom-tool-storage.png" width="800" alt="A custom tool with Enable Storage turned on."></p>

Result: the code of the tool can use the files from [Before you start](#before-you-start). It can also use the folder of its session, `sessions/<session_id>/`, with all actions.

> Note: If you cannot select an action in **File access**, your role does not have the permission for it. The tooltip names the permission.

## Read a file

Import the storage object, then read the file with its path from the top folder of Storage:

```python
from epicstaff_storage import storage

def main():
    codes = storage.read("Printer manuals/error-codes.txt")
    return {"lines": len(codes.splitlines())}
```

## Write a file

The new file goes to the path that the code gives. For the results of one session, use the folder of the session:

```python
from epicstaff_storage import storage

def main(request_text):
    report = "Request: " + request_text
    storage.write(f"sessions/{session_id}/request-report.txt", report)
    return {"report": "request-report.txt"}
```

When the session ends without an error, click **Files** on the session page to download the files that the code wrote. See [Sessions](Sessions#the-session-page).

> Note: When you test the code of a **Python Node** with **Run test**, `session_id` is not available. The test has its own folder under `test-runs/`.

## List a folder

```python
from epicstaff_storage import storage

def main():
    items = storage.list("Printer manuals")
    return {"files": [item["name"] for item in items if item["type"] == "file"]}
```

`list` gives one folder. To get all files in the folders below it too, use `walk`.

## If the code cannot use a file

If the code uses a file that it cannot use, the code stops with a message that starts with `Access denied`. For example:

- The file is not in the flow, or not in the surface. The message lists the allowed paths.
- The action is not selected in **File access**.
- The file is in the **Recycle Bin**.
- The code writes a program file, for example an EXE file.

For all functions and messages, see [Storage](Python-Code-Reference#storage) and [Messages](Python-Code-Reference#messages) in the Python code reference.
