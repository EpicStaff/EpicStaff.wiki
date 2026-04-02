## **Tasks**

Tasks define what each agent in the project should do. You make and edit them in a table inside the visual builder.

### **Required fields to define a task:**

* **Task Name** – A short label.  
* **Instructions** – What the agent should do.

This is the **core prompt** for the agent. Use it to clearly describe the **task or action** the agent is supposed to perform. 

**Good instructions are:** clear and specific, focused on one task at a time

**Examples:**

“Find 3 affordable flights from Berlin to Lisbon in early July.”  
“Summarize the main points from the article provided.”  
“Generate a list of blog title ideas for a post about digital detox.”

* **Expected Output** – What kind of result is expected. This helps the agent know how to present the answer so you can use it later in your agentic workflows.

This is where you **define the format or structure** of the agent’s answer.  
 It helps the agent understand how to present the result and also makes it easier for you to use that result later in the flow. You can describe the expected output in natural language, or define it in a more structured way (e.g., JSON).

**Examples:**

“A short paragraph summarizing the article.”  
“A numbered list of three options, each with name, price, and link.”  
“JSON with fields: destination, price, airline, departure\_time.”

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Tasks_3.png)

### **Assigning an agent to a task**

Every task needs an agent. Tasks cannot run without an agent, but agents can sit idle without tasks. This is a core rule for multi-agent orchestration. 

### **Assigning an agent to a task:**

1) Double-click the **agent cell** in the row of the desired task.  
2) Select an agent from the dropdown list (it only shows agents added to the project).

Find out more about how to pass variables through tasks here: [Variables](<../wiki/About-Variables>)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Tasks_4.png)

### **Additional options per task:**

* **Human Input** – If checked, the flow will pause and wait for user input at this step.

Read more about Human input here: [Human Input](<../wiki/How-to-enable-Human-Input>)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Tasks_5.png)

* **Knowledge Query** – the prompt the agent uses to find data in RAG Knowledge. Read more: [Knowledge Chunks](<../wiki/About-knowledge>)
* **Task Tools** – Specific tools that the  LLM agents will use for this task. Read more: [Learn More](<../wiki/About-Tools>)

### **Advanced task settings:**

Click the **gear icon** at the end of a task row to open **Advanced Settings**. There you can specify

* **Output Model** in JSON format  
* Task Context List

You can provide JSON for task’s **output model** that LLM will generate.

```
{
    "properties":{
        "answer":{
            "type":"string",
            "description":"answer of LLM"
            }
    },
    "required":["answer"]
}
```
To do this, you need to specify the properties of the schema, there must be a field **properties** with all objects (fields) that LLM shall return. Inside those object there should be a **description** for LLM about the field content and **type** of this field (for example **string**).  
There may be any amount of fields, but in example there is only one. You can disable use of schema in any moment by switch in settings.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Tasks_6.png)

**Note**:  
If the **last task** of the project contains the **Output Model**, then the result of the **project node** will be the same format as described in the last task.

**Task Context** allows agents to generate answers based on provided context from previous tasks. To enable it, use checkboxes under the Task Context section (available from 2nd task in order).  
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Tasks_7.png)