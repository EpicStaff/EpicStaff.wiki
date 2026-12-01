<!-- page-type: how-to -->
<!-- covers: frontend/src/app/pages/running-graph/, frontend/src/app/pages/flows-page/components/flow-visual-programming/components/header/, frontend/src/app/features/flows/pages/global-sessions-list/, frontend/src/app/shared/components/status-badge/ -->
# How to run a flow

Each time a flow runs, EpicStaff makes a session. The session is the run of the flow and its record.

## Before you start

- Your role must have the **Use** permission for **Flows**.

## Steps

1. In the sidebar, click **Flows**.
2. Click the flow.
3. Click **Run**.

Result: EpicStaff saves the flow and starts a session. The **Session** panel shows the messages of the session while it runs.

> Note: To see the session on its own page, click **Open full session page** in the **Session** panel.

> Note: The flow uses the values of the domain as they are in the **Start** node.

## Stop a session

1. In the **Session** panel or on the session page, click the stop icon. Its tooltip is **Stop session**.

Result: the session stops and has the status **Stopped**.

## See earlier sessions

- **Sessions** in the header of the flow editor shows the sessions of this flow.
- **All sessions** on the **Flows** page shows the sessions of all flows.

The status of a session is one of these:

- **Pending**: the session waits to start.
- **Running**: the session runs now.
- **Completed**: the session ended without an error.
- **Error**: the session stopped because of an error.
- **Stopped**: a person stopped the session.
- **Expired**: the session ran for longer than its time limit.

> Note: **Files** on the session page shows the files that the session made or changed in Storage.
