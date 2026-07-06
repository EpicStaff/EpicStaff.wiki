## **Custom Tools (Python)**

Custom tools allow users to build their own Python-based functions and assign them to agents. These tools help when built-in options cannot do specific tasks in the extensible agent backend.

### **How to create a custom tool**

1. Go to the **Tools** page ('Custom' tab) and click the **“Create Custom Tool”** button in the top right corner.  
2. A modal window will open with the following fields:

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_1.png)

#### **Required Fields:**

* **Name** – unique name for your tool  
* **Description** – short explanation of what the tool does

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_2.png)

## **Parameters**

You can configure the JSON parameters your custom tool accepts and uses inside it **main()** function.
Parameters can be configured within **JSON editor** or **table** modes.

* Use **table mode** for quick visual set up
* Use **JSON editor** for more precise set up
* Modes can be switched without loss of data, all inputed information will be syncronized between modes

#### **Parameters (table editor)**

Table editor contains 3 tables for following input types:
* **User Input** - parameters can NOT be set by agent. Setting default value required
* **Agent Input** - parameters can be set by agent
* **User Input otherwise Input by Agent** - parameters can be set by agent if no user input provided

To add parameters, click **'+'** button inside table.
Each parameter has following fields:

* Name (requiered) - must be identical with name that used inside main() arguments
* Type - type of parameter (string, number, array, object, etc.)
* Default value - default value of parameter
* Description - description of the parameter, usefull for agent and mixed inputs
* Required (true/false) - flag if parameter required

After creating parameter in any table, it can be drag-n-dropped in another table to switch input type.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_6.png)

#### **Parameters (JSON editor)**

* Use JSON area to specify input parameters to the **main()** function  
* For each input, provide:
    * name
    * type
    * description
    * input_type (user_input/agent_input/mixed)
    * required (true/false)
    * default_value

*Example*: If your function is:
```
def main(base: float, exponent: float) \-\> dict:
```
You must define two inputs with names **base** and **exponent**:
```
[
  {
    "name": "base",
    "type": "number",
    "description": "base number",
    "input_type": "mixed",
    "required": true,
    "default_value": 3
  },
  {
    "name": "exponent",
    "type": "number",
    "description": "exponent number",
    "input_type": "mixed",
    "required": true,
    "default_value": 4
  }
]
```

#### **Libraries:**

* If your code needs external libraries, enter them in the **“Enter library name…”** field  
* ⚠️ Press **Enter** or click the `+` button to confirm  
* ⚠️ *You don’t need to add standard Python libraries manually — some are already included in the environment.*

  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_3.png)

#### **Python Code Editor:**

* Define a single Python function:  
* The function:  
  * Must be named **`main`**  
  * Avoid infinite loops or anything requiring user interaction

### **Managing Custom Tools**

* All created tools appear on the **Custom Tools** tab on the Tools page  
* To **edit**, hover over the tool and click **Configure**  
* To **delete**, hover and click the **× (cross)** icon

  ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_4.png)

---

### **Assigning a Custom Tool to an Agent**

1. Go to the **Staff Table**  
2. Double-click the cell under the **Tools** column  
3. In the popup, switch to the **Custom Tools** tab  
4. Select the tool you want to assign from the list

   ![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_5.png)

Read how to create and configure agents here: [Staff](<../wiki/About-Staff>)