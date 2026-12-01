<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/flows/components/create-flow-dialog/, frontend/src/app/pages/flows-page/components/flow-visual-programming/, frontend/src/app/visual-programming/flow-graph/ -->
# How to create a flow

This page shows how to create a flow with one agent. For example, a flow that reads a maintenance request and writes a short summary of it.

## Before you start

- [Create an agent](How-to-Create-an-Agent) for the flow.
- Your role must allow you to create flows.

## Steps

1. In the sidebar, click **Flows**.
2. Click **Create flow**.
3. In **Flow Name**, enter a unique name, for example "Maintenance request summary".
4. In **Description**, describe the flow. This field is optional.
5. Click **Create**.
6. In the flow editor, click **Domain**.
7. Under `variables`, add the variables of the flow, for example `"request_text": null` and `"summary": null`.
8. Close the dialog with the close icon (×).
9. Right-click the canvas.
10. In the node menu, click **Task Node**.
11. Open the new node.
12. In **Agent**, select the agent.
13. In **Instructions**, write the task, for example "Summarize the maintenance request in three sentences."
14. In **Input List**, add a row.
15. In **Arguments**, enter `request_text`.
16. In **Variables**, enter `variables.request_text`.
17. In **Output Variable Path**, enter `variables.summary`.
18. Drag a line from the **Start** node to the **Task Node**.
19. Click **Save**.

Result: the flow is saved. You can run it. See [How to run a flow](How-to-Run-a-Flow).

> Note: A path in the domain always starts with `variables.`.

> Note: To end the flow with a selected result, add an **End** node after the last node and set its **Output Map**.

> Note: For the other nodes, see [Nodes](Nodes).
