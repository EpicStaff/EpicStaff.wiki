# 📘 Conditional Edge Node

## **Description**
A **Conditional Edge** is a special type of node that helps your flow decide **which path to follow next**, based on logic written in Python.

It’s like an “if/else” statement for your flow.

### **Configuration Fields**

When you click on a Conditional Edge node, you’ll see these configuration fields:

| Field | Description |
| ----- | ----- |
| **Node Name** | The unique name of this node inside the flow |
| **Input Map** | Here you define which input variables the node should receive (e.g., **{"input\_value": "my\_var"}**) |
| **Libraries** | List any extra Python libraries your code needs (remember to press Enter or click \+ after each) |
| **Python Code Window** | This is where you write the logic that evaluates which condition to follow |

### **How does it work?**

1. In the **Python code box**, you write logic like:

```
if variables.input_value > 10:
    return "path_a"
else:
    return "path_b"
```

2. Based on what you return (like **`"path_a"`** or **`"path_b"`**), the flow will **execute a node** with a matching unique name.

3. You can connect **two or more outputs** from the conditional edge to other nodes — each with a **unique name** matching the values returned from the code.

---

### **How to set up the connections**

* After writing your conditional logic, **drag an edge from the output port** to the next node.  
* In the node you will need to specify it **unique name**   
* The flow will execute a node that **matches the unique name** from your Python code.

### *Example*

If your condition code is:

```
if variables.status == "approved":
    return "go"
else:
    return "stop"
```

You should connect the conditional edge to two nodes:

* One with the label **`"go"`**  
* One with the label **`"stop"`**

The flow will automatically route to the correct one based on the logic.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Conditional_Edge_Node.png)