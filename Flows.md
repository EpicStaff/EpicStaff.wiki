<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/flows/, frontend/src/app/pages/flows-page/, frontend/src/app/features/flow-assistant/, frontend/src/app/visual-programming/flow-graph/, frontend/src/app/visual-programming/components/flow-files-button/, src/django_app/tables/services/flow_assistant/ -->
A flow is a visual program that you build in the flow editor. It connects nodes, for example agents, your own Python code and decisions, into one process that EpicStaff runs for you.

## Why you need them

Many internal processes have the same steps each time. For example, a flow can read a new inspection report, find the defects in it, decide which team must act and save a summary. You build the flow once. Then EpicStaff runs it by hand, on a schedule or when another system sends a request.

## The parts of a flow

- Nodes: the elements that do the work. For a list, see [Nodes](Nodes).
- Connections: the lines between nodes. A connection sets the order in which the nodes run. It does not move data.
- The [domain](Domain): the variables that the nodes read and write. All data moves through the domain.
- Notes: text on the canvas for the people who read the flow. A note does not run.
- Files: the files from [Storage](Storage) that the flow can use. Add them with **Add files**.

## The Flows page

The **Flows** page shows your flows on the **My Flows** tab. You can search them and put labels on them. The menu of a flow has, for example, **Run**, **View sessions**, **Copy** and **Delete**. **All sessions** shows the sessions of all flows.

## The flow editor

Click a flow to open it in the flow editor.

- To add a node, right-click the canvas. The node menu has two tabs. The **Core** tab has the groups **Data & Code**, **Agents**, **Logic**, **Triggers** and **Other**. The **Flows** tab adds another flow as a Subflow node. You see the **Flows** tab only when there is another flow.
- The node menu shows only the nodes that your role can use. For example, you see the trigger nodes only with the **Use** permission for **Flows**.
- To connect two nodes, drag a line from one node to the next.
- To delete a connection, click **Delete connection** on it.
- **Domain** opens the variables of the flow.
- **Undo** and **Redo** take back or repeat your last changes. **Keyboard shortcuts** shows all shortcuts.
- **Sessions** in the header shows the sessions of the flow. **Run** starts the flow. The tooltip of each button shows its shortcut.

## Saving and flow versions

EpicStaff does not save your changes by itself. Click **Save**, or press Ctrl+S (Cmd+S on macOS). The header shows **Unsaved changes** until you save, and **Saved** after it. If you leave the page with unsaved changes, the browser asks you first.

**Save version** stores a flow version: a saved copy of the flow that you can go back to. **Version history** lists the flow versions.

Several people can open the same flow. The header shows the people who edit it now. If another person saved the flow after you opened it, EpicStaff asks you to refresh the page before you save.

## Flow Assistant

The Flow Assistant explains a flow to you. It reads the flow and its recent sessions, but it never changes them. To open it, click **Open chat** in the header of the flow editor. You can ask, for example, "What do you do?". In its **Settings**, you can select the model configuration that it uses.

## How it works with other parts

- [Agents](Agents) do the work of the **Agent Node** and the **Task Node**.
- Each time a flow runs, EpicStaff makes a session. See [Sessions](Sessions).
- To move a flow to another organization or installation, export it and import it. See [Import and export](Import-and-Export).
- [Roles and permissions](Roles-and-Permissions) decide who can view, create, edit, delete and run flows. To run a flow, a role needs the **Use** permission for **Flows**.

## Step-by-step instructions

- [How to create a flow](How-to-Create-a-Flow)
- [How to run a flow](How-to-Run-a-Flow)
- [How to branch a flow with a Classification Decision Table](How-to-Branch-a-Flow-with-a-Classification-Decision-Table)
- [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger)
- [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule)
