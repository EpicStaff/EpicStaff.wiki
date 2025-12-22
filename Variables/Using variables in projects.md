## **Using variables in projects**

When working with **Project Nodes**, you can pass variables into the agent's task prompt or project template using **curly braces `{}`**.

### *Example:*

If you defined a variable **`destination = "Rome"`** in the Start Node, you can write this in your project task. To do it, define input map
```
{
  "destination": "variables.destination"
}
```
And use variable in task inside a project

"Find cheap flights to **{destination}**"

The system will replace **`{destination}`** with **`"Rome"`** automatically when the flow runs.

⚠️ This only works if:

* The variable was already defined in a previous node (like the Start Node)  
* It is available under **`variables.destination`** in the flow

More on how to create and launch project here: [Projects](<../wiki/About-Projects-and-Tasks>), [Flows](<../wiki/About-Flows>)