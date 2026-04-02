## **Settings**

This section lets you configure project-level execution and rules for multi-agent orchestration:

* **Memory** – Enable/disable short-term memory during flow run. You can read more about memory here: [Memory](<../wiki/About-Memory>)  
* **Process Type** – Choose between **Sequential** (supported) or **Hierarchical** (not yet supported).  
* **Cache** – Enable response caching to skip repeating work in your agentic workflows.  
* **Max Requests Per Minute (1–50)** – Controls the request limit across all agents during execution.  
* **Search limit:** Limit of RAG knowledge collection chunks that are appended to answer.  
* **Similarity Threshold:** value to filter out collection chunks that aren't "similar enough" to a given query.  
  * Agent’s similarity threshold and search limit are in priority. If they are **null**, crew’s values will be used.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Settings.png)