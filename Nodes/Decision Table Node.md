# 📘 Decision Table Node

## **Description**
A **Decision Table** is a special type of node that helps your flow decide **which path to follow next**, based on provided logic.

It’s like an “if/else” statement for your flow.

### **Configuration Fields**

When you click on a Conditional Edge node, you’ll see next configuration fields:

| Field | Description |
| ----- | ----- |
| **Node Name** | The unique name of this node inside the flow |
| **Default Next Node** | **Optional** fallback branch when no condition matches |
| **Error Next Node** | **Optional** error branch if decision evaluation fails |
| **Condition Groups** | Table for evluating groups top-to-bottom; first match routes the flow |
---

Condition group table contains next fields:

| Field | Description |
| ----- | ----- |
| **Group Name** | The unique name of this condition group inside the table |
| **Expression** | Logical evaluation that must return True/False |
| **Manipulation** | **Optional** logic that will be executed if expression is True |
| **Next Node** | Next Node that will be called if expression is True |

### **How does it work?**

1. You create new group in **condition groups** table (condition 1);
2. In **expression** input logical evaluation: 
    Example:
    ```
    variables.input_value>10
    ```
3. In **manipulation** write logic for condition 1
    Example:
    ```
    variables.output_1="condition 1 worked"; variables.output_2="calling next node"; 
    ```
4. You create new group in **condition groups** table (condition 2);
5. In **expression** input logical evaluation: 
    Example:
    ```
    variables.input_value<=10
    ```
6. In **manipulation** write logic for condition 2
    Example:
    ```
    variables.output_1="condition 2 worked"; variables.output_2="calling next node"; 
    ```
7. Select Next Node for each condition from **Next Node** dropdown
8. Based on which condition returned True, the flow will execute **Next Node** for this group. 

## **Important Notes**

* If no groups provided, Decision Table will try to call **Default Next Node**
* If no nodes specisied, the flow eill be ended after executing Decision Table  
* **Webhook Triggers** can NOT be selected as next nodes