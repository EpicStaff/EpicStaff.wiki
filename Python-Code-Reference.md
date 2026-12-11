<!-- page-type: reference -->
<!-- covers: src/sandbox_new/worker/infrastructure/execution/code_wrapper.py, src/crew/services/run_python_code_service.py, src/crew/services/graph/nodes/python_node.py, src/crew/utils/set_output_variables.py, src/django_app/tables/services/run_python_code_service.py, src/django_app/tables/services/code_run_targets.py, src/django_app/tables/services/converter_service.py, src/django_app/tables/services/base_node_payload_service.py, src/django_app/tables/serializers/model_serializers/python_serializers.py, src/django_app/tables/services/secrets/, src/shared/epicstaff_secrets/, src/shared/epicstaff_storage/, src/shared/secret_scrubber.py, src/shared/dotdict/dotdict.py, src/django_app/django_app/settings/execution_timeout.py -->
This page lists what the code of a **Python Node** or a custom tool can use, and the messages that the code can get. Use it when you write or check the code.

For the procedures, see:

- [How to write a Python node](How-to-Write-a-Python-Node)
- [How to read a secret in Python code](How-to-Read-a-Secret-in-Python-Code)
- [How to read and write Storage files in Python code](How-to-Read-and-Write-Storage-Files-in-Python-Code)

## Available without an import

