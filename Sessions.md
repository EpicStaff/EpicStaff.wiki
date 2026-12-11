<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/flows/components/flow-sessions-dialog/, frontend/src/app/features/flows/pages/global-sessions-list/, frontend/src/app/features/flows/services/session-deletion.service.ts, frontend/src/app/pages/running-graph/, src/django_app/tables/models/session_models.py, src/django_app/tables/services/subflow_dispatch_service.py, src/django_app/tables/services/graph_message_store.py, src/crew/services/graph/graph_session_manager_service.py, src/crew/services/graph/subgraphs/subgraph_node.py, src/crew/services/graph/exceptions.py, src/manager/repositories/session_repository.py -->
A session is one time that a flow runs, and its record. Each time a flow runs, EpicStaff makes a new session and keeps its messages, its result and its files.

## Why you need them

A session shows what a flow did. For example, a flow that sorts maintenance requests ran at night, and one request went to the wrong team. The session shows each node, the values of the domain after each node and the answer of each agent. Use sessions to check a result, to find the cause of an error and to stop a flow.

## Where to find sessions

- **Sessions** in the header of the flow editor shows the sessions of this flow.
- **View sessions** in the menu of a flow on the **Flows** page shows the sessions of that flow.
- **All sessions** on the **Flows** page shows the sessions of all flows.

<p align="center"><img src="images/flow-sessions.png" width="799" alt="The list of sessions of a flow with status, type and trigger columns."></p>

Each row shows the **ID**, the session type, the status, the trigger (2), the start time in **Created At** and the **Duration**. The column headers have filters (1), for example for the **Test** sessions or for the sessions with an error. **Preview** (3) shows the messages of a session in the list. **View session** (3) opens the session page. **Sessions to display** sets how many rows one page of the list shows. The default is 10.

## Session status

Each session has one of these statuses:

- **Pending**: the session waits to start.
- **Running**: the flow runs now.
- **Completed**: the session ended without an error.
- **Error**: the session stopped because of an error.
- **Stopped**: the session was stopped before it ended. For example, a person clicked the stop icon.
- **Expired**: the session did not end within its time limit. By default, the limit is one hour after the session started. You cannot change it in the flow editor.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running
    Pending --> Error
    Pending --> Stopped
    Pending --> Expired
    Running --> Completed
    Running --> Error
    Running --> Stopped
    Running --> Expired
