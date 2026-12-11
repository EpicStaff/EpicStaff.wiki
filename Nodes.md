<!-- page-type: concept -->
<!-- covers: frontend/src/app/visual-programming/core/constants/node-menu-groups.ts, frontend/src/app/visual-programming/components/node-panels/, frontend/src/app/visual-programming/components/flow-graph-context-menu/, src/crew/services/graph/nodes/, src/crew/services/graph/subgraphs/, frontend/src/app/visual-programming/core/helpers/storage-grants.util.ts -->
A node is one element of a flow. Each node does one kind of work, for example it runs an agent, runs your own code or takes the text out of a file. To add a node, right-click the canvas of the flow editor and select the node in the node menu.

Each node has a **Node Name**. Most nodes read the [domain](Domain) through their **Input List** and write their result to their **Output Variable Path**.

<p align="center"><img src="images/node-menu.png" width="800" alt="The node menu with the Core and Flows tabs and groups of nodes."></p>

The node menu has the tabs **Core** and **Flows** (1) and a search field (2). The key combination next to a node (3) adds that node without the menu.

## Start and End

- **Start**: the first node of every flow. It holds the domain. The node menu does not have it, because each flow has one **Start** node.
- **End**: the node where the flow stops. Its **Output Map** selects the variables that are the result of the session. The **End** node is in the **Other** group of the node menu. A flow can have only one **End** node.

## Agents

- **Agent Node**: runs an agent with a list of tasks, one after the other. Select the agent in **Agent**, and add the tasks under **Task**. A task can use the result of an earlier task of the same node.
- **Task Node**: runs one task of an agent. With **Remember output**, later **Task Node** nodes of the same session that run the same agent get this result as context. Nodes with a different agent do not get it. **Output Schema** sets the form of the result.

For example, agent A runs task A with **Remember output** on, and the next node runs task B with agent B. Agent B does not get the result of task A. If agent B needs it, write the result to the domain with **Output Variable Path**, and read it in the next node with **Input List**.

In both nodes, the **Surface** field adds local surfaces or other surfaces for this node only. See [Surfaces](Surfaces).

## Data & Code

- **Python Node**: runs your own Python code. EpicStaff stores the return value of the function `main` at the **Output Variable Path**. The node can use **Secrets**, a **Virtual environment** and the files of the flow with **File access**. **Code timeout** is the time limit each time the code runs. See [How to write a Python node](How-to-Write-a-Python-Node) and the [Python code reference](Python-Code-Reference).
- **Knowledge Retriever**: finds the relevant parts of a knowledge collection. Select the collection in **Knowledge Collection** and its RAG in **RAG**, and write the **Query**. A RAG is search that gives the agent the relevant parts of the documents.
- **Key-Value**: reads, writes or deletes entries of a key-value table. Select the table in **Table** and the action in **Mode**: **Read**, **Write** or **Delete**. Each **Key** has its own **Variable path** in the domain. The field adds `variables.` by itself, so enter only the rest of the path, for example `status`.
- **File Extractor**: takes the text out of files. Each row of the **Input List** reads the Storage path of one file from the domain. The file must be added to the flow. See [How to add files to a flow](How-to-Add-Files-to-a-Flow). The node writes the text of each file at the **Output Variable Path**, under the name in **Arguments**. It reads PDF, DOCX, CSV, JSON and plain text files, and other files that contain text. It cannot read .doc files from old versions of Word.
- **Audio to text**: changes the speech in an audio or video file into text. EpicStaff splits the text into parts at each pause of more than 1.5 seconds. It marks the parts `SPEAKER_00` and `SPEAKER_01` in turn. These marks do not identify the real speakers.

### When the search of a Knowledge Retriever fails

If the search of a **Knowledge Retriever** fails, the session stops with an error. To let the flow continue, turn on **Continue if search fails** in the node. Then the node writes this text to its **Output Variable Path**: "Knowledge search is temporarily unavailable, so no results were retrieved." The session shows the error and its cause.

This applies when the knowledge service or the embedding model is not available, or when the RAG is not ready. **Continue if search fails** is an option of the node, not a separate connection. The node still has one next node. The session still stops with an error in these cases:

