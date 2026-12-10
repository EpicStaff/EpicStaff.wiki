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
5. Click the card.
6. Read the result of the node in **Final Output**.
7. To see the whole domain after the node, click **Variables**.

Result: EpicStaff saved the flow and started a session. The **Session** panel shows the messages of the session while the flow runs.

> [!IMPORTANT]
> **Run** does not ask for values. The flow starts with the values of the domain as they are in the **Start** node.

> Note: To see the session on its own page, click **Open full session page** in the **Session** panel.

> Note: If EpicStaff still saves the flow, it shows "The flow is being saved. Run again when it is saved."

## Stop a session

1. In the **Session** panel or on the session page, click the stop icon. Its tooltip is **Stop session**.

Result: the session stops and has the status **Stopped**.

## See earlier sessions

- **Sessions** in the header of the flow editor shows the sessions of this flow.
- **All sessions** on the **Flows** page shows the sessions of all flows.

For the statuses of a session and the session page, see [Sessions](Sessions).
