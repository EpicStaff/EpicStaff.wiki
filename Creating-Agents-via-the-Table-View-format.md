## **Creating Agents via the Table View format** 

The table view in the agentic UI platform EpicStaff lets you set up multiple agents fast. Here is what each column does. 

### **Agent Role**

*What it is:* A short name or title that describes the function of the agent (e.g., "English Teacher", "Trip Planner", "John Swift").

### **Goal**

*What it is:* A text describing **what this agent is supposed to accomplish**.  
*Example:* “Search for the cheapest flights that match the user’s preferences.”  
*Tip:* This helps the system understand the agent’s purpose and align tasks accordingly.

### **Backstory**

*What it is:* A narrative-style background for the agent.  
*Why it matters:* This helps the system build more human-like, context-aware reasoning by imagining the agent as a “character.”  
*Example:* “A former travel agent who now uses AI to help people plan trips faster and smarter.”

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_1.png)

### 

### **Allow Delegation**

*What it is:* A checkbox that enables the agent to delegate tasks to other agents. Use this to scale multi-agent systems.
*How to use it:* If checked, the agent can decide to pass on subtasks to other agents in the system or call other agents for help while performing its task.  
*When to enable:* Useful for agents responsible for complex tasks (e.g., “Trip Planner” can delegate hotel search to another agent).

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_2.png)

### **LLMs (Language Models)**

This column shows which AI models are assigned to the agent. It may contain two subfields:

• LLM Models – the main language model (e.g., GPT-4, Claude) used to process tasks for this agent.

• Realtime Models — optional models that enable **real-time voice conversations** with the agent.

To find out more about setting up LLMs go here: [LLMs configurations](<../wiki/How-to-set-up-models-(Required-step)>)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_3.png)![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_4.png)

### **Tools**

This column defines the **capabilities** the LLM agent can use to perform its tasks.

• Built-in Tools — tools that are part of the system by default (e.g., wikipedia, file read).

• Custom Tools — Python-based tools created by the user. These can be added to give the agent access to custom logic, APIs, or special actions.

• MCP Tools — Tools located on MCP server

*How to use:* You can assign one or more tools to an agent using a dropdown or tool selector. Make sure the tools are relevant to the agent’s role and goal.

Read how to create and manage tools here: [Tools](<../wiki/About-Tools>)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_5.png)![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_6.png)

At the end of each agent row, you'll find a **gear icon** ⚙️. Clicking it opens a panel with **advanced configuration options** for the selected agent. These settings allow fine-tuning of how the agent behaves during execution.

Here’s what you’ll find inside:

### **Function Calling LLM**

Select which language model should be used specifically for **function/tool calling**.  
Useful if you want to separate general reasoning from function execution.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_7.png)

To find out more about setting up LLMs go here: [LLMs configurations](<../wiki/How-to-set-up-models-(Required-step)>)

### **Knowledge Source** 

Pick the data source for RAG Knowledge. It can be a web search, internal docs, or no external knowledge. 
Read how to create a knowledge source here: [Knowledge](<../wiki/About-knowledge>)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_Table_View_format_8.png)

**Maximum Iterations**: Sets the maximum number of steps the agent can take to think, use tools, and generate results during one flow run.

**Maximum Requests Per Minute**: Throttles how often the agent can call tools or APIs.

**Maximum Execution Time (seconds)**: Time limit for completing its tasks.

**Maximum Retry Limit**: How many times the agent will retry if something fails.

**Cache**: Caches the agent’s responses to avoid repeating expensive operations.

**Respect Context Window**: Forces the agent to stay within the context limit of its model (prevents overly long responses or memory overflows).

**Memory:** enables the agent to store all information it gathers or generates during a single flow run. This memory is accessible to the user after execution and can be reviewed or deleted as needed.

**Search limit:** Limit of knowledge collection chunks that are appended to answer.

**Similarity Threshold:** value to filter out collection chunks that aren't "similar enough" to a given query.

---

## **Table Actions (Right-Click Menu)**

When working in the Table View, you can **right-click** on any row to access quick actions:

* **Add Empty Agent Above / Below**  
  Inserts a new blank agent row directly above or below the selected one.

* **Delete Row**  
  Removes the selected agent from the table.