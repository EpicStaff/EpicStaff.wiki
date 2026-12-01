<!-- page-type: how-to -->
<!-- covers: src/shared/epicstaff_secrets/, src/shared/epicstaff_storage/, src/sandbox_new/worker/infrastructure/execution/code_wrapper.py, src/sandbox_new/worker/application/secret_scrubber.py, frontend/src/app/visual-programming/components/node-panels/python-node-panel/, frontend/src/app/user-settings-page/tools/custom-tool-editor/create-custom-tool-dialog/, src/django_app/tables/services/converter_service.py, src/django_app/tables/serializers/model_serializers/python_serializers.py -->
# How to use Storage and secrets in Python code

The code of a **Python Node** and of a custom tool can read secrets and work with the files in Storage. For example, the code can read a CSV file of spare parts, call an internal system with a key from a secret, and write a report back to Storage.

## Before you start

- Save the keys that the code needs as secrets. See [How to save a provider key as a secret](How-to-Save-a-Provider-Key-as-a-Secret).
- For a **Python Node**, add the files to the flow. See [How to add files to a flow](How-to-Add-Files-to-a-Flow).

## Read a secret

1. Open the **Python Node** or the custom tool.
2. In **Secrets**, select each secret that the code reads.
3. In the code, read the secret with `get_secret("name")`, where `name` is the name of the secret.
4. Save the node or the tool.

```python
def main():
    key = get_secret("Spare parts system key")
    # use the key to call the internal system
    return {"status": "ok"}
```

Result: the code gets the value of the secret as text.

> Note: The code can read only the secrets that are selected in **Secrets**. If the code names a secret in quotes that is not selected, EpicStaff does not save the node or the tool.

> Note: You do not need an import for `get_secret`.

> Note: In a production installation, EpicStaff replaces the value of a secret with `[REDACTED]` when the code prints it or returns it.

> Note: In the code editor, press Ctrl+Space (⌘I on macOS) to insert `get_secret` with the name of a secret.

## Read and write files

1. Open the **Python Node** or the custom tool.
2. If it is a **Python Node**, select the actions in **File access**: **Read**, **Write** or **Delete**.
3. If it is a custom tool, turn on **Enable Storage**.
4. In the code, import the storage object with `from epicstaff_storage import storage`.
5. Use the storage object to read and write files. Paths start at the top folder of Storage.
6. Save the node or the tool.

```python
from epicstaff_storage import storage

def main():
    parts = storage.read("Spare parts/stock.csv")
    lines = parts.splitlines()
    storage.write(f"sessions/{session_id}/stock-summary.txt", f"{len(lines)} lines")
    return {"lines": len(lines)}
```

Result: the code reads and writes files in Storage.

The storage object has these main functions:

- `read(path)` and `read_bytes(path)` read a text file or a binary file.
- `write(path, text)` and `write_bytes(path, data)` write a text file or a binary file.
- `list(path)` lists the files and folders of one folder. `walk(path)` lists all files below a folder.
- `exists(path)` and `info(path)` check a file and give its size and type.
- `delete(path)`, `delete_folder(path)`, `mkdir(path)`, `copy(source, target)` and `move(source, target)` change files and folders.

## Which files the code can use

- A **Python Node** can use the files and folders of the flow, with the actions that you selected in **File access**. It can also use the folder of its session, `sessions/<session_id>/`, with all actions.
- A custom tool with **Enable Storage** can use the files of the flow. When an agent calls the tool, it can use the files that the surface of the agent allows. It can also use the folder of its session.
- Without **Enable Storage**, a custom tool cannot use Storage.

If the code uses a file that it cannot use, the code stops with a message that starts with "Access denied". The message names the file and the allowed paths.

> Note: The code can never read the **Recycle Bin** or store program files, for example EXE files.

> Note: `session_id` and `org_id` are available in the code without an import.

## Where the new files go

A file goes to the path that the code gives. The folder of the session, `sessions/<session_id>/`, is a good place for the results of one session.

When the session ends, its page lists the files that the code wrote or changed. Click **Files** on the session page to see and download them.

> Note: If the code stops with an error, the files that it already wrote stay in Storage, but the session does not list them.