- The node has no query.
- The RAG was deleted.

## Logic

The **Classification Decision Table** sorts the input into categories and sends the flow on by the result. Each row of the table is a condition. A row can have an **Expression**, a prompt in **Prompt ID**, a **Manipulation** and a **Route Code**.

EpicStaff checks the rows in order, from the top. For each row:

1. If the **Expression** is not true, EpicStaff goes to the next row. An empty **Expression** is always true.
2. If the **Expression** is true, the row runs its prompt and then its **Manipulation**.
3. If the **Route Code** of the row is connected to a node, the flow goes to that node. EpicStaff checks no more rows.
4. If the **Route Code** is not connected and **Continue** is on, EpicStaff goes to the next row.
5. If the **Route Code** is not connected and **Continue** is off, EpicStaff checks no more rows.

If no row sends the flow to a node, the flow goes to the **Default Next Node**. If an error occurs, the flow goes to the **Error Next Node**. If the field is empty, the flow ends.

The prompts are in the **Prompt Library** of the node. An **LLM prompt** asks an AI model. A **System One** entry asks a System One model. **Default LLM (all prompts)** is the model of each **LLM prompt** that has no model of its own. **Use Default** in this field uses the default model of your organization for the **Classification Decision Table**. See [AI models](AI-Models#default-models).

**Fallback LLM (all prompts)** is the fallback model of the node. The node uses it when the call to the model of an **LLM prompt** fails, for example after a timeout. A **System One** entry does not use it.

The **Classification Decision Table** is the only node that sends the flow to one of several next nodes. See [How to branch a flow with a Classification Decision Table](How-to-Branch-a-Flow-with-a-Classification-Decision-Table).

## Triggers

A trigger node starts the flow from outside.

- **Webhook Trigger**: starts the flow when another system sends a request to its address. See [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger).
- **Schedule Trigger**: starts the flow at a set time, one time or again and again. See [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule).
- **Telegram Trigger**: starts the flow when a Telegram bot gets a message. The bot key is a secret. See [How to start a flow from Telegram](How-to-Start-a-Flow-from-Telegram).

## Subflow node

A Subflow node runs another flow inside this flow. You add it from the **Flows** tab of the node menu. On the canvas, it shows the name of the other flow. In the node, **Selected Flow** shows the other flow, and **Go to flow** opens it.

The values of the **Input List** go to the domain of the other flow. What reaches the **Output Variable Path** depends on **Separate session**:

- **Separate session** is off: this flow waits until the other flow ends. All final variables of the other flow are written to the **Output Variable Path**.
- **Separate session** is on: the other flow runs as its own session, and this flow continues without waiting for it. This flow never gets the result of the other flow. The **Output Variable Path** gets only three values:
  - `started`: true or false.
  - `session_id`: the number of the new session.
  - `error`: the reason if the other flow did not start.

If the other flow does not start, the Subflow node does not stop this flow. The session shows a link to the new session, or the reason why it did not start. One session and the sessions that it starts can start at most 50 separate sessions together. For more information, see [Sessions](Sessions#sessions-that-a-subflow-node-starts).

The canvas does not show if **Separate session** is on. Open the node to see it.

## Other

- **Note** adds a text note to the canvas. A note is not a node and does not run.
- **End**: see [Start and End](#start-and-end).

## How it works with other parts

- [Domain](Domain): the data that the nodes read and write.
- [Agents](Agents): the work of the **Agent Node** and the **Task Node**.
- [Tools](Tools) and [virtual environments](Virtual-Environments): used by the **Python Node** and by agents.
- [Sessions](Sessions): the record of what each node did.

## Step-by-step instructions

- [How to create a flow](How-to-Create-a-Flow)
- [How to run a flow](How-to-Run-a-Flow)
- [How to branch a flow with a Classification Decision Table](How-to-Branch-a-Flow-with-a-Classification-Decision-Table)
- [How to write a Python node](How-to-Write-a-Python-Node)
- [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger)
- [How to start a flow from Telegram](How-to-Start-a-Flow-from-Telegram)
- [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule)