```

## Session type

- **Test**: the session started when you clicked **Run with test payload** in a trigger node. A separate session that a **Test** session starts is also a **Test** session.
- **Live**: all other sessions.

## Triggers

The trigger shows what started the session:

- **Manual Run**: a person started the flow with **Run**.
- **Webhook**: another system sent a request to a webhook trigger. See [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger).
- **Telegram**: a Telegram bot got a message. See [How to start a flow from Telegram](How-to-Start-a-Flow-from-Telegram).
- **Schedule**: a **Schedule Trigger** node started the flow. See [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule).
- **Another flow**: a Subflow node in another flow ran this flow inside its own session. EpicStaff records this session when the session of the other flow ends.
- **Dispatched by a flow**: a Subflow node with **Separate session** started this session. In the list, the trigger is a link to the session that started it, for example "Started by flow Daily inspection (session #120)".

## The session page

To open the session page, click **View session** in the list. In the **Session** panel of the flow editor, click **Open full session page**.

<p align="center"><img src="images/session-page.png" width="800" alt="The session page with a finished node card open."></p>

The header of the page (1) shows the status of the session, its **TYPE:**, its **CREATED AT:** time and its **TRIGGER:**. **Sessions** opens the list of the sessions of the flow. After the session ends, **Files** shows the files that the session made or changed in Storage. You see **Files** only if the session has files and your role has the **Export** permission for **Files**.

The page shows the messages of the session, from the first node to the last:

- **Warnings**: problems that EpicStaff found when the session started. The session still runs. For example, a node searches a RAG that needs indexing again. A RAG is search that gives the agent the relevant parts of the documents. See [Knowledge collections](Knowledge-Collections#status). To index the RAG again, see [Index a Naive RAG again](How-to-Create-a-Knowledge-Collection#index-a-naive-rag-again) or [Index a Graph RAG again](How-to-Create-a-Knowledge-Collection#index-a-graph-rag-again).
- A card for each node that finished, with the name of the node and "finished". Click the card to open it. **Final Output** (2) shows the result of the node. **Variables** shows the domain after the node.
- For an **Agent Node** or a **Task Node**: each tool that the agent called, with its **Arguments** and its **Result** or **Error**. EpicStaff shows the values of secrets as `[REDACTED]`.
- A message when an agent or a **Classification Decision Table** uses its fallback model because its main model failed.

The card of the **End** node shows the result of its **Output Map** in **Final Output**. For more information about the domain, see [Domain](Domain).

## When a node fails

When a node fails, its card has the title `<node name> failed` (1). The card opens by itself and shows the cause in **Error Details** (2). For a **Python Node**, **Error Details** shows the error of your code.

<p align="center"><img src="images/node-failed.png" width="800" alt="A failed node card with its error details."></p>

If the cause can contain internal information of the server, the card shows only `Node "<node name>" failed.`. Then ask the person who installed EpicStaff to look at the logs.

These are the most frequent messages. In the messages, `<node>` is the kind and the name of the node, for example `Task node "Summarize"`.

| Message | Cause |
|---|---|
| `<node> has no agent chosen.` | The **Agent Node** or **Task Node** has no agent. |
| `Agent "<agent name>" in <node> has no LLM.` | The agent has no model configuration. |
| `<node> has no tasks.` | The **Agent Node** has no task. |
| `Output path "<path>" of <node> doesn't exist.` | A part of the **Output Variable Path** is not in the domain, or it cannot hold the result. |
| `<node> has no input file.` | The **File Extractor** or **Audio to text** node has no row in its **Input List**. |
| `<node> can't find "<file name>" in storage.` | The file is not in Storage. |
| `<node> can't open "<file name>": this flow has no access to it.` | The file was not added to the flow. See [How to add files to a flow](How-to-Add-Files-to-a-Flow). |
| `<node> can't read "<file name>": .doc files aren't supported.` | The **File Extractor** cannot read .doc files from old versions of Word. |
| `<node> has no table selected.` | The **Key-Value** node has no key-value table. |
| `<node> got an empty query.` | The **Query** of the **Knowledge Retriever** is empty. |

## Stop a session

You can stop a session that has not ended. Click the stop icon in the **Session** panel, on the session page or in the list of sessions. Its tooltip is **Stop session**. The status of the session becomes **Stopped**. Your role must have the **Use** permission for **Flows**.

## Delete sessions

You can delete a session that has ended. In the list of sessions, click the delete icon (×) in the row. Its tooltip is **Delete session**. To delete more than one session, select them and click **Delete Selected**. Your role must have the **Delete** permission for **Flows**.

> [!WARNING]
> A deleted session does not go to the Recycle Bin. You cannot restore it.

## How long EpicStaff keeps sessions

EpicStaff deletes finished sessions after the time that the **Sessions** setting of the organization sets. The files in Storage stay. See [Audit](Audit#data-retention).

When you delete a flow, its sessions are hidden while the flow is in the [Recycle Bin](Recycle-Bin). When you restore the flow, its sessions come back.

## Sessions that a Subflow node starts

A Subflow node runs another flow. The option **Separate session** of the node decides how:

- **Separate session** is off: the other flow runs inside this session, and this flow waits for it. The messages of the other flow show in this session.
- **Separate session** is on: the other flow runs as its own session, and this flow continues without waiting for it. The new session has the trigger **Dispatched by a flow**.

With **Separate session**, this session shows the message "Subflow dispatched" with a link to the new session. If the other flow did not start, the message is "Subflow didn't start:" with the reason. This flow continues in both cases. The new session starts with the values of the **Input List** of the node in its domain.

One session and all the separate sessions that it starts, at any depth, can start at most 50 separate sessions together. After that, a Subflow node gets the reason "dispatch limit reached". For more information, see [Nodes](Nodes#subflow-node).

## How it works with other parts

- [Flows](Flows): each session belongs to one flow.
- [Domain](Domain): the session starts with the domain of the **Start** node.
- [Audit](Audit): the **Sessions** tab of the **Audit** page keeps a record of what each session did.
- [Roles and permissions](Roles-and-Permissions): the **Use** permission for **Flows** runs and stops flows.

## Step-by-step instructions

- [How to run a flow](How-to-Run-a-Flow)
- [How to write a Python node](How-to-Write-a-Python-Node)
