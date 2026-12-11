<!-- page-type: tutorial -->
<!-- covers: frontend/src/app/features/agent-definitions/pages/agent-definitions-page/, frontend/src/app/features/flows/components/create-flow-dialog/, frontend/src/app/visual-programming/components/domain-dialog/, frontend/src/app/visual-programming/components/node-panels/task-node-panel/, frontend/src/app/visual-programming/components/input-map/, frontend/src/app/pages/running-graph/, src/crew/services/graph/nodes/task_node.py -->
In this tutorial, you build a flow in which an agent reads a maintenance request and writes an answer. It takes about 20 minutes.

You create an agent and put the request into the domain of a flow. Then you give the request to the agent and read its answer in the session.

## What you need

- EpicStaff is installed. See [How to install EpicStaff](How-to-Install-EpicStaff).
- Your organization has a default model for agents. See [How to set up your first AI model](How-to-Set-Up-Your-First-AI-Model).
- Your role allows you to create agents and flows.
- Your role has the **Use** permission for **Flows**.

## Part 1: Create an agent

1. In the sidebar, click **Agents**.
2. Click **Create agent**.

<p align="center"><img src="images/tutorial-create-agent.png" width="800" alt="The Agents page with the Create agent button."></p>

3. In **Agent Name**, enter "Maintenance helper".
4. Press Enter.
5. Make sure that **Model configuration** shows **Use Default**.
6. In **About this Agent**, enter "Answers maintenance requests about office equipment."
7. Under **Instructions**, click **Create Markdown**.

<p align="center"><img src="images/tutorial-agent-page.png" width="800" alt="The page of a new agent with its name, the model configuration and the Create Markdown buttons for instructions."></p>

8. If a field with the name `Instruction_1.md` opens, press Enter.
9. In the editor that opens, enter this text:

   ```text
   You help with maintenance requests about office equipment.
   For each request, write the probable cause and three first steps to fix the problem.
   Use short sentences.
   ```

10. Click **Preview**.

Result: "Maintenance helper" is in the **Agents** section on the left side of the page. The instruction shows your text.

<p align="center"><img src="images/tutorial-agent-instruction.png" width="800" alt="The instruction file of the agent selected on the left and its text in Preview."></p>

> Note: The agents page has no save button. EpicStaff saves each field when you leave it.

## Part 2: Create a flow with a request in the domain

The domain is the set of variables that the nodes of a flow read and write. The **Start** node holds it.

1. In the sidebar, click **Flows**.
2. Click **Create flow**.
3. In **Flow Name**, enter "Maintenance request answer".
4. Click **Create**.

<p align="center"><img src="images/tutorial-create-flow.png" width="800" alt="The Create New Flow dialog with the flow name and the Create button."></p>

5. In the flow editor, click **Domain**.
6. Under `variables`, replace `"context": null` with these two lines:

   ```json
   "request_text": "The printer in room 210 does not print. The screen shows error E-05.",
   "answer": null
   ```

7. Close the dialog with the close icon (×).

Result: the flow editor shows the **Start** node. When you click **Domain** again, the **Domain Variables** dialog shows `request_text` and `answer`.

<p align="center"><img src="images/tutorial-domain.png" width="800" alt="The Domain Variables dialog with request_text and answer under variables."></p>

> Note: If the text is not valid JSON, the dialog does not close. For example, the two lines need a comma between them.

## Part 3: Add the agent to the flow

1. Right-click the canvas.
2. In the node menu, click **Task Node**.

<p align="center"><img src="images/tutorial-node-menu.png" width="800" alt="The node menu on the canvas with Task Node."></p>

3. Click the new node.
4. In **Node Name**, enter "Answer request".
5. In **Agent**, select "Maintenance helper".
6. In **Input List**, click **Add input**.
7. In **Arguments**, enter `request_text`.
8. In **Variables**, after `@`, enter `request_text`.

<p align="center"><img src="images/tutorial-task-node-panel.png" width="800" alt="The Answer request node with its name, the agent Maintenance helper, and request_text in Arguments and Variables."></p>

9. In **Instructions**, enter "Answer this maintenance request: {request_text}".
10. In **Output Variable Path**, enter `variables.answer`.
11. Drag a connection from the **Start** node to the "Answer request" node.
12. Click **Save**.

<p align="center"><img src="images/tutorial-task-node-save.png" width="800" alt="The Instructions and the Output Variable Path of the Answer request node, the connection from the Start node and the Save button."></p>

Result: the flow is saved. The canvas shows a connection from the **Start** node to the "Answer request" node.

> [!IMPORTANT]
> The agent gets the request only because the **Instructions** contain `{request_text}`. The name in the curly braces is the name in **Arguments**.

The **Variables** field starts with `@`, which stands for `variables`. After step 8, it shows `.request_text`. For more information, see [Domain](Domain#how-nodes-read-and-write-the-domain).

## Part 4: Run the flow

**Run** does not ask for values. The flow uses the request that you wrote in the domain in Part 2.

1. Click **Run**.
2. In the **Session** panel, wait until the card of the "Answer request" node shows "finished".

Result: the **Session** panel shows the card of the "Answer request" node with "finished".

<p align="center"><img src="images/tutorial-session-panel.png" width="800" alt="The Run button and the Session panel with the finished card of the Answer request node."></p>

## Part 5: Read the answer in the session

1. In the **Session** panel, click the arrow icon. Its tooltip is **Open full session page**.
2. On the new browser tab, find the status of the session in the header of the page.
3. Click the card of the "Answer request" node.
4. Under **Final Output**, read `message`. It is the answer of the agent.

<p align="center"><img src="images/tutorial-session-page.png" width="800" alt="The session page with the Completed status and the answer of the agent under Final Output."></p>

5. Click **Variables**.
6. Find `answer`.

Result: the session has the status **Completed**, and **TRIGGER:** shows **Manual Run**. `message` and `answer` contain the answer of the agent to the printer request.

## What you built

You built a flow with one agent. The **Start** node holds the request in the domain. The **Task Node** gives the request to the agent through its **Input List**. It writes the answer to the domain at its **Output Variable Path**. The session keeps a record of each node and its result.

To go further, read these pages:

- [Agents](Agents)
- [Flows](Flows)
- [Nodes](Nodes)
- [Sessions](Sessions)
- [How to branch a flow with a Classification Decision Table](How-to-Branch-a-Flow-with-a-Classification-Decision-Table)
