### **MacOS Launch Instructions (Manual)**

### **1\. Clone the Project**
```
git clone \-b stable \--single-branch https://github.com/EpicStaff/EpicStaff.git && cd EpicStaff
```
### **2\. Set your preferred savefiles location**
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
Assuming [Docker](https://www.docker.com/products/docker-desktop/) is already installed and running use next command
```
docker volume create sandbox\_venvs && docker volume create sandbox\_executions && docker volume create crew\_pgdata && docker volume create crew\_config &&  docker volume create media\_data && docker network create mcp-network &&   
docker-compose up \--build
```
If build was already completed, project can be started by running following command
```
docker-compose up
```