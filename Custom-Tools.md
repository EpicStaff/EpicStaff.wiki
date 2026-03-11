## **Custom Tools (Python)**

Custom tools allow users to build their own Python-based functions and assign them to agents. These tools are helpful when built-in options are not enough for specific logic or data handling.

### **How to create a custom tool**

1. Go to the **Tools** page ('Custom' tab) and click the **“Create Custom Tool”** button in the top right corner.  
2. A modal window will open with the following fields:

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_1.png)

#### **Required Fields:**

* **Name** – unique name for your tool  
* **Description** – short explanation of what the tool does

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Custom_Tools_2.png)

#### **Inputs Description:**

* Use JSON area to specify input parameters to the **main()** function  
* List input parameters inside "properties" key
* For each input, provide:
* **Name** of parameter inside JSON must match the parameter name in your Python code.

*What it is*: The **Name** is the name of a parameter that your custom Python function **(main()**) expects. It **must exactly match** the parameter name in your function signature.

*Example*: If your function is:
```
def main(base: float, exponent: float) \-\> dict:
```
You must define two inputs with names **base** and **exponent**:
```
{
  "properties": {
    "base": {
    },
    "exponent": {
    }
  }
}
```
These must match **exactly** — case-sensitive, no typos.
For each property you need to provide 2 fields: **type** and **description**
* **Type**

*What it is:*  Type of input data that will be used within tool's python code.
```
Example Types:
{
  "properties": {
    "base": {
      "type": "float"
    },
    "exponent": {
      "type": "float"
    }
  }
}
```
Why it's useful: Defining type in JSON schema allows agent to better understand which type of data should be provided as input. This will allow to avoid errors when calling the tool.

* **Description**

*What it is:*  A short explanation of what the input represents or how the user should fill it in.

Example Descriptions:
```
{
  "properties": {
    "base": {
      "type": "float",
      "description": "the number to raise"
    },
    "exponent": {
      "type": "float",
      "description": "the power to raise it to"
    }
  }
}
```
Why it's useful: Defining description in JSON schema allows agent to better uderstand which data should be provided to specific tool field. This will allow to avoid errors when calling the tool.

* Requried inputs should be added to **"Requiered"** list, if the tool won’t work without it:
```
{
  "properties": {
    "base": {
      "type": "float",
      "description": "the number to raise"
    },
    "exponent": {
      "type": "float",
      "description": "the power to raise it to"
    }
  },
  "required": [
    "base",
    "exponent"
  ]
}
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