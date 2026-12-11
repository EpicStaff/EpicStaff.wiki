<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/flows/, frontend/src/app/pages/flows-page/, frontend/src/app/features/flow-assistant/, frontend/src/app/visual-programming/flow-graph/, frontend/src/app/visual-programming/components/flow-files-button/, frontend/src/app/visual-programming/core/keymap/editor-actions.ts, frontend/src/app/visual-programming/flow-version-preview/, frontend/src/app/visual-programming/components/flow-settings-panel/, frontend/src/app/visual-programming/components/flow-export-import-button/, src/django_app/tables/services/flow_assistant/ -->
A flow is a visual program that you build in the flow editor. It connects nodes, for example agents, your own Python code and decisions, into one process that EpicStaff runs for you.

## Why you need them

Many internal processes have the same steps each time. For example, a flow can read a new inspection report, find the defects in it, decide which team must act and save a summary. You build the flow once. Then it runs when a user starts it, on a schedule, or when another system sends a request.

## The parts of a flow

- Nodes: the elements that do the work. For a list, see [Nodes](Nodes).
- Connections: the lines between nodes. A connection sets the order in which the nodes run. It does not move data.
- The [domain](Domain): the variables that the nodes read and write. All data moves through the domain.
- Notes: text on the canvas for the people who read the flow. A note does not run.
- Files: the files from [Storage](Storage) that the flow can use. Add them with **Add files**.

## The Flows page

The **Flows** page shows your flows on the **My Flows** tab. You can search them and put labels on them. The menu of a flow has, for example, **Run**, **View sessions**, **Copy** and **Delete**. **All sessions** shows the sessions of all flows.

When you delete a flow, it moves to the [Recycle Bin](Recycle-Bin) with its sessions and flow versions. The delete takes the flow out of the Subflow nodes of other flows. A restore brings back the sessions and flow versions, but it does not put the flow back into the Subflow nodes. See [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).

## The flow editor

Click a flow to open it in the flow editor.

