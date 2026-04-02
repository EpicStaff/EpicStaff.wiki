## **Step 1: Create a New Flow**

1. Go to the **Flows** page  
   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_1.png)  
2. Click the **➕ Create Flow** button (top right corner)  
3. A small window will open – enter:  
   * **Flow Name** (required)  
   * **Description** (optional)  
4. Click **Create**

You’ll now be taken to the flow’s canvas – a blank space where you’ll build the logic of your flow.

---

## **Step 2: Understand the flow canvas**

Each flow starts with a **Start Node** – it’s added automatically and is always the entry point.

From there, you can add and connect different types of nodes:

* **Python Node** – run Python code  
* **Project Node** – run previously created projects  
* **End Node** –  structure and collect required variables from a flow  
* **File Extractor Node** – extract text content from a file and store it as a variable  
* **Conditional Edge** – set conditions (like if/else branches)  
* **Group** – organize your nodes visually  
* **Note**  – label with text (comment)

You can find out more about nodes and how to manage them here: [Nodes](?tab=t.ibinnho3xg80)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_2.png)![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_3.png) 

---

## **Step 3: Add nodes to the canvas**

1. **Right-click** anywhere on the canvas  
2. A popup will appear with node types  
3. Navigate the tabs and click the type you want to add

The node will be placed on the canvas. You can **drag and drop to reposition it** as needed.

For better navigation you can click on the magnifying glass icon, then you will see the list of all nodes present on your canvas. Click on any node and you will be redirected to it.

---

## **Step 4: Connect the nodes (Define the Flow)**

As a drag and drop flow builder, the platform lets you connect nodes easily.

1. **Click and drag** from one node’s output port to another node’s input  
2. Arrows will appear between them  
3. This defines the **execution order** – from Start to Finish

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_4.png) 

⚠️ ***Important***: Your flow will run *exactly* in the order of these connections.

To **delete a connection**:

Click on the arrow and press **Delete** or use the **trash icon** 

**![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_5.png)**

To delete a node: click it, then use the delete key or the trash icon.

---

## **Step 5: Configure each node**

In flow-based programming, each node needs **its own setup**. 

* Click on a node to open its configuration panel  
* You can:

  * Set **variables** (e.g., pass data from one node to another)  
  * Rename the node (each node must have a **unique name**)

We explain **variables** separately – but they let nodes exchange data and results. Here’s the page dedicated to [variables](<../wiki/about-variables>)

---

## **Step 6: Save and run the Flow**

Before running, you **must save** your flow:

1. Click **Save** (top right corner)  
   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_6.png)   
2. Then click **Run**

You will be redirected to the **Run Session Page**, where you can watch your flow execute live.

---

## **Step 7: What happens during execution?**

For each Project Node in your agentic flow, you can see exactly what happens: 

* You’ll see nodes activate one by one, **in the defined order**  
* For each **Project Node** (agent task):

  * You’ll see:What the agent was asked to do  
    * Their thought process (reasoning)  
    * If a tool was used, you’ll see:  
      * The **query**  
      * The **tool output**  
    * Final result or decision

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_7.png) 

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_8.png) 

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_9.png) 

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_10.png) 

---

## **Step 8: Reviewing sessions (past flow runs)**

Each time you run a flow, it creates a **session** – a full log of what happened.

You can find past sessions for your automated pipeline in two places:

1. On the Run Page: click the **Sessions** button (top right)  
   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_11.png)  
2. On the Flows list: click **View Sessions** next to any flow

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_12.png) 

From the sessions panel, you can:

* **Open** any session to review it step-by-step

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_13.png) 

* **Filter** by status  
  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Running_Flow_14.png)  
* **Delete** sessions using the ❌ icon