# 📘 Project Node

## **Description**

A **Project Node** lets you run any **existing project** inside a flow. It triggers a project you've already built in the system.

### **Configuration Fields**

When you add a Project Node, you’ll see the following fields:

| Field | What it does |
| ----- | ----- |
| **Node name** | A unique name for this node inside your flow |
| **Input map** | Pass values from flow variables into the project |
| **Output variable path** | Save the final result of the project into a flow variable |

### **How does it work?**

When the flow reaches a **Project Node**, it:

1. Loads the selected **project**  
2. If provided, uses the values from the **Input map** to populate variables inside the project  
3. Executes the project step-by-step  
4. Can save the final **output** into the variable you define in **Output variable path**

### *Example*

Let’s say your project expects a variable called city.

Input map:

```json
{
  "city": "variables.destination_city"
}
```

If variables.destination\_city is "Paris", then the project will run using city \= "Paris".

If the result of the project is a recommendation list, and you write:

```
variables.recommendations
```

in the **Output variable path**, then the output will be saved and can be used in later nodes.

You can find a detailed explanation about variables here: [Variables](<../wiki/About-Variables>)