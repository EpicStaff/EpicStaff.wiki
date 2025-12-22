# **Part 1 - Instruction for install on linux**

This guide will help you launch EpicStaff on your system. You need to additionally install Git and Docker dependencies.

### **1\. Install dependencies**

* https://git-scm.com/downloads  
* https://www.docker.com/products/docker-desktop/

---

**Installation Process**

**1\. Clone the Project**
```
git clone \-b stable \--single-branch https://github.com/EpicStaff/EpicStaff.git && cd EpicStaff
```
**2\. Set your preferred savefiles location**
```
savefiles="$HOME/savefiles"
```
**3\. Update .env accordingly**
```
sed \-i '' "s|CREW\_SAVEFILES\_PATH=/c/savefiles|CREW\_SAVEFILES\_PATH=$savefiles|" src/.env
```
After selecting directory, it also has to be added to docker shared directories to avoid issues with permissions (docker desktop-\>settings-\>resources-\>file sharing)

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_1_1.png)

**4\. Run the Project**

Assuming Docker is already installed and running use next command
```
docker volume create sandbox\_venvs && docker volume create sandbox\_executions && docker volume create crew\_pgdata && docker volume create crew\_config &&  docker volume create media\_data && docker network create mcp-network &&

cd src && docker-compose up \--build
```
If build was already completed, project can be started by running following command
```
docker-compose up
```

---
## Quick navigation
[Next step](<../wiki/Part2---Instruction-for-update-on-linux>)