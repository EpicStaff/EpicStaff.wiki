## **Creating an Agent via the “Create Agent” Modal**

Another way to create an agent is by clicking the **“Create Agent”** button in the top right corner of the page. This opens a **modal window** with a form for entering the agent’s settings.

The form includes **almost the same fields** as in the table view — both the main properties and the advanced settings (normally hidden behind the gear icon).

Here are **all the fields** available in the modal:

* Agent Role - A short name or title that describes the function of the agent
* Goal - A text describing **what this agent is supposed to accomplish**
* Backstory - A narrative-style background for the agent
* Agent LLM - the main language model (e.g., GPT-4, Claude) used to process tasks for this agent
* Function LLM - model to produce structured outputs that trigger functions, tools, or APIs in a controlled way

**Advanced Settings section**

* Knowledge Source - Choose the data source the agent should rely on during execution
* Tools - defines the **capabilities** the agent can use to perform its tasks
* Memory - enables the agent to store all information it gathers or generates during a single flow run. This memory is accessible to the user after execution and can be reviewed or deleted as needed
* Cache *(Enable Response Caching)* - Caches the agent’s responses to avoid repeating expensive operations
* Respect Context Window - Forces the agent to stay within the context limit of its model (prevents overly long responses or memory overflows)
* Maximum Iterations - Sets the maximum number of steps the agent can take to think, use tools, and generate results during one flow run
* Maximum Execution Time (seconds) - Time limit for completing its tasks
* Maximum Retry Limit - How many times the agent will retry if something fails
* Maximum Requests Per Minute - Throttles how often the agent can call tools or APIs
* Search Limit - Limit of knowledge collection chunks that are appended to answer
* Similarity Threshold - value to filter out collection chunks that aren't "similar enough" to a given query

After filling out the fields, click **“Create”** to add the agent to your project.