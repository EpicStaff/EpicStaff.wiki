# **Part 2 - Instruction for update on linux**

This guide will help you to update EpicStaff on Linux (assuming Docker is already installed).

---

### **1\. Stopping system**

To stop containers, you use the following command:
```
docker stop \<container\_name\_or\_id\>
```
Alternatively, you can stop them directly from Docker Desktop.

---

**2\. Updating system**

Open directory where source files (from cloned repository) are located.

To switch to different branch (optionally) use next command:
```
git checkout \<branch\_name\>
```
Pull recent changes from branch:
```
git pull
```
Perform build of Project (from **PathToRepo/EpicStaff/src/**):
```
docker-compose up --build
```

---
## Quick navigation
[Previous step](<../wiki/Part1---Instruction-for-install-on-linux>)

[Next step](<../wiki/Part3---Instruction-for-import-export-on-linux>)