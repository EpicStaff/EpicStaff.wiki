## Task Tools

Tools available in system can be added to tasks. Defining such tools will make agent use only them when executing specified task.

### What is difference?
| Agent Tools | Task Tools |
| ----- | ----- |
| Used globally. If tool is assigned to agent, it can call it on any task | Used locally. Agent will use it only in specific task |
| Agent might try to use wrong tool on task (if multiple tools assigned) | Allows agent to use ONLY specified tool(s) on task, making result more controllable |

### Assigning tool to task
Task tool can be added in next steps: 
1. Create new task or start editing existing one
2. Click on **Tools** cell for selected task
3. Select tool(s) to add
    * Can be selected built-in/custom/MCP tools
4. Confirm selection

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Task_Tools.png)