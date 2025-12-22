## **About Variables**

**Variables** are a way to **pass data between nodes** in a flow.

They act like named containers that store values (such as text, numbers, or outputs from a node), and they make it possible for different parts of your flow to share and reuse data.

## **Where and how are variables used?**

Variables are used in multiple parts of the flow system: 
* 1. Domain
* 2. Input map
* 3. Output path

## **Summary: Key Rules for Variables**

| Rule | Explanation |
| ----- | ----- |
| Variables must be passed using the **`variables.`** prefix | **`variables.city`, `variables.user_age`,** etc. |
| Input Map connects flow variables to node inputs | Tells the node what values to use |
| Output Variable Path stores a node’s result | Makes it available to future nodes |
| In Project Node prompts, use **`{}`** to insert variables | Example: **`"Hello, {first_name}!"`** |
| In Python code, always access values through **`variables.`** | Not by hardcoding\! |
| Variables are global inside the flow | Once created, they can be used by any future node |

---
## **In this topic:**
[Domain](<../wiki/Domain>)

[Input Map](<../wiki/Input-Map>)

[Output Variable Path](<../wiki/Output-Variable-Path>)

[Passing variables between nodes](<../wiki/Passing-variables-between-nodes>)

[Using variables in projects](<../wiki/Using-variables-in-projects>)

[Variables in python code (main)](<../wiki/Variables-in-python-code-(main)>)

[File variables](<../wiki/File-variables>)

[Organization-variables](<../wiki/organization-variables>)

[Missing Variables](<../wiki/Missing-Variables>)