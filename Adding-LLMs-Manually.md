## **Adding LLMs Manually**

### **How to Add a New LLM**

New LLMs can be added from **Default LLMs** or **LLM Library** tabs in settings menu

1. Click the **‘+Add’** button on the **Default LLMs** or **LLM Library** tab  
2. A modal will open with the following required fields:  
   * **Provider** – Select from a dropdown (e.g., OpenAI, Anthropic, etc.)  
      * **Model** – Choose the model name (options depend on the selected provider)  
   * **API Key** – Paste your provider's API key
   * **Configuration Name** – Give your model a name (you’ll use this name later)  
   * **Header Configuration** - Custom HTTP headers sent with every API request, e.g. for proxies or extra auth
   * **Temperature** - Controls randomness of responses. Lower = more deterministic, higher = more creative
   * **Top P** - Nucleus sampling: only tokens whose cumulative probability reaches Top P are considered
   * **Presence Penalty** - Penalises tokens that have already appeared, encouraging the model to introduce new topics
   * **Frequency Penalty** - Penalises tokens proportionally to how often they appear, reducing repetition
   * **Max Tokens** - Maximum number of tokens the model may generate in a single response
   * **Timeout (seconds)** - How long to wait for the model to respond before the request is cancelled
   * **Seed** - Fixed seed for reproducible outputs. Leave empty to let the model pick randomly
   * **Logit Bias (JSON)** - JSON map of token IDs to bias values that adjust token probabilities

   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/LLM_Models_tab_1.png)

3. After filling out everything, click **Add.** The model will appear in the list of all available models for EpicStaff LLMs orchestration.

---

## **How to Add a New Embedding Model**

New Embedding Models can be added from **Default LLMs** tab in settings menu (can be furtherly used for memory and semantic search).
1. Click the **‘+Add’** button on the **Default LLMs** tab 
2. A modal will open with the following required fields (Provider, API Key, Configuration Name)  
3. After filling out everything, click **Add.** The model will appear in the list of all available LLMs.

---

## **How to Add a New Voice Model**

New Voice Models can be added from **Default LLMs** tab in settings menu (can be furtherly used in realtime agent chats).
1. Click the **‘+Add’** button on the **Default LLMs** tab 
2. A modal will open with the following required fields (Provider, API Key, Configuration Name)  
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

The agent platforms require assigned models to function. Flows will not run, agents will not respond, and real-time chats will fail unless at least one LLM model is added, enabled and properly assigned to agents. This configuration is mandatory for production-grade agent platform.