<!-- page-type: how-to -->
<!-- covers: frontend/src/app/visual-programming/components/node-panels/classification-decision-table-node-panel/, frontend/src/app/visual-programming/components/nodes-components/classification-decision-table-node/, src/crew/services/graph/subgraphs/classification_decision_table_node.py, src/shared/flow_templates.py -->
This page shows how to send a flow to one of two next nodes with a **Classification Decision Table**. For example, the node sorts a maintenance request into a repair or a question. The request "The printer in room 210 does not print. The screen shows error E-05." is a repair.

## Before you start

- Your role must allow you to edit flows.
- The domain of the flow has the request, for example in `request_text`. See [Domain](Domain).
- The flow has one node for each category. For example, one **Task Node** plans the repair, and another **Task Node** answers the question.
- Your organization has a default model for the **Classification Decision Table**, or you have a model configuration for it. See [AI models](AI-Models#default-models).

## Steps

1. Open the flow in the flow editor.
2. Right-click the canvas.
3. In the node menu, click **Classification Decision Table**.
4. Drag a line from the node that comes before it to the **Classification Decision Table**.
5. Open the new node.
6. In **Name**, enter a name, for example "Sort request".
7. In **Default LLM (all prompts)**, select **Use Default** or a model configuration.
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

13. Click the **Decision Table** tab of the panel.
14. Click **Add condition**.
15. In **Condition Name** of the new row, enter "Sort".
16. In **Prompt ID**, select `sort_request`.
17. Select the **Continue** check box of the row.
18. Click **Add condition**.
19. In **Condition Name** of the new row, enter "Repair".
20. In **Expression**, enter `"repair" in category`.
21. In **Route Code**, enter `repair`.
22. Click **Add condition**.
23. In **Condition Name** of the new row, enter "Question".
24. In **Expression**, enter `"question" in category`.
25. In **Route Code**, enter `question`.
26. If a request can fit no category, select a node for it in **Default Next Node**.
27. On the canvas, drag a line from the `repair` output of the node to the node for repairs.
28. Drag a line from the `question` output of the node to the node for questions.
29. Click **Save**.

Result: when the flow runs, the node sends each request to the node for repairs or to the node for questions.

## How the rows work

The first row has no **Expression**, so it always runs. It sends the request to the model and writes the answer to `category` in the domain. Because **Continue** is on and the row has no **Route Code**, EpicStaff checks the next rows. The second and the third row read `category` in their **Expression**. The first row with a true **Expression** and a connected **Route Code** sends the flow to its node.

> Note: Use one of **Continue** and a connected **Route Code** in a row, not both. A connected **Route Code** always sends the flow on, and EpicStaff checks no more rows.

> Note: In the session, the messages of the node show the result of each condition and the answer of the model. See [Sessions](Sessions#the-session-page).

For more information about the node, see [Nodes](Nodes#logic).