- To add a node, right-click the canvas. The node menu has two tabs (1). The **Core** tab has the groups **Data & Code**, **Agents**, **Logic**, **Triggers** and **Other**. The **Flows** tab adds another flow as a Subflow node. You see the **Flows** tab only when there is another flow. The search field (2) finds a node by its name. The key combination next to a node (3) adds that node without the menu. See [Keyboard shortcuts reference](Keyboard-Shortcuts-Reference#nodes).

<p align="center"><img src="images/node-menu.png" width="800" alt="The node menu with the Core and Flows tabs and groups of nodes."></p>

- The node menu shows only the nodes that your role can use. For example, you see the trigger nodes only with the **Use** permission for **Flows**. You see the **File Extractor** and **Audio to text** nodes only with the **View** permission for **Storage (Files)**.
- To connect two nodes, drag a connection from one node to the next.
- To delete a connection, click **Delete connection** on it.
- To select several nodes, hold Shift and drag around them. Or hold Ctrl (Cmd on macOS) and click each node.
- **Undo** and **Redo** take back or repeat your last changes.
- The tooltip of each button shows its shortcut.

The header of the flow editor has these buttons:

| Button | What it does |
|---|---|
| **Sessions** | Shows the sessions of the flow. See [Sessions](Sessions). |
| **Get cURL** | Copies a command that starts the flow from another program. Replace `<YOUR_API_KEY>` in it with your [API key](How-to-Create-an-API-Key). You see this button only with the **Use** permission for **Flows**. |
| **Open chat** | Opens the [Flow Assistant](#flow-assistant). |
| **Save** | Saves the flow. The arrow next to it opens **Save options**: **Save version**, **Version history** and **Export flow**. See [Flow versions](#flow-versions). |
| **Run** | Starts the flow. See [How to run a flow](How-to-Run-a-Flow). |

The toolbar on the canvas has these buttons:

| Button | What it does |
|---|---|
| **Domain** | Opens the variables of the flow. See [Domain](Domain). |
| The multi-select icon | When it is on, a click or a drag selects several nodes. |
| **Keyboard shortcuts** | Opens the list of shortcuts. See [Keyboard shortcuts](#keyboard-shortcuts). |
| The node search | Finds a node by its name and moves the canvas to it. |
| **Extract to Subflow** | Shows when nodes are selected. It moves them into a new flow and puts a Subflow node in their place. EpicStaff saves the flow first and asks for the name of the new flow. |
| **Export / Import nodes** | Saves the selected nodes or all nodes in a file, or adds the nodes from such a file to this flow. The **Start** and **End** nodes are not in the file. |
| **Add files to flow** | Adds files from Storage to the flow. See [How to add files to a flow](How-to-Add-Files-to-a-Flow). |
| **Auto arrange** | Puts the nodes in order on the canvas. |
| **Flow settings** | Opens the display settings of the canvas, for example **Curved connections**. **Timezone** there is the time zone of each new **Schedule Trigger** node. |

**Highlight unused nodes** in **Flow settings** marks the nodes that no session can reach. No connection leads to these nodes from the **Start** node or a trigger node. A bar shows **Unused nodes**, with buttons that move to the previous or the next unused node.

## Keyboard shortcuts

**Keyboard shortcuts** on the canvas, or Ctrl+/ (Cmd+/ on macOS), opens the **Command & Shortcuts** dialog. It lists all shortcuts of the flow editor.

<p align="center"><img src="images/flows-keyboard-shortcuts.png" width="800" alt="The keyboard shortcuts dialog with the key of the Python Node open for change."></p>

You can change the keys in the **Flow actions** and **Nodes** sections. Click **Edit** (1) in a row and press the new keys. **Reset** gives one row its default key again. **Add shortcut** (2) adds a key for one more action, in the **Additional** section. For example, a key that adds a Subflow node for one flow. You can add up to 100 shortcuts. **Reset to defaults** gives all keys their default values again.

EpicStaff saves your keys in your account. They apply in all flows and in all browsers where you log in.

For all default keys, see [Keyboard shortcuts reference](Keyboard-Shortcuts-Reference).

## Saving

EpicStaff does not save your changes by itself. Click **Save**, or press Ctrl+S (Cmd+S on macOS). The header shows **Unsaved changes** until you save, and **Saved** after it. If you leave the page with unsaved changes, the browser asks you first.

Several people can open the same flow. The header shows the people who edit it now. If another person saved the flow after you opened it, EpicStaff asks you to refresh the page before you save.

## Flow versions

A flow version is a saved copy of the flow that you can go back to. To work with flow versions, open **Save options** with the arrow next to **Save**. You see this menu only with the **Edit** permission for **Flows**. To save a version, you also need the **Create** permission for **Flows**.

- **Save version** opens **Create Version**, where you give the version a **Version Name** and an optional **Description**. If the flow has unsaved changes, EpicStaff first asks if it must save them. If you do not save them, the version has the last saved state of the flow.
- **Version history** opens the **Version History** panel with the flow versions.
- When you click a version in the panel, the canvas shows it. This preview is read-only. **Preview** shows the version. **Changes** shows what a restore would change. For example: "Restoring this version will add 2 nodes and remove 1 node." To leave the preview, close the panel or press Escape.

**Version options** (⋮) of a version has these actions:

- **Restore this version** (1) makes the flow the same as the version. EpicStaff asks in the **Restore Version** dialog. **Save & Restore** first saves the current flow as a new version. **Just restore** does not.
- **Create flow from this** (1) creates a new flow from the version. The current flow does not change.
- **Rename** and **Change description** change the name and the description of the version.
- **Delete** deletes the version, with the **Delete** permission for **Flows**. A deleted flow version does not go to the Recycle Bin.

<p align="center"><img src="images/version-history.png" width="800" alt="The version history of a flow with the options of one version."></p>

After a restore, **Undo** cannot go back to the flow before the restore. If the version uses items that were deleted since, for example a tool, EpicStaff leaves them out and shows a warning.

You cannot restore a version, or create a flow from it, in these cases:

- The version has trigger nodes, and your role does not have the **Use** permission for **Flows**.
- The version has code that reads secrets, and your role does not have the **Use** permission for **Secrets**.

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
- [How to write a Python node](How-to-Write-a-Python-Node)
- [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger)
- [How to start a flow from Telegram](How-to-Start-a-Flow-from-Telegram)
- [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule)
- [Keyboard shortcuts reference](Keyboard-Shortcuts-Reference)
