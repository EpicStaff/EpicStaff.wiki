# **Part 4 - Create simple flow**

This guide will help you to set up environment and create simple content repurposer flow in simple step-by-step guide. 
This flow:
1) will take a file from local machine 
2) extract general information about posts that needs to be made 
3) repurpose them for specific social networks (using rules set by user)
4) write them locally into result file
5) provide user text output with results

---

### **1\. Quickstart Setup (OpenAI)**
The **Quickstart** tab in the Settings panel helps you rapidly configure all LLM models using a single OpenAI API key.

#### **What It Does**

By entering your **OpenAI API Key**, the system will **automatically create and configure** everything you need to start building immediately:

* LLM model settings 
* Realtime model settings  
* Embedding model settings
* Transcription model settings  

This models can be used in future for configuring:  
  * Projects  
  * Agents  
  * Tools
---

### **2\. Create agent**
Open 'Agents page'. Using table view or agent creation form, create new agent by providing next fields:

#### **Agent Role**
**Value to set:** Content Repurposer (Social Media Wizard).

*What is it:* A short name or title that describes the function of the agent.

#### **Goal**
**Value to set:** Extract the main essence from large texts and package it into a social media format.

*What is it:* A text describing **what this agent is supposed to accomplish**.  

#### **Backstory**
**Value to set:** You are a master of conciseness. You know that LinkedIn loves insights and lists, while Twitter loves punchlines.

*What is it:* A narrative-style background for the agent.  

To make the agent able to be used, you also need to assign created in previous step LLM to it. This can be done by double-clicking on 'LLM Models' cell and selecting necessary model from list.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_1.png)
---

### **3\. Create project**
A **project** is the starting point for building your flow. It groups together all the core elements — agents, tasks, and logic — into a single workspace where everything works together.
To create new project click either of the two **“Create Project”** buttons available on the Projects page.  
*(Both buttons open the same form — the choice doesn’t matter.)*

Once clicked, fill fields in **modal window** with next data:

#### **Project Name**
**Value to set:** Repurposing

*What is it* – The unique name of your project, required field.

#### **Project Description**
**Value to set:** Repurposing provided data for specific social networks.

*What is it* - Optional text to explain the purpose or scope of the project.

Rest of the fields you can leave as it is for now.

---

### **4\. Set up project**
Open project page by clicking on card of previously created project. Next step - you need to set up the project itself by assigning agents and creating it tasks.

#### **To add agent:**
1. Expand **'Agents'** section.
2. Click the **'Search agents'** field.  
3. A list of all existing agents will appear.  
4. Type the name (or part of the name) to filter the list.  
5. Click the ➕ plus icon in the top-right corner of the agent’s card to add it.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_2.png)

Adding agent inside the project will allow you to assign it to tasks in future. Agents that are not in project can not be assigned.

Tasks define what each agent in the project should do. They are created and edited using a spreadsheet-style table. To define a task you need to fill next required fields:

#### **Task Name**
**Value to set:** Generate Social Posts

*What is it* – The name of the task, required field.

#### **Instructions**
**Value to set:** 
```
Here is the text of article: {raw_text}
Write the posts for LinkedIn and Twitter."
LinkedIn Post: Professional tone, headline, 3-4 key bullet points, and call to action.
Twitter Thread: A series of 3 short tweets that grab attention.
```
*What is it* – This is the **core prompt** for the agent. Use it to clearly describe the **task or action** the agent is supposed to perform.

#### **Expected Output**
**Value to set:** Generated content (output + written inside file 'SocialPosts.txt').

*What is it* – This is where you **define the format or structure** of the agent’s answer.

When task is created, you need to assign agent that will perform it instructions. To do this, double click on **'Agents'** cell and select available in project agent from list.

Agent itself can not perform actions (such as creating files or basically interact with physical machine) that beyond what the language model (LLM) can do on its own. To add this functionality you will need to add the tool.

