## **Requirements to Enable Voice Chat**

Before an agent can respond in Realtime:

1. **You must assign a Realtime LLM model**

   * Go to the **Staff Table**  
   * Double-click the **`LLMs`** cell of your agent  
   * Open the **Realtime Models** tab in the popup  
   * Click the ➕ button to assign a Realtime model (only one can be active)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_1.png)

A detailed instructions on how to set up a realtime LLM is here: [LLMs](../LLMs%20configuration/How%20to%20set%20up%20models%20(Required%20step).md)

2. **Agent must be configured in the Realtime Chat page**  
   Next to the agent’s name, click the **gear icon** to open their **Realtime Settings**.

---

### **Realtime Agent Settings**

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_2.png) 
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_3.png)

In the Realtime Settings modal, you’ll see:

* **Voice**: Choose a voice profile (cosmetic only – it doesn't affect functionality)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_4.png)

* **Transcription Model** (*required*):  
   Used to convert your speech to text. Without it, the agent won’t hear or respond.  
  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_5.png)

#### **If no Transcription Model exists:**

* Click the dropdown → **Create New Configuration**  
  **![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_6.png)**  
* Fill out the modal form:  
  * **Transcription Model**: Select one from the list (dropdown)  
  * **Custom Name**: Give it a name  
  * **API Key**: Add your service key if required

  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Requirements_to_Enable_Voice_Chat_7.png)

* Once the required fields are filled, the **Create** button becomes active.  
* Click it to save and select your new configuration.