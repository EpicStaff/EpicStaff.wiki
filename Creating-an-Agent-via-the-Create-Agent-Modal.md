## **Creating an Agent via the “Create Agent” Modal**

Another way to create an agent is by clicking the **“Create Agent”** button in the top right corner of the page. This opens a **modal window** to set up your agent in the visual agent builder. 

The form includes **almost the same fields** as in the table view — both the main properties and the advanced settings (normally hidden behind the gear icon).

Here are **all the fields** available in the modal:

* Agent Role - A short name or title that describes the function of the agent
* Goal - A text describing **what this agent is supposed to accomplish**
* Backstory - A narrative-style background for the agent

**Advanced Settings section**
### **General Tab**

* Agent LLM - the main language model (e.g., GPT-4, Claude) used to process tasks for this agent
* Function LLM - model to produce structured outputs that trigger functions, tools, or APIs in a controlled way
* Tools - defines the **capabilities** the agent can use to perform its tasks
* Allow delegation - the agent can decide to pass on subtasks to other agents in the system or call other agents for help while performing its task

### **RAG Tab** 

Pick the data source for RAG Knowledge. It can be a web search, internal docs, or no external knowledge. 
Read how to create and set up a knowledge source here: [Knowledge](<../wiki/About-knowledge>)

### **Execution Tab** 

**Maximum Iterations**: Sets the maximum number of steps the agent can take to think, use tools, and generate results during one flow run.
**Maximum Requests Per Minute**: Throttles how often the agent can call tools or APIs.
**Maximum Execution Time (seconds)**: Time limit for completing its tasks.
**Maximum Retry Limit**: How many times the agent will retry if something fails.

### **Advanced Tab** 

**Cache**: Caches the agent’s responses to avoid repeating expensive operations.
**Respect Context Window**: Forces the agent to stay within the context limit of its model (prevents overly long responses or memory overflows).

After filling out the fields, click **“Create”** to add the agent to your project.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Creating_Agents_via_the_modal.png)