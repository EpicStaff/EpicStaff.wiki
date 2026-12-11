<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/flows/components/create-flow-dialog/, frontend/src/app/pages/flows-page/components/flow-visual-programming/, frontend/src/app/visual-programming/flow-graph/, frontend/src/app/visual-programming/components/node-panels/task-node-panel/, frontend/src/app/visual-programming/components/input-map/, frontend/src/app/pages/running-graph/components/flow-messages-panel/, src/crew/services/graph/nodes/task_node.py, src/crew/services/graph/nodes/instruction_render.py, src/shared/flow_templates.py -->
This page shows how to create a flow with one agent, run it and see its result. For example, a flow that reads a maintenance request and writes a short summary of it.

If you are new to EpicStaff, the tutorial [Build your first flow](Tutorial-Build-Your-First-Flow) shows all steps from the agent to the session. It gives you every value.

## Before you start

- [Create an agent](How-to-Create-an-Agent) for the flow.
- Your role must allow you to create flows.
- To run the flow, your role must have the **Use** permission for **Flows**.

## Create the flow

1. In the sidebar, click **Flows**.
2. Click **Create flow**.
3. In **Flow Name**, enter a unique name, for example "Maintenance request summary".
4. In **Description**, describe the flow. This field is optional.
5. Click **Create**.

<p align="center"><img src="images/create-flow.png" width="560" alt="The Create New Flow dialog with Flow Name, Labels and Description."></p>

6. In the flow editor, click **Domain**.

<p align="center"><img src="images/flow-domain-button.png" width="800" alt="The Domain button at the top left of the flow editor."></p>

7. Under `variables`, add a request and an empty summary, for example:

   ```json
   "request_text": "The printer in room 210 does not print. The screen shows error E-05.",
   "summary": null
   ```

8. Close the dialog with the close icon (×).
9. Right-click the canvas.
10. In the node menu, click **Task Node**.

<p align="center"><img src="images/flow-node-menu.png" width="800" alt="The node menu on the canvas with Task Node."></p>

11. Open the new node.
12. In **Agent**, select the agent.
13. In **Input List**, click **Add input**.
14. In **Arguments**, enter `request_text`.
15. In **Variables**, after `@`, enter `request_text`, or select `request_text` in the list under the field.

<p align="center"><img src="images/flow-task-node-panel.png" width="800" alt="A Task Node with the agent Maintenance helper, and request_text in Arguments and Variables."></p>

16. In **Instructions**, enter "Summarize this maintenance request in one sentence: {request_text}".
17. In **Output Variable Path**, enter `variables.summary`.
18. Drag a connection from the **Start** node to the **Task Node**.
19. Click **Save**.

<p align="center"><img src="images/flow-task-node-save.png" width="800" alt="The Instructions and the Output Variable Path of a Task Node, the connection from the Start node and the Save button."></p>

Result: the flow is saved.

> [!IMPORTANT]
> The agent sees a value of the **Input List** only where the **Instructions** name it in curly braces, for example `{request_text}`. The name in the braces is the name in **Arguments**. Without it, the agent does not get the request.

> Note: **Variables** starts with `@`, which stands for `variables`. After step 15, it shows `.request_text`. In **Output Variable Path**, you write the full path, which starts with `variables.`. See [Domain](Domain#how-nodes-read-and-write-the-domain).

## Run the flow and see the summary

1. Click **Run**.
2. In the **Session** panel, wait until the card of the **Task Node** shows "finished".
3. Click the card.
4. Read the summary in **Final Output**.
5. To see the summary in the domain, click **Variables** and find `summary`.

Result: the session has the status **Completed**, and `summary` contains the summary of the request.

> Note: **Run** does not ask for values. The flow uses the `request_text` that you wrote in the domain in step 7. For another request, change the value in the domain before you run the flow again.

> Note: An **End** node after the last node ends the flow with a selected result. Its **Output Map** selects the result. For the other nodes, see [Nodes](Nodes).

For more information about sessions, see [How to run a flow](How-to-Run-a-Flow) and [Sessions](Sessions).
