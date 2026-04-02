## **MCP Tools**

You can create configurations for connecting MCP (Model Context Protocol) tools to agent.

### **How to create MCP tool config**

1. Go to the **Tools** page ('MCP' tab) and click the **“Create MCP Tool”** button in the top right corner.  
2. A modal window will open with the following fields:

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/MCP_tools_1.png)

#### **Configuration Fields:**
* **Name** - Unique identifier for this MCP tool configuration **(required)**
* **Transport** - URL of the remote MCP server using Server-Sent Events (SSE) protocol **(required)**
* **Tool name** - The specific tool name as registered on the MCP server **(required)**
* **Timeout (seconds)** - Maximum time in seconds to wait for a request response. Default is 30 seconds
* **Auth** - Authorization token, API key, or OAuth string for authenticating with the MCP server
* **Init timeout (seconds)** - Maximum time in seconds to wait for session initialization. Default is 10 seconds

### **Managing MCP Tools**

* All created tools appear on the **MCP Tools** tab on the Tools page  
* To **edit**, hover over the tool and click **Configure**  
* To **delete**, hover and click the **× (cross)** icon

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/MCP_tools_2.png)

---

### **Assigning MCP Tool to an Agent**

1. Go to the **Staff Table**  
2. Double-click the cell under the **Tools** column  
3. In the popup, switch to the **Custom Tools** tab  
4. Select the tool you want to assign from the list

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/MCP_tools_3.png)

Read how to create and configure agents here: [Staff](<../wiki/About-Staff>)