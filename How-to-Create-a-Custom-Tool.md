<!-- page-type: how-to -->
<!-- covers: frontend/src/app/user-settings-page/tools/custom-tool-editor/create-custom-tool-dialog/, frontend/src/app/features/tools/pages/tools-list-page/, frontend/src/app/shared/components/execution-timeout-field/ -->
This page shows how to create a custom tool that runs your own Python code. For example, the tool gets the status of a printer from an internal system.

## Before you start

- Your role must allow you to create tools.
- If the code needs Python libraries, create a [virtual environment](How-to-Create-a-Virtual-Environment) first.
- If the code needs the credentials of another system, save them as a [secret](How-to-Create-a-Secret-and-Change-Its-Value) first. To select the secret, your role must have the **View** and **Use** permissions for **Secrets**. See [Permissions reference](Permissions-Reference#what-each-task-needs).

## Steps

1. In the sidebar, click **Tools**.
2. Click the **Custom** tab.
3. Click **Create tool**.

<p align="center"><img src="images/tools-custom-tab.png" width="800" alt="The Custom tab of the Tools page with the Create tool button."></p>

4. In **Name**, enter a unique name for the tool.
5. In **Description**, write what the tool does. The agent reads this text to decide when to use the tool.
6. If the code needs secrets, select them in **Secrets**.
7. If the code needs libraries, select the virtual environment in **Virtual environment**.
8. In the code editor, write the code. EpicStaff starts the code with the function `main`.

<p align="center"><img src="images/custom-tool-create.png" width="800" alt="The Create Custom Tool dialog with the name, the description, the secrets, the virtual environment and the code."></p>

9. In **Parameters**, add the values that the code needs. For each value, select who sets it. See [Parameters](#parameters).
10. If the code must read or write files in Storage, turn on **Enable Storage**.
11. In **Code timeout**, set the time limit for one run of the code.

<p align="center"><img src="images/custom-tool-create-lower.png" width="456" alt="The lower part of the Create Custom Tool dialog with the parameters, Enable Storage and the code timeout."></p>

12. Click the save icon (✓) at the top of the dialog.

Result: EpicStaff shows "Custom tool created successfully!". The tool is on the **Custom** tab. Next, [add the tool to a surface](How-to-Give-an-Agent-Access-with-a-Surface), so that an agent can use it.

> Note: In the code, `get_secret("name")` reads the value of a secret. For secrets in the code, see [How to read a secret in Python code](How-to-Read-a-Secret-in-Python-Code#read-a-secret-in-a-custom-tool). For files, see [How to read and write Storage files in Python code](How-to-Read-and-Write-Storage-Files-in-Python-Code#steps-for-a-custom-tool).

> Note: The code timeout must be between the minimum and the maximum of your installation. The field shows them when you point to it.

## Parameters

A parameter is a value that the code of the tool gets when it runs. For each parameter, you select who sets the value:

- Tool value, **User Input** in the UI: you set the value in **Value**. The agent does not see it and cannot change it. The code gets it as a variable with the name of the parameter. For example, the address of the internal system that the tool calls.
- Agent value, **Agent Input** in the UI: the agent sets the value each time it calls the tool. The agent reads the **Description** of the parameter to know what to send. The code gets it as an argument of `main`. For example, the registration number of a vehicle.
- Tool value the agent can change, **User Input otherwise Input by Agent** in the UI: you can set a value in the tool. The agent can also send a value. The code gets both: your value as a variable and the agent value as an argument of `main`. Your code decides which value to use.

<p align="center"><img src="images/custom-tool-parameters.png" width="443" alt="The Parameters of a custom tool in table mode, with one tool value that each tool connection sets."></p>

> Note: The agent uses only the description of an agent value to decide what to send.

## Tool values that each tool connection sets

You can leave the **Value** of a tool value empty. The field then shows **Set per connection**. Each [tool connection](Surfaces#tool-connections) of the tool sets the value. For example, one tool reads two maintenance systems, and each tool connection has the address of one system.

Select **Required** if every tool connection must set the value.

If you make a value required, some tool connections may not set it yet. Then EpicStaff shows **Save and break connections?** with the list of these tool connections. Agents cannot use the tool through them until you fill in the value.

- To save the change, click **Save anyway**.
- To keep the tool as it is, click **Cancel**.