| Name | What it gives |
|---|---|
| `get_secret(name)` | The value of a secret, as text. See [Secrets](#secrets). |
| `session_id` | The number of the session. It is not available when you test the code with **Run test**. |
| `org_id` | The number of your organization. |
| `state` | Only in a **Python Node** or a **Webhook Trigger** node, and only when the code contains the word `state`. A dict with `variables`, the whole domain, and `state_history`. It is not available when you test the code with **Run test**. |
| `DotDict`, `DotList`, `DotObject` | The classes of the arguments of `main`. In a `DotDict`, you can read a key as an attribute, for example `request.status` in place of `request["status"]`. |

The storage object is not available without an import. See [Storage](#storage).

## The function main

EpicStaff calls the function `main` of the code. A new **Python Node** has this code:

```python
def main():
    return
```

- Define `main` at the top level of the code, not inside a class or another function.
- In a **Python Node**, each row of the **Input List** becomes an argument of `main`. The name in **Arguments** is the name of the argument. The value comes from the domain path in **Variables**.
- In a custom tool, each agent value is an argument of `main`. Each tool value is a variable with the name of the parameter. See [How to create a custom tool](How-to-Create-a-Custom-Tool#parameters).
- In a **Webhook Trigger** node, `main` gets the body of the request as the argument `trigger_payload`. See [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger).

```python
def main(request_text, room):
    return {"summary": f"Room {room}: {request_text}"}
```

## Return value

The return value of `main` must be a value that JSON can hold: a dict, a list, text, a number, `True`, `False` or `None`.

In a **Python Node**, EpicStaff writes the return value to the **Output Variable Path**:

| Output Variable Path | What EpicStaff does |
|---|---|
| Empty | It does not store the return value. |
| A path, for example `variables.request_check` | It writes the return value to this path. It creates the missing parts of the path. If the path already holds a dict and the return value is a dict, EpicStaff adds the keys to it. The old keys stay. |
| `variables` only | If the return value is a dict, it adds each key of the dict to the domain. Other return values are not stored. |

## Code timeout

**Code timeout** is the time limit for the code, each time it runs. When the time is over, EpicStaff stops the code.

- The minimum is 3 seconds.
- The maximum and the value for new code depend on your installation. By default, the maximum is 30 minutes and new code gets 5 minutes.
- The tooltip of the field shows the limits of your installation.

## Secrets

`get_secret(name)` gives the value of the secret with this name, as text.

- The code can read only the secrets that are selected in **Secrets** of the node or the tool.
- `get_secret` has no default value. If the secret is not available, the code stops with an error. See [Messages](#messages).
- Write the name of the secret in quotes, for example `get_secret("Ticket system key")`. EpicStaff checks these names when you save the node or the tool.
- In a production installation, EpicStaff replaces the value of a secret with `[REDACTED]` in the output of the code.

## Storage

Import the storage object in the code:

```python
from epicstaff_storage import storage
```

A path starts at the top folder of the **Files** tab of Storage, for example `Printer manuals/error-codes.txt`.

### Which files the code can use

| Code | Files and folders | Actions |
|---|---|---|
| **Python Node** | The files and folders of the flow. See [How to add files to a flow](How-to-Add-Files-to-a-Flow). | The actions that are selected in **File access**: **Read**, **Write** and **Delete**. |
| **Python Node** | The folder of the session, `sessions/<session_id>/`. | All actions. |
| **Webhook Trigger** node | The files and folders of the flow. | The actions that are selected in **File access**. |
| Custom tool with **Enable Storage** | The files of the surfaces of the agent that calls the tool, and the folder of the session. | — |
| Custom tool without **Enable Storage** | No files. | — |

When you test the code of a **Python Node** with **Run test**, the code has its own folder under `test-runs/` in place of the folder of the session.

The code can never use the files of the **Recycle Bin**. It cannot write program files, for example EXE files.

### Storage functions

| Function | What it does | Action that it needs |
|---|---|---|
| `read(path)` | Gives the content of a text file, as text in UTF-8. | Read |
| `read_bytes(path)` | Gives the content of a file, as bytes. | Read |
| `write(path, content)` | Writes text to a file. It replaces the old content. | Write |
| `write_bytes(path, content)` | Writes bytes to a file. It replaces the old content. | Write |
| `append_text(path, content)` | Adds text at the end of a file. If the file does not exist, it creates the file. | Read and Write |
| `list(path)` | Gives the files and folders of one folder. Each item is a dict with `name`, `type` (`file` or `folder`), `size` and `modified`. | Read |
| `walk(path)` | Gives all files in a folder and in its folders. Each item is a dict with `path`, `size` and `modified`. | Read |
| `exists(path)` | Gives `True` if the file or the folder exists. | Read |
| `info(path)` | Gives a dict with `name`, `size`, `content_type` and `modified` of a file. | Read |
| `read_lines(path, line_number, num_lines=None)` | Gives lines of a text file, from `line_number`. Each line starts with its number, for example `3: text`. | Read |
| `count_lines(path)` | Gives the number of lines of a text file. | Read |
| `edit_line(path, line_number, expected_text, new_text)` | Replaces one line, but only if the line is `expected_text`. | Read and Write |
| `insert_lines(path, line_number, content)` | Adds lines before the line `line_number`. | Read and Write |
| `as_local(path)` | Use it with `with`. It gives the path of a temporary copy of the file, for libraries that read files from a path. | Read |
| `mkdir(path)` | Creates a folder. | Write |
| `copy(source, target)` | Copies a file. | Read on the source, Write on the target |
| `move(source, target)` | Moves a file. | Read and Delete on the source, Write on the target |
| `delete(path)` | Deletes a file. | Delete |
| `delete_folder(path)` | Deletes a folder and all files in it. It refuses an empty path. | Delete |

`read_lines` and `count_lines` read files of at most 50 MB.

```python
from epicstaff_storage import storage

def main():
    with storage.as_local("Printer manuals/printer-210.pdf") as local_path:
        size = len(open(local_path, "rb").read())
    return {"size": size}
```

### Where new files go

A new file goes to the path that the code gives. For the results of one session, use the folder of the session: `sessions/<session_id>/`.

When the code ends without an error, the session lists the files that the code wrote or changed. Click **Files** on the session page to download them. See [Sessions](Sessions#the-session-page).

If the code stops with an error, the files that it already wrote stay in Storage. The session does not list them.

## Errors in the code

- If the code raises an exception, the code stops. The message of the exception is the error.
- If the code has a syntax error, the error gives the line in `<code>`.
- In a session, the card **Python code run** shows the error in **Error**.

## Messages

| Message | Cause |
|---|---|
| `entrypoint 'main' is not defined at the top level of code` | The code has no function `main`, or `main` is inside a class or another function. |
| `Secret '<name>' was not declared for this node. Declared secrets: <names>. Add it to this node's secrets to make it readable.` | The code calls `get_secret` for a secret that is not selected in **Secrets**. |
| `Code calls get_secret("<name>") but that secret is not selected for this node. …` | You saved code that reads a secret that is not selected in **Secrets**. EpicStaff does not save the node or the tool. |
| `Access denied: … is not within this flow's allowed files. Allowed paths: […]` | The path is not in the files that the code can use. The message lists the allowed paths. |
| `Access denied: … This flow has no allowed files.` | The flow has no files. |
| `Access denied: … is not allowed for this run: reading files needs the Files: Read permission.` | The action is not selected in **File access**. The end of the message names the permission that the action needs. |
| `Access denied: '.recycle-bin' holds deleted files and is not available to flows.` | The path is in the **Recycle Bin**. |
| `Access denied: … files with the '<extension>' extension are executable and cannot be stored.` | The code tried to write a program file. |
| `Not found in storage: <path>` | The file or the folder does not exist. |
| `File '<path>' exceeds the 50 MB read limit.` | `read_lines` or `count_lines` got a file larger than 50 MB. |
| `Line <number> mismatch: expected …, got ….` | In `edit_line`, the line is not `expected_text`. |
| `Network access denied: …` | Your installation does not let code connect to the network, or only to Storage. |
