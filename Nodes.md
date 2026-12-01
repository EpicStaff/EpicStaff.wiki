<!-- page-type: concept -->
<!-- covers: frontend/src/app/visual-programming/core/constants/node-menu-groups.ts, frontend/src/app/visual-programming/components/node-panels/, src/crew/services/graph/nodes/, src/crew/services/graph/subgraphs/ -->
# Nodes

A node is one element of a flow. Each node does one kind of work, for example it runs an agent, runs your own code or takes the text out of a file. To add a node, right-click the canvas of the flow editor and select the node in the node menu.

Each node has a **Node Name**. Most nodes read the [domain](Domain) through their **Input List** and write their result to their **Output Variable Path**.

## Start and End

- **Start**: the first node of every flow. It holds the domain. The node menu does not have it, because each flow has one **Start** node.
- **End**: the node where the flow stops. Its **Output Map** selects the variables that are the result of the session.

## Agents

- **Agent Node**: runs an agent with a list of tasks, one after the other. Select the agent in **Agent**, and add the tasks under **Task**. A task can use the result of an earlier task of the same node.
- **Task Node**: runs one task of an agent. With **Remember output**, later **Task Node** nodes of the same session that run the same agent get this result as context. Nodes with a different agent do not get it. **Output Schema** sets the form of the result.

For example, agent A runs task A with **Remember output** on, and the next node runs task B with agent B. Agent B does not get the result of task A. If agent B needs it, write the result to the domain with **Output Variable Path**, and read it in the next node with **Input List**.

In both nodes, the **Surface** field adds local surfaces or other surfaces for this node only. See [Surfaces](Surfaces).

## Data & Code

- **Python Node**: runs your own Python code. EpicStaff stores the return value of the function `main` at the **Output Variable Path**. The node can use **Secrets**, a **Virtual environment** and the files of the flow with **File access**. **Code timeout** is the time limit for one run of the code. See [How to use Storage and secrets in Python code](How-to-Use-Storage-and-Secrets-in-Python-Code).
- **Knowledge Retriever**: finds the relevant parts of a knowledge collection. Select the collection in **Knowledge Collection** and its RAG in **RAG**, and write the **Query**. A RAG is search that gives the agent the relevant parts of the documents.
- **Key-Value**: reads, writes or deletes entries of a key-value table. Select the table in **Table** and the action in **Mode**: **Read**, **Write** or **Delete**. Each **Key** has its own **Variable path** in the domain.
- **File Extractor**: takes the text out of a file. It reads PDF, DOCX, DOC, CSV, JSON and plain text files. It reads other files as plain text.
- **Audio to text**: changes the speech in an audio or video file into text. The text shows which speaker said each part.

## Logic

- **Classification Decision Table**: sorts the input into categories and sends the flow on by the result. Each row of the table has a condition. EpicStaff checks the rows from the top. The first row that has a **Next Node** sends the flow to that node. If no row sends the flow on, the flow goes to the **Default Next Node**. If an error occurs, it goes to the **Error Next Node**.

A row can use a prompt from the **Prompt library** of the node: an **LLM prompt** for an AI model, or a **System One** entry for a System One model.

The **Classification Decision Table** is the only node that sends the flow to one of several next nodes.

## Triggers

A trigger node starts the flow from outside.

- **Webhook Trigger**: starts the flow when another system sends a request to its address. See [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger).
- **Schedule Trigger**: starts the flow at a set time, one time or again and again. See [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule).
- **Telegram Trigger**: starts the flow when a Telegram bot gets a message. The bot key is a secret.

## Flows

The **Flows** tab of the node menu adds another flow as a node. The node runs the selected flow. The values of its **Input List** go to the variables of the other flow. All final variables of the other flow are written to the **Output Variable Path**.

## Other

**Note** adds a text note to the canvas. A note is not a node and does not run.

## How it works with other parts

- [Domain](Domain): the data that the nodes read and write.
- [Agents](Agents): the work of the **Agent Node** and the **Task Node**.
- [Tools](Tools) and [virtual environments](Virtual-Environments): used by the **Python Node** and by agents.

## Step-by-step instructions

- [How to create a flow](How-to-Create-a-Flow)
- [How to start a flow with a webhook trigger](How-to-Start-a-Flow-with-a-Webhook-Trigger)
- [How to start a flow on a schedule](How-to-Start-a-Flow-on-a-Schedule)
