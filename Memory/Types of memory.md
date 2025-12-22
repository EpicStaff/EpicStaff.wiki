## **Types of memory**

There are **four types of memory**, each serving a different purpose:

### **1\. Short-Term Memory**

* Automatically stores **temporary thoughts or facts** gathered by the agent during reasoning.  
* Useful for immediate next steps.  
* Example: intermediate steps in solving a problem.

### **2\. Long-Term Memory**

* Automatically stores **important knowledge** the agent decides is worth keeping during the session.  
* Typically higher-level conclusions, goals, or facts.

### **3\. Entity Memory**

* Tracks **structured information** like:  
  * Names  
  * Dates  
  * Locations  
  * Other extracted data from text

* Example: if the user says “My name is Olivia”, the system may store:

```
name: Olivia
```

### **4\. User Memory**

* Only created when a user **types something manually** using a Human Input node.  
* Stores whatever the user enters, so it can be referenced later.

More about Human input here: [Human Input](<../wiki/What-is-Human-Input>)

## **Interacting with Memory**

From the memory sidebar, users can:

* **View each memory entry**  
* **Delete** any specific memory item  
* **Filter** by memory type (or view all combined)