### **Python Tool Configurations**

You can create configurations for custom python tools.

#### **How to configure a custom python tool:**

1. Hover your mouse over the tool.  
2. Click the **“Configs”** button that appears.  
3. A configuration form will open

#### **The configuration form separated in 2 tabs:**

- **Configurations** (completed configurations for tool that includes all specified fields)  
- **Fields** (fields (input parameters) for tool)

![tabs](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/PythonToolConfigs_1.png)

#### **Creating fields**
To start creating new field click on **\+** button on 'fields tab'

![fields](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/PythonToolConfigs_2.png)

Configuration-field creation form contains next fields:
| Field | Description |
| ----- | ----- |
| **Field Name** | The **Name** is the name of a parameter that your custom Python function **(main()**) expects. It **must exactly match** the parameter name in your function signature |
| **Description** | **Optional**, a short explanation of what the input represents or how the user should fill it in |
| **Field Type** | Type of input data that will be used within tool's python code |
| **Required field** | **Optional**, required inputs should be marked as **"Requiered"**, if the tool won’t work without it |
| **Secret (password input)** | **Optional**, use this parameter to set input type to **"password"**, works only with Text field type |

#### **Creating configurations**
To start creating new field click on **\+** button on 'fields tab'

![configs](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/PythonToolConfigs_3.png)

Configuration-field creation form contains next fields:
| Field | Description |
| ----- | ----- |
| **Configuration Name** | Name for current configuration, must be unique within same tool, **required** |
| **Configuration values** | List of all fields specified for this tool, you need to input values in them |
---

#### **To edit an existing configuration/fields:**

1. Select it from the configuration/field list.  
2. Make your changes.  
3. Click **Save**.

### **Assigning a built-in tool to an agent**

1. Go to the **Agents** section of your project.  
2. Double-click the cell under the **Tools** column for the desired agent.  
3. In the popup window, switch to the **“Custom Tools”** tab.  
4. Click on the tool you want to assign.  
5. If the tool has at least one saved configuration, a **dropdown menu** will appear.  
6. Select the configuration by name — and it will be assigned to the agent and save the selection.

---
⚠️**IMPORTANT NOTES**
- Creating, editing or deleting fields will delete all created configs for selected tool.
- Fields marked with **asterisks (\*)** are required to enable the **Create/Update** button.
- JSON input scheme inside tool edit form has higher priority than configs, meaning that if there are conflicting input names, agent will chose that one, that specified inside input JSON
- If input JSON missing some fields, they will be used from assigned config
- Providing extra inputs or config with missing parameters will trigger error within the tool