# **Part 6 - Setup realtime agent with additional agent**

The **Realtime Chat** page allows you to talk to your agents **via voice or text** in real time. This feature is useful for testing agents interactively or having a natural conversation with them.
This part of guide will help you to set up your realtime agent that will be able to provide FAQ support.

### **1\. Create Agent**
To use realtime chat you need to create an agent for it. Go to 'staff' page and create new agent by providing next fields:
**Name:** FAQ Support
**Goal:** Provide FAQ support to users by answering their questions with data from assigned to you knowledges.
**Backstory:** Always ready to help people. If there is no information about asked topic never lie or 'invent' the facts. Answer as it is. When answering ALWAYS use 'knowledge_tool'

### **2\. Set up LLMs**
To use realtime agent you will need to provide it next LLMs:
- Realtime LLM
- Transcription LLM

If you've used **'quickstart'** feature, all these models were created automatically and can be assigned to agent.
If there are no such models, you can create them in next steps:

#### **Realtime Model**
Voice models are used for **speech synthesis** (e.g. if your agent speaks aloud in a real-time chat). It can be automatically added if using quckstart option. (View Step 1 of [previous part of guide](<../wiki/Part4---Create-simple-flow>)). If there is no such model in system, it can be added separately: 
1. Open settings menu
2. Switch to **Voice Models tab**
3. Click the ‘+Add’ button on the LLM Voice tab  
4. A modal will open with the following required fields (Provider, Model, Custom Name, API Key)  
5. After filling out everything, click **Add.** The model will appear in the list of all available LLMs.

#### **Transcription Model**
**Transcription Model** is used to convert your speech to text. Without it, the agent won’t hear or respond. Can be automatically added with quckstart or separately:
1. Open 'chats' page
2. Click on **gear** icon in front of any agent
3. Locate **transcription model** dropdown 
4. Click the dropdown → **Create New Configuration**    
5. Fill out the modal form:  
  * **Transcription Model**: Select one from the list (dropdown)  
  * **Custom Name**: Give it a name  
  * **API Key**: Add your service key if required

#### **Assign Realtime Model to Agent**
To make the realtime agent able to be used, you also need to assign created in Realtime Model to it. This can be done by double-clicking on 'LLM Models' cell and selecting necessary model from list (**Realtime Models** tab).

---

### **3\. Set up knowledge source**
Next step - provide to agent the data that it will use when answering users' questions. This can be done in the same way as was described in [Part 4.3](<../wiki/Part4---Create-simple-flow>):
1. Create on your local machine file that contains FAQ

    For example, next JSON file: 
    ```
    {
        "What is EpicStaff?":"EpicStaff is an open-source production-grade platform for building multi-agent AI systems with maximum flexibility and minimum friction. We bridge the gap between no-code simplicity and developer centric power, offering a unified custom AI agent workflow platform.",
        "What EpicStaff does?":"Create intelligent agents that operate with high performance, retain memory across complex tasks and reason based on injected knowledge. Our asynchronous, low-latency AI orchestration engine built on FastAPI ensures your AI workflows are both fast and scalable.",
        "Where can I download EpicStaff?":"From it official GitHub repository: https://github.com/EpicStaff/EpicStaff"
    }
    ```
2. Add Embedding Model to the system
3. Create new knowledge collection

    Set next parameters for this file:
    **Chunk strategy:** JSON
    **Chunk size:** 50
    **Chunk overlap:** 0

4. Assign collection to FAQ agent
5. Set agent's similarity threshold to 0.2 and search limit to 3
---

### **4\. Set up realtime agent**
To set up realtime agent, you need to open **'Chats'** page. Here all available in system agents will be listed. Before starting to use realtime agent, you need to finish it setup.
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_6_1.png)

Click on **'gear'** icon in front of agent to open it settings. From dropdowns select:
1. Voice (sets the voice that the AI agent will use when speaking. Different voices have different characteristics and accents)
2. Transcription model that will be used in this agent

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_6_2.png)

Set up other fields:
| Field | Description |
| ----- | ----- |
| **Wake Word** | A word that activates the agent (e.g., "Hey assistant", “Hello”, Agent’s name) |
| **Stop Word** | A word that stops the agent from listening |
| **Preferred Language** | Language used for voice recognition |
| **Voice Recognition Prompt** | A hint to improve transcription accuracy (e.g., “You are listening to technical commands”). Also good practice to mention agent wake word here |
| **Threshold (0–1)** | **Set this to 0.2**. Threshold for searching by knowledge. Lower \= more accurate knowledge will be extracted. Default: 0.6.  |
| **Search Limit (0–1000)** | Limits how many knowledge chunks will be extracted. Default: 3 |
---

### **5\. Talk to Agent**
Once the LLM and transcription settings are configured:

1. **Allow microphone access** in your browser when prompted  
2. Select the agent you want to talk to  
3. Click **Start Speaking**  
   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_6_3.png)
4. Make any question that refers provided FAQ file
5. Use **wake word** to make agent start to talk
6. Use **stop word** to stop agent to answer

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_6_6.png)
---

### **Chat Interface Controls**

During the chat session, you’ll see:

| Icon | Function |
| ----- | ----- |
| **Microphone (when white)** | Tap to speak – the system listens and responds |
| **Microphone (when purple)** | Click to mute yourself; the agent will **not** listen |
| **Keyboard** | Click to type a message instead of speaking |
| **X (Close Chat)** | Ends the conversation – **all messages will be lost** |

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_6_4.png)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_6_5.png)

⚠️ **Note**: Realtime chats are **not saved**. Once the session is closed, all messages are gone.

---
## Quick navigation
[Previous step](<../wiki/Part5---Expanding-the-functionality-of-the-Flow>)