#### To add tool to task: 
1. Double click on **'Tools'** cell
2. Switch to **'Custom Tools'** tab
3. Select **'Create File Tool'** for the task and confirm selection

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_3.png)
---


### **5\. Set up flow**
**Flows** let you automate how agents and tools interact in your project. Think of it as a visual pipeline where you define *what happens, in what order, and under what conditions*. Every project must be launched through a flow.
To create new flow click on **“Create Flow”** button on the Flows page.  

Once clicked, fill fields in **modal window** with next data:
**Flow Name:** Simple Content Repurposer
**Flow Description:** Flow for repurposing content

Once flow is created, open it page. Using RMB you can open nodes menu. Click on nodes to addthe to canvas. Drag connections from output to input pins on nodes to define their order during execution.
#### Create next pipeline:
Start -> Python node -> Project node (for created in previous steps project) -> End node

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_4.png)

#### **Define domain variables:**
Inside **Domain** or **Start Node** you can define initial set ov variables that will be used inside your flow. 
In this case, in variables will be stored relative path (according to specified during [Installation](<../wiki/Part1---Instruction-for-install-on-linux>) savefiles directory) to file with draft for posts. For example, if file is stored within **savefiles** and named 'my_posts_template.md', domain variables JSON must be next:
```
{
  "file_path": "my_posts_template.md"
}
```
#### **Extract data from file:**
In this flow Python Node will be used to perform extraction of text content from the file. 
To pass variable containing path to file, create input map for this node:
```
{
  "file_path": "variables.file_path"
}
```
Where:
* file_path - local variable name that can be used inside the node
* variables.file_path - global variable name that specisfied inside domain

Inside **python code field** add next code:
```
import os

def main(file_path):
    path = file_path
    if not path:
        extracted_text = "WARNING: File path not found in Start Node"
    elif not os.path.exists(path):
        extracted_text = f"WARNING: File path '{path}' not found on computer"
    else:
        try:
            with open(path, 'r', encoding='utf-8') as f:
                extracted_text = f.read()
        except Exception as e:
            extracted_text = f"ERROR reading the file: {str(e)}"
    return {
        "raw_text":extracted_text
    }
```
Create **output variable path** to store the result from node:
```
variables
```
In this case, returned result (raw_text) will be saved as variables.raw_text and could be accessed from futher nodes
#### **Set up project node:**
1. Create **input map** for project node:
```
{
  "raw_text": "variables.raw_text"  
}
```
Doing this will allow you to pass 'raw_text' variable inside tasks by wrapping it with **{}**:

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_5.png)

Create **output variable path** to store the result from node:
```
variables
```

#### **Set up end node:**
The End Node is used to structure and collect required variables from a flow. Here you can specify which variable needs to be as a final result of the flow execution.
Edit end node by providing next **output map**:
```
{
  "context": "variables.raw_text"
}
```
Where:
* context - name of result variable
* variables.file_path - global variable (output from project node) that contains agent's answer
---

### **6\. Run flow**
Before running, you **must save** your flow:

1. Click **Save** (top right corner)  
   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_6.png)  
2. Then click **Run**

You will be redirected to the **Run Session Page**, where you can watch your flow execute live.
As your flow runs:

* You’ll see nodes activate one by one, **in the defined order**  
* For each **Project Node** (agent task):

  * You’ll see:What the agent was asked to do  
    * Their thought process (reasoning)  
    * If a tool was used, you’ll see:  
      * The **query**  
      * The **tool output**  
    * Final result or decision
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_7.png)

Also, as **Create File Tool** was used, file with result of agent's work was created according to provided instruction and can be found inside **savefiles** directory:
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_4_8.png)

---
## Quick navigation
[Previous step](<../wiki/Part3---Instruction-for-import-export-on-linux>)

[Next step](<../wiki/Part5---Expanding-the-functionality-of-the-Flow>)