### **MacOS Launch Instructions (Manual)**

This section covers the manual MacOS setup for our visual-agent-orchestrator python stack. Follow these steps to configure multi-agent orchestration locally. 

### **1\. Clone the Project**
```
git clone \-b stable \--single-branch https://github.com/EpicStaff/EpicStaff.git && cd EpicStaff
```
### **2\. Set your preferred savefiles location**

Define the local directory to store data for stateful-agents:

```
savefiles="$HOME/savefiles"
```
### **3\. Update .env accordingly**
```
sed \-i '' "s|CREW\_SAVEFILES\_PATH=/c/savefiles|CREW\_SAVEFILES\_PATH=$savefiles|" src/.env
```
### **4\. Change the working directory**
```
cd src
```
**5\. Run the Project**  
Assuming [Docker](https://www.docker.com/products/docker-desktop/) is already installed and running use the following command to initialize production-ready ai-orchestration volumes and networks:

```
docker volume create sandbox\_venvs && docker volume create sandbox\_executions && docker volume create crew\_pgdata && docker volume create crew\_config &&  docker volume create media\_data && docker network create mcp-network &&   
docker-compose up \--build
```
If build was already completed, the autonomous-agents project can be started by running the following command:

```
docker-compose up
```