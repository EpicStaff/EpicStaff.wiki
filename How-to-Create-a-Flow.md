<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/flows/components/create-flow-dialog/, frontend/src/app/pages/flows-page/components/flow-visual-programming/, frontend/src/app/visual-programming/flow-graph/, frontend/src/app/visual-programming/components/node-panels/task-node-panel/, frontend/src/app/visual-programming/components/input-map/, frontend/src/app/pages/running-graph/components/flow-messages-panel/, src/crew/services/graph/nodes/task_node.py, src/crew/services/graph/nodes/instruction_render.py, src/shared/flow_templates.py -->
This page shows how to create a flow with one agent, run it and see its result. For example, a flow that reads a maintenance request and writes a short summary of it.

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
6. In the flow editor, click **Domain**.
7. Under `variables`, add a request and an empty summary, for example:

   ```json
   "request_text": "The printer in room 210 does not print. The screen shows error E-05.",
   "summary": null
   ```

8. Close the dialog with the close icon (×).
9. Right-click the canvas.
10. In the node menu, click **Task Node**.
11. Open the new node.
12. In **Agent**, select the agent.
13. In **Input List**, click **Add input**.
14. In **Arguments**, enter `request_text`.
15. In **Variables**, enter `variables.request_text`.
16. In **Instructions**, enter "Summarize this maintenance request in one sentence: {request_text}".
17. In **Output Variable Path**, enter `variables.summary`.
18. Drag a line from the **Start** node to the **Task Node**.
19. Click **Save**.

Result: the flow is saved.

> [!IMPORTANT]
> The agent sees a value of the **Input List** only where the **Instructions** name it in curly braces, for example `{request_text}`. The name in the braces is the name in **Arguments**. Without it, the agent does not get the request.

> Note: A path in the domain always starts with `variables.`.

## Run the flow and see the summary

1. Click **Run**.
2. In the **Session** panel, wait until the card of the **Task Node** shows "finished".
3. Click the card.
4. Read the summary in **Final Output**.
5. To see the summary in the domain, click **Variables** and find `summary`.

Result: the session has the status **Completed**, and `summary` contains the summary of the request.

> Note: **Run** does not ask for values. The flow uses the `request_text` that you wrote in the domain in step 7. To summarize another request, change the value and click **Run** again.

> Note: To end the flow with a selected result, add an **End** node after the last node and set its **Output Map**. For the other nodes, see [Nodes](Nodes).

For more information about sessions, see [How to run a flow](How-to-Run-a-Flow) and [Sessions](Sessions).
