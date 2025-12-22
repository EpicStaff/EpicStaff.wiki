# 📘 End Node

## **Description**
The End Node is used to structure and collect required variables from a flow.

### **output\_map (required)**

### The output\_map defines which variables are included in the output and how they are mapped. It must be an object in the following format:
```
{
    "context": "variables",
    "any\_name": "variables.some\_node\_output\_path",
    "some\_digit": "variables.some\_node\_output\_path.important\_digit"
}
```
* Keys in output\_map can be named arbitrarily.  
* Values must always be strings representing a path to a specific variable, and must start with **"variables"**.  
* If the provided path points to a non-existent variable, the value will be set to **"not found"**.  
* **"context"** is default field to access all variables from the flow

### The output of the End Node will contain the variables under the names defined in output\_map, enabling clear extraction and renaming of variables for downstream use.

## **Example**

### Let’s create a simple flow step by step.

### **1\. Domain (Start Node)**
```
{
    "start\_number": 7
}
```
### **2\. Python Node**

### *Input map:*

### **start\_number variables.start\_number**

### Output variable path:

### **variables.python\_node\_output**

### *Code:*
```
def main(start\_number: int) \-\> dict:
    return {
        "result\_number": start\_number \+ 100,
        "text": "Hello, World\!"
    }
```
### **3\. End Node**

```
{
    "context": "variables",
    "important_number": "variables.python_node_output.result_number",
    "whole_python_node_output": "variables.python_node_output",
    "non_existing_value": "variables.non_existing_variable_path"
}
```

### Output Description:

* **context** contains all variables collected during the flow execution.  
* **important\_number** shows a specific extracted value.  
* **whole\_python\_node\_output** exposes the full output of the Python Node.  
* **non\_existing\_value** demonstrates handling of a missing variable path (returns "not found").

### **Results**

### **UI Representation**

### **![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/End_Node.png)**

### **API Results**

### To access the results of the End Node via the API, follow these steps:

#### **1.Connect to SSE Endpoint**

### Subscribe to the session's event stream:

```
/api/run-session/subscribe/{session_id}/
```

#### **2\. Listen for Completion Event**

### Monitor for messages containing the flow completion signal:
```
{
    "message\_data": {
        "message\_type": "graph\_end"
    }
}
```
#### **3\. Extract End Node Results**

### The final results are available in the end\_node\_result field:
```
{
    "message\_data": {
        "end\_node\_result": {
            // Your structured output here
        }
    }
}
```