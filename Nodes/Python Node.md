# 📘 Python Node

## **Description**
A Python Node lets you run custom Python code inside your flow. Use it when you need to:

* Transform or filter data  
* Do calculations or logic  
* Work with external APIs or data  
* Prepare values for agents or later steps

---

### **Configuration Fields**

When you add a Python Node, you’ll see these fields:

| Field | ‘What it does |
| ----- | ----- |
| Node name | A unique name for this node inside the flow (helps you identify it) |
| Input map | Defines which flow variables are passed into your Python main() function |
| Output variable path | Where the result will be stored as a flow variable |
| Libraries | Python libraries your code needs. Press Enter/+ after typing each |

You can find a detailed explanation about variables here: [Variables](<../wiki/About-Variables>)

---

### **How the main() function works**

Your Python code runs inside a main() function. This function receives inputs based on what you put in the Input map.

#### *Example 1 — With input map:*

Input map:

```json
{
  "x": "variables.price",
  "y": "variables.quantity"
}
```

Python code:

```py
def main(x, y):
    total = x * y
    return {"result": total}
```

This will multiply the values of variables.price and variables.quantity, and return the result.

To save the result, you must fill in Output variable path:

```
variables.total_price
```

You can use **variables.total\_price.**result in later nodes or agents.

---

#### *Example 2 — Without input map:*

If you don’t use any variables or inputs, your code could look like this:

```py
def main():
    return {"result": 42}
```

In this case, the node always returns 42 — not dynamic or reusable.

---

### **Output variable path**

This tells the system where to store your result from the Python code.

If your main() returns:

```py
return {"result": total}
```

And your Output variable path is:

```
variables.my_result
```

Then **variables.my\_result.**result will contain the output and can be used by other nodes.

---

## *Summary*

* Use Input map to pass values into main() from your flow.  
* Your main() must return a dictionary like {"result": value}.  
* Use the Output variable path to save the result into a variable.  
* If you don’t use the input map, your code can still run — but values will be hardcoded.  
* Always press Save after making changes to the node\!