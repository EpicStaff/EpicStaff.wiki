## **Input Map**

Every node (Python node, project node, conditional edge, file extractor) has an **Input Map** field. 

This is where you tell the node **which variables to use** as its inputs.

### **Example:**

If your node expects a variable named **`first_name`**, your Input Map should look like this:

```
{
  "name": "variables.first_name"
}
```

Inside your Python code or project, you can now access the variable as:

```
name
```

More about nodes here: [Nodes](<../wiki/About-Nodes>)