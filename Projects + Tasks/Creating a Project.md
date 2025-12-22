## **Creating a Project**

You can create a new project by clicking either of the two **“Create Project”** buttons available on the Projects page.  
*(Both buttons open the same form — the choice doesn’t matter.)*

Once clicked, a **modal window** appears with the following fields:

### **Main Fields:**

**Project Name** *(required)* – The unique name of your project.

**Project Description** – Optional text to explain the purpose or scope of the project.

**Process Type** – Choose between:

* **Sequential** *(currently the only supported mode)*

  * **Hierarchical** *(UI option only — not yet active)*

### **Advanced Settings:**

**Memory** Enable or disable short-term memory during flow execution. 

**Cache**  –  Caches the responses within crew to avoid repeating expensive operations.

**Max Requests Per Minute** – Throttle agent tool/API calls across the project (range: 0–50)

**Search limit:** Limit of knowledge collection chunks that are appended to answer (Set for project. This value will be used if agent's is **null**)

**Similarity Threshold:** value to filter out collection chunks that aren't "similar enough" to a given query (Set for project. This value will be used if agent's is **null**)

After filling in the form, click **“Create”** to generate the project.