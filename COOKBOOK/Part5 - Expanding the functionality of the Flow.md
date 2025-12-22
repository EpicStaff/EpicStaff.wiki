# **Part 5 - Expanding the functionality of the Flow**

This guide will help you to expand the functionality of flow, created in [previous step](<../wiki/Part4---Create-simple-flow>). 
According to already implemented logic, the flow will be updgraded with next steps (**highlighted**):
1) **possibility to launch flow by webhook trigger**

   **1.1 If trigger payload contains data (about posts) - go to step 4**

   **1.2 Else continue with step 2**
2) take a file from local machine

   **2.1 If no file found move to step 3**

   **2.2 Else go to step 4**
3) **take a file from knowledge base**

   **3.1 If no such file - return error messasge and end the flow**

   **3.2 Else go to step 4**
4) extract general information about posts that needs to be made 
5) repurpose them for specific social networks (using rules set by user)
6) **Ask user for review**

   **6.1 If user asks for corrections, go to step 4 and re-do it based on user's feedback**

   **6.2 Else continue with step 6**
7) write them locally into result file
8) provide user text output with results

---

### **1\. Set up webhook functionality**
Setting up webhook functionality requires rebuilding webhook image. 
Also, you will need to create **ngrok** key ([learn more](<https://ngrok.com/>)).

Set up webhooks by following next steps:
1. Open file <your_path_to_epicstaff_repositry>/EpicStaff/src/.env
2. Find line **WEBHOOK_AUTH=""**
3. Provide your **ngrok** key inside ""
4. Rebuild webhook image:

*assuming that you are at /EpicStaff/src*
```
cd ../webhook && docker compose build webhook
```
5. Launch EpicStaff
```
cd ../src && docker compose up
```
Performing these steps will allow you to use webhook node.

---

### **2\. Update domain variables**
For better maintainability of flow all reusable or editable part of prompts should be declared as variables. Edit domain variables by providing to them name of file, which is used to store final posts and lists of social networks with posts requirements.
```
{
  "raw_text": "",
  "file_path": "Automating the HR Screening Process.md",
  "output_file_name": "SocialPosts.txt",
  "posts_requirements": "Based on text provided to your knowledges (if they were provided) Write the posts for LinkedIn and Twitter. LinkedIn Post: Professional tone, headline, 3-4 key bullet points, and call to action. Twitter Thread: A series of 3 short tweets that grab attention."
}
```
---

### **3\. Create knowledge collection**
Agents can be enhanced with external documents and data through **Knowledge Sources**, allowing them to reference structured or unstructured information **before generating responses**. This is especially helpful for giving agents access to domain-specific materials, manuals, reports, or other context that they weren’t trained on.

Embedding model is required to create knowledge collection. It can be automatically added if using quckstart option. (View Step 1 of [previous part of guide](<../wiki/Part4---Create-simple-flow>)). If there is no such model in system, it can be added separately: 
1. Open settings menu
2. Open Embedding Models tab
3. Click the ‘+Add’ button on the Embedding Models tab  
4. A modal will open with the following required fields (Provider, Model, Custom Name, API Key)  
5. After filling out everything, click **Add.** The model will appear in the list of all available LLMs.

To add a knowledge source:

1. Go to the **Knowledge Sources** tab.  
2. Click **\+ New Collection** (top right).

   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_5_1.png)

3. Set **Collection Name** (mandatory): Give your collection a clear, descriptive title.  
4. Set **Embedding Model** (mandatory): Choose the embedding model used to vectorize the content (this determines how the system "understands" and retrieves relevant chunks of your documents).  
5. Choose strategy, chunk size and chunk overlap parameters:

    * chunk strategy - token
    * chunk size - 8000
    * chunk overlap - 0
6. **Upload Files**:  
   Select one or more files to include in the collection.  
   **Allowed file types**: `PDF`, `CSV`, `DOCX`, `TXT`, `JSON`, `HTML`.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_5_2.png)

#### **Assign knowledge to agent**
Agent, with assigned collection will always refer to data stored in it. To make the flow more accurate and avoid unnecessary knowledge extractions, its recommended to create separate agent with knowledge.
Create new agent by providing next fields:
**Name:** Content Repurposer (With knowledges)
**Goal:** Extract the main essence from large texts and package it into a social media format.
**Backstory:** You are a master of conciseness. You know that LinkedIn loves insights and lists, while Twitter loves punchlines.

Provide knowledges source to agent:
1. Click the **gear icon (⚙️)** next to newly create agent.  
2. Locate **Knowledge Source** section.  
3. Under **Select Knowledge Source**, pick your desired collection from the dropdown.
4. Set **similarity threshold** parameter to 0 

    *what it does:* Sets the similarity threshold for knowledge retrieval. Lower values return more results but may be less relevant. Higher values are more precise but may miss useful information. As collection is used for storing whole document that needs to be extracted anyway, it should be set to 0.
5. Set **search limit** parameter to 10

    *what is it:* The maximum number of items to retrieve when searching for relevant information. Higher values provide more context but may slow down responses.
6. **Save** changes.

Now the agent will reference that collection during execution.

---

### **4\. Update projects**
Next step - make changes to existing projects and create new ones according to updated logic.

#### **Update 'Repurposing' project**
1. Remove 'Create File Tool' from task
2. Change expected output. **New Value:** "Generated content"
3. Change instructions:
```
Here is the text of article: {raw_text}

{posts}
```

#### **Create 'Repurposing (Knowledge Source)' project**
1. Create new project (name it "Repurposing (Knowledge Source)")
2. Add agent 'Content Repurposer (With knowledges)' to project
3. Create task by providing next fields:

**Task Name:** Generate Social Posts

**Instructions:** 
```
WARNING: Hallucinations and inventing facts is strictly prohibited during this task. If user did not provided you any post topic, immediately return 'NO' and DO NOT follow next steps!
Based on text provided to your knowledges (if they were provided)
{posts}
```
**Expected Output:** Generated content or 'NO'

4. Assign 'Content Repurposer (With knowledges)' to this task
5. Define knowledge query for this task by providing next value: **text**

#### **Create 'Edit Content' project**
1. Create new project (name it "Edit Content")
2. Add agent 'Content Repurposer(Social Media Wizard)' to project
3. Create first task by providing next fields:

**Task Name:** Edit content

**Instructions:** Ask user if it is needed to re-edit content. Follow the instruction:
1.	If user answers positively - re-edit the content based on user's feedback
2.	If user answers negatively - do NOT edit the content
3.	If user's answer is not understandable - do NOT edit the content

Content to proceed: {content}

**Expected Output:** Content according to instructions

4. Assign 'Content Repurposer(Social Media Wizard)' to this task
5. Check **'Ask for feedback'** checkbox for this task. This will allow you to chat with the agent during flow execution to provide necessary instrucions.
6. Create second task by providing next fields:

**Task Name:** Save to file
**Instructions:** Save content from previous task to file 'SocialPosts.txt' (word-in-word)
**Expected Output:** Result

7. Assign 'Content Repurposer(Social Media Wizard)' to this task
8. Add 'Create File Tool' to this task
9. Open settings for task 2 by clicking on **gear** icon
10. Under section **Task Context** set checkbox for task 1 (edit content). This will allow current task use the output from previous task as context.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_5_3.png)
---

### **5\. Update flow logic**
Next step is to update existing flow according to new logic. Go to create in previous step flow and build it as shown on screenshot:
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_5_4.png)

#### **Set up webhook trigger:**
1. Click on webhook node to start editing it
2. Set **webhook name** to 'content_repurposer'. This will allow you to call this webhook with URL
3. Provide next python code:
```
def main(trigger_payload: dict, **kwargs: dict) -> dict:
    raw_text = trigger_payload.get("post_data", "empty")
    return {
        "raw_text": raw_text
    }
```

#### **Rename nodes:**
Before setting up **decision table** or **conditional edge** nodes it is recommended to provide other nodes more readable names. In our case, remane next nodes:
1. 'Repurposing' - (set name to **repurpose**)
2. 'Repurposing (Knoweldge source)' - (set name to **repurpose_knowledge**)
3. 'Python-Node (#1)' - (set name to **file_extract**)
4. 'Edit Content' - (set name to **edit**)
5. 'Python-Node (#2)' - (set name to **error_message**)

#### **Set up decision table:**
Click on decision table to edit it. Make a set up as shown on screenshot below:
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_5_5.png)
1. Set **Default Next Node** and **Error Next Node** to call **file_extract**
2. Create condition group
3. Set expression to 

```
variables.raw_text != ""
```
4. Set **Next Node** for group to call **repurpose**

According to this logic, decision table will check for variable raw_text, which is returned from webhook trigger. If such variable is empty or does not exists, flow will try to extract it from local file (as in initial version of this flow). Otherwise, content of this variable will be sent directly for repurposing.

#### **Update python node:**
Update python code in this node:
```
import os

def main(file_path):
    path = file_path
    success=True
    if not path:
        extracted_text = "WARNING: File path not found in Start Node"
        success=False
    elif not os.path.exists(path):
        extracted_text = f"WARNING: File path '{path}' not found on computer"
        success=False
    else:
        try:
            with open(path, 'r', encoding='utf-8') as f:
                extracted_text = f.read()
        except Exception as e:
            extracted_text = f"ERROR reading the file: {str(e)}"
            success=False
    return {
        "raw_text":extracted_text,
        "success":success
    }
```
This will add **flag** about success of text extraction, which will be used in next steps. 

#### **Set up first conditional edge (left):**
Conditional edge is legacy/light-weight version of decision node.

Specify input map for conditional edge: 
```
{
   "success":"variables.success"
}
```

Provide next python code to it:
```
def main(success) -> dict:
    if (success):
        return "repurpose"
    else:
        return "repurpose_knowledge"
```

According to this logic, if text extraction in python node succeeded, aquired data will be sent for repurposing. Otherwise, agent will use data from it knowledges.

#### **Set up project nodes:**
Next step is to specify input maps and output paths for project nodes to pass variables inside them and save their outputs for future use in other nodes.

**Repurposing**

Input map:
```
{
   "raw_text":"variables.raw_text",
   "posts":"variables.posts_requirements"
}
```
Output variable path:
```
variables
``` 
**Repurposing (Knowledge Source)**

Input map:
```
{
   "posts":"variables.posts_requirements"
}
```
Output variable path:
```
variables
```
**Edit Content**

Input map:
```
{
   "content":"variables.raw",
   "file":"variables.output_file_name"
}
```
Output variable path:
```
variables
```

#### **Set up second conditional edge (right):**

Specify input map for conditional edge: 
```
{
   "result":"variables.raw"
}
```

Provide next python code to it:
```
def main(result) -> dict:
    if result=="NO":
        return "error_message"
    else:
        return "edit"
```
According to this logic, if no data was extracted from collection, error message will be returned and the flow finished. Otherwise, flow will continue with editing step.

#### **Set up error_message:**
Provide next python code to this node:
```
def main() -> dict:
    return {
        "raw": "ERROR: No data for posts found in webhook, local files or knowledges"
    }
```
Output variable path:
```
variables
```

#### **Set up End Node:**
```
{
  "context": "variables.raw"
}
```
---

### **6\. Run flow**
#### **Launch manually**
You can still launch flow manually by clicking **'Run'** button. As was already said, now agent will try to search for initial post data inside webhook trigger payload, local file and knowledges. If no data was found error message will be returned. Else, the agent will create posts and ask user for changes that needs to be made. After that the result is displayed on screen and saved in **savefiles**.

#### **Launch with CURL**
This flow now also can be launched with webhook. You can open webhook node and copy link to your endpoint from it:

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_5_6.png)

To test it you can write simple curl command and provide to it expoected trigger payload (that will be used as initial post data):
```
curl -X POST "https://your-personal-url.ngrok-free.dev/webhooks/content_repurposer" -H "Content-Type: application/json" -d "{\"post_data\": \"post about benefits of using EpicStaff\"}"
```

---
## Quick navigation
[Previous step](<../wiki/Part4---Create-simple-flow>)

[Next step](<../wiki/Part6---Setup-realtime-agent-with-additional-agent>)