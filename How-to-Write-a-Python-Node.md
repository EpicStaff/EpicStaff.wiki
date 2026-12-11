<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/python-node-panel/, frontend/src/app/visual-programming/components/input-map/, frontend/src/app/shared/components/execution-timeout-field/, frontend/src/app/visual-programming/core/constants/default-node-data.ts, src/crew/services/graph/nodes/python_node.py, src/crew/utils/set_output_variables.py, src/sandbox_new/worker/infrastructure/execution/code_wrapper.py, src/django_app/tables/services/run_python_code_service.py -->
This page shows how to add a **Python Node** to a flow, write its code, test the code and use its result in the domain.

For example, the node finds the error code in the request "The printer in room 210 does not print. The screen shows error E-05." The node writes `E-05` to the domain.

## Before you start

- Your role must allow you to edit flows.
- The domain of the flow has the request, for example in `request_text`. See [Domain](Domain).
- If the code needs Python libraries, [create a virtual environment](How-to-Create-a-Virtual-Environment).

## Add the node and write the code

### Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Python Node**.

<p align="center"><img src="images/python-node-menu.png" width="800" alt="The node menu of the flow editor with Python Node."></p>

4. Drag a connection from the node that comes before it to the **Python Node**.
5. Open the new node.
6. In **Node Name**, enter a name, for example "Find error code".
7. In **Input List**, click **Add input**.
8. In **Arguments**, enter `request_text`.
9. In **Variables**, after `@`, enter `request_text`, or select `request_text` in the list under the field.
10. In the code editor, write the function `main`. Give it one argument for each row of the **Input List**:

    ```python
    def main(request_text):
        for word in request_text.split():
            if word.startswith("E-"):
                return {"error_code": word.strip(".")}
        return {"error_code": None}
    ```

11. In **Output Variable Path**, enter `variables.request_check`.

<p align="center"><img src="images/python-node-panel.png" width="800" alt="The panel of a Python node with the node name, the input list, the code and the output variable path."></p>

12. Click **Save**.

Result: when the flow runs, the domain gets `request_check` with the value `{"error_code": "E-05"}`.

## How the code gets values and gives its result

- Each row of the **Input List** becomes an argument of `main`. The name in **Arguments** is the name of the argument. The value comes from the domain path in **Variables**.
- EpicStaff writes the return value of `main` to the **Output Variable Path**. If the path is empty, EpicStaff does not store the return value.
- The return value must be a value that JSON can hold, for example a dict.

For all rules, see [The function main](Python-Code-Reference#the-function-main) and [Return value](Python-Code-Reference#return-value) in the Python code reference.

## Set the time limit and the libraries

### Steps

1. Open the **Python Node**.
2. In **Code timeout**, set the time limit for the code, each time it runs. The format is hours, minutes and seconds.
3. If the code needs libraries, select a virtual environment in **Virtual environment**.

<p align="center"><img src="images/python-node-timeout.png" width="800" alt="The code timeout and the virtual environment of a Python node."></p>

4. Click **Save**.

Result: the code runs with these settings the next time the flow runs.

> Note: The tooltip of **Code timeout** shows the minimum and the maximum of your installation. See [Code timeout](Python-Code-Reference#code-timeout).

> Note: Without a virtual environment, the code runs in the default environment of EpicStaff. See [Virtual environments](Virtual-Environments).

## Test the code

You can test the code with your own values, without running the flow.

### Steps

1. Click **Save** at the top of the flow editor.
2. Open the **Python Node**.
3. In **Input List**, turn on **Test mode**.
4. In **Test value** of each row, enter a value, for example "The printer in room 210 does not print. The screen shows error E-05."
5. Click **Run test**.

Result: **Terminal Output** shows the result. The dot next to **Terminal Output** shows the status. Point to it to see **Completed successfully** or **Failed**.

<p align="center"><img src="images/python-node-test.png" width="800" alt="A Python node tested with a test value, and the result in the terminal."></p>

> [!IMPORTANT]
> When you test with **Run test**, `session_id` is not available. Code that uses `session_id` works only in a session.

> Note: If you cannot click **Run test**, its tooltip says what to save first.

> Note: **Fill Variables** fills in the values that the node got in its last successful session. **Clear variables** removes the test values. To keep the test values for the next test, click **Save** in the panel of the node.

For secrets in the code, see [How to read a secret in Python code](How-to-Read-a-Secret-in-Python-Code). For files, see [How to read and write Storage files in Python code](How-to-Read-and-Write-Storage-Files-in-Python-Code).
