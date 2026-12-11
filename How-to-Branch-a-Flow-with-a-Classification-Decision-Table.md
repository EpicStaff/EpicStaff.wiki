<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/classification-decision-table-node-panel/, frontend/src/app/visual-programming/components/nodes-components/classification-decision-table-node/, src/crew/services/graph/subgraphs/classification_decision_table_node.py, src/shared/flow_templates.py -->
This page shows how to send a flow to one of two next nodes with a **Classification Decision Table**. For example, the node sorts a maintenance request into a repair or a question. The request "The printer in room 210 does not print. The screen shows error E-05." is a repair.

## Before you start

- Your role must allow you to edit flows.
- The domain of the flow has the request, for example in `request_text`. See [Domain](Domain).
- The flow has one node for each category. For example, one **Task Node** plans the repair, and another **Task Node** answers the question.
- Your organization has a default model for the **Classification Decision Table**, or you have a model configuration for it. See [AI models](AI-Models#default-models).

## Add the node and the prompt

### Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Classification Decision Table**.

<p align="center"><img src="images/cdt-add.png" width="800" alt="The node menu of the canvas with Classification Decision Table in the Logic group."></p>

4. Drag a connection from the node that comes before it to the **Classification Decision Table**.
5. Open the new node.
6. In **Name**, enter a name, for example "Sort request".
7. In **Default LLM (all prompts)**, select **Use Default** or a model configuration.

<p align="center"><img src="images/cdt-panel.png" width="800" alt="The top of the panel of a Classification Decision Table with Name and the default AI model for all prompts."></p>

8. Click **Prompt library**.
9. Click **LLM prompt**.
10. In **Name**, enter `sort_request`.
11. In **Result Variable**, enter `category`.
12. In **Prompt**, enter the question, for example:

    ```text
    Is this maintenance request about a repair or is it a question?
    Answer with one word in lower case: repair or question.
    Request: {request_text}
    ```

Result: the node has the prompt `sort_request`, which writes its answer to `category`.

<p align="center"><img src="images/cdt-prompt.png" width="766" alt="The Prompt library tab of the node with the prompt sort_request, its result variable and its prompt."></p>

## Add the conditions

### Steps

1. Click the **Decision Table** tab of the panel.
2. Click **Add condition**.
3. In **Condition Name** of the new row, enter "Sort".
4. In **Prompt ID**, select `sort_request`.
5. Make sure that the **Continue** check box of the row is selected. A new row has it selected.

<p align="center"><img src="images/cdt-prompt-id.png" width="800" alt="The Decision Table tab with the new row Sort, the list of prompts open in Prompt ID and Continue selected."></p>

6. Click **Add condition**.
7. In **Condition Name** of the new row, enter "Repair".
8. In **Expression**, enter `"repair" in category`.
9. In **Route Code**, enter `repair`.
10. Clear the **Continue** check box of the row.

<p align="center"><img src="images/cdt-condition-repair.png" width="800" alt="The row Repair with its expression, its route code and a clear Continue check box."></p>

11. Click **Add condition**.
12. In **Condition Name** of the new row, enter "Question".
13. In **Expression**, enter `"question" in category`.
14. In **Route Code**, enter `question`.
15. Clear the **Continue** check box of the row.
16. If a request can fit no category, select a node for it in **Default Next Node**.

Result: the **Decision Table** tab has the rows "Sort", "Repair" and "Question".

<p align="center"><img src="images/cdt-conditions.png" width="800" alt="The row Question with its expression, its route code and a clear Continue check box, and Default Next Node."></p>

> Note: You can connect a **Route Code** on the canvas only when the **Continue** check box of its row is clear. While **Continue** is selected, EpicStaff shows a warning next to the **Route Code**.

## Connect the outputs

### Steps

1. On the canvas, drag a connection from the `repair` output of the node to the node for repairs.
2. Drag a connection from the `question` output of the node to the node for questions.
3. Click **Save**.

Result: when the flow runs, the node sends each request to the node for repairs or to the node for questions.

<p align="center"><img src="images/cdt-outputs.png" width="800" alt="The node Sort request on the canvas with the outputs repair and question connected to two nodes."></p>

## How the rows work

The first row has no **Expression**, so it always runs. It sends the request to the model and writes the answer to `category` in the domain. Because **Continue** is on and the row has no **Route Code**, EpicStaff checks the next rows. The second and the third row read `category` in their **Expression**. The first row with a true **Expression** and a connected **Route Code** sends the flow to its node.

> Note: Use one of **Continue** and a connected **Route Code** in a row, not both. A connected **Route Code** always sends the flow on, and EpicStaff checks no more rows.

> Note: In the session, the messages of the node show the result of each condition and the answer of the model. See [Sessions](Sessions#the-session-page).

For more information about the node, see [Nodes](Nodes#logic).
