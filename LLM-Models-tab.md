## **LLM Models tab**

### **How to Add a New LLM**

1. Click the **‘+Add’** button on the **LLM Models** tab  
2. A modal will open with the following required fields:  
   * **Provider** – Select from a dropdown (e.g., OpenAI, Anthropic, etc.)  
   * **Model** – Choose the model name (options depend on the selected provider)  
   * **Custom Name** – Give your model a name (you’ll use this name later)  
   * **API Key** – Paste your provider's API key  
   * **Temperature –** value of agent’s ‘creativity’. Higher temperature forces agent to provide more creative results 

   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/LLM_Models_tab_1.png)

3. After filling out everything, click **Add.** The model will appear in the list of all available models  for EpicStaff LLMs orchestration.

---

## **Embedding Models tab**

This tab works **exactly like LLM Models**, but configures **embedding models** for memory and semantic search.
1. Click the ‘+Add’ button on the Embedding Models tab  
2. A modal will open with the following required fields (Provider, Model, Custom Name, API Key)  
3. After filling out everything, click **Add.** The model will appear in the list of all available LLMs.

---

## **Voice Models tab**

Again, this tab works the same way. Voice models enable AI-driven speech synthesis allowing your agent to speak aloud in a real-time chat.

1. Click the ‘+Add’ button on the LLM Voice tab  
2. A modal will open with the following required fields (Provider, Model, Custom Name, API Key)  
3. After filling out everything, click **Add.** The model will appear in the list of all available LLMs.

---

## **What you can do with each model in the list**

Once you’ve added models, you can:

* **Edit / Configure** (change name,API key or temperature)  
  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/LLM_Models_tab_2.png)

* **Delete** (remove from the system)

---

## **How to assign a model to an agent**

You must assign a model to an agent before it can run. To make agents actually use a model:

1. Go to the **Staff page** (where your agents are listed)  
2. Find the cell under the column for **LLM Model** or **Realtime Model**  
3. **Click** the cell  
    A small window will appear → select the model you want to assign

  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/LLM_Models_tab_3.png) ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/LLM_Models_tab_4.png)

## **Why This Is Important**

The agentic systems require assigned models to function. Flows will not run, agents will not respond, and real-time chats will fail unless at least one LLM model is added, enabled and properly assigned to agents. This configuration is mandatory for production-grade agentic systems.