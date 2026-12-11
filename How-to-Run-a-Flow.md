<!-- page-type: how-to -->
<!-- covers: frontend/src/app/pages/running-graph/, frontend/src/app/pages/flows-page/components/flow-visual-programming/components/header/, frontend/src/app/pages/flows-page/components/flow-visual-programming/flow-visual-programming.component.ts, frontend/src/app/features/flows/pages/global-sessions-list/, frontend/src/app/shared/components/status-badge/ -->
This page shows how to run a flow and where to see the result of each node.

Each time a flow runs, EpicStaff makes a session: one time that the flow runs, and its record. For more information, see [Sessions](Sessions).

## Before you start

- Your role must have the **Use** permission for **Flows**.
- Put the values that the flow needs into the domain of the **Start** node. See [Domain](Domain).

## Steps

1. In the sidebar, click **Flows**.
2. Click the flow.
3. Click **Run**.
4. In the **Session** panel, wait until the card of the node that you need shows "finished".

<p align="center"><img src="images/session-panel.png" width="800" alt="The Session panel on the right of the flow editor during a run."></p>

5. Click the card.
6. Read the result of the node in **Final Output**.
7. To see the whole domain after the node, click **Variables**.

<p align="center"><img src="images/session-card-output.png" width="386" alt="An opened node card in the Session panel with Variables and Final Output."></p>

Result: EpicStaff saved the flow and started a session. The **Session** panel shows the messages of the session while the flow runs.

> [!IMPORTANT]
> **Run** does not ask for values. The flow starts with the values of the domain as they are in the **Start** node.

> Note: **Open full session page** in the **Session** panel shows the session on its own page.

> Note: If EpicStaff still saves the flow, it shows "The flow is being saved. Run again when it is saved."

> Note: If the flow cannot start, EpicStaff shows "Couldn't run the flow." and the reason. For example, the reason is "No node connected to start node" when no node is connected to the **Start** node.

> Note: If a node fails, its card in the **Session** panel has the title `<node name> failed`. For the cause and the frequent messages, see [When a node fails](Sessions#when-a-node-fails).

## Stop a session

1. In the **Session** panel or on the session page, click the stop icon. Its tooltip is **Stop session**.

Result: the session stops and has the status **Stopped**.

## See earlier sessions

- **Sessions** in the header of the flow editor shows the sessions of this flow.
- **All sessions** on the **Flows** page shows the sessions of all flows.

For the statuses of a session and the session page, see [Sessions](Sessions).
