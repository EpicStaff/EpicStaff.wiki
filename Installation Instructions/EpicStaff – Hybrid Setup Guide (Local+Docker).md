### **EpicStaff – Hybrid Setup Guide (Local \+ Docker)**

## **1\. Clone the Repository**
```
git clone https://github.com/EpicStaff/EpicStaff.git  
cd EpicStaff
```
## **2\. Prerequisites**

* Visual Studio Build Tools  
  During installation, select: Desktop development with C++  
* Docker Desktop  
  Must be installed and running

## **3\. Allow PowerShell Script Execution**

Run PowerShell as Administrator:
```
Get-ExecutionPolicy
```
If not RemoteSigned, then run:
```
Set-ExecutionPolicy RemoteSigned
```
## **4\. Python Setup**

You must have Python version 3.12 installed (otherwise you will encounter errors). If you have multiple Python versions installed, make sure to use python3.12 instead of python when creating a virtual environment for each service, for example:
```
python3.12 \-m venv venv
```
Next step:
```
python.exe \-m pip install \--upgrade pip  
cd src
```
## **5\. Start Infrastructure (Docker)**

Create required Docker volumes:
```
docker volume create sandbox\_venvs; docker volume create sandbox\_executions; docker volume create crew\_pgdata; docker volume create crew\_config; docker volume create media\_data
```
Create required networks:
```
docker network create mcp-network
```
Start the core infrastructure containers:
```
docker compose up \--build
```
After that, you can manually stop any containers you prefer to run locally:
```
docker stop \<container\_name\_or\_id\>
```
Alternatively, you can stop them directly from Docker Desktop.

# **Running Backend Services Locally**

**Reminder:** Each service must be started in a new terminal.

### **1\. Crew**
```
cd crew  
python \-m venv venv  
venv\\Scripts\\activate  
pip install poetry  
poetry install  
python main.py \--debug
```
### **2\. Django App**
```
cd src/django\_app  
python \-m venv venv  
venv\\Scripts\\activate  
pip install poetry  
poetry install  
.\\entrypoint\_debug.ps1
```
**3\. Knowledge**  
```
cd src/knowledge  
python \-m venv venv  
venv\\Scripts\\activate  
pip install poetry   
poetry install \--no\-root  
python main.py \--debug
```
### **4\. Sandbox**
```
cd src/sandbox  
python \-m venv venv  
venv\\Scripts\\activate  
pip install poetry  
poetry install  
mkdir savefiles
```
Fix dependency path in src/sandbox/dynamic\_venv\_executor\_chain.py:
```
predefined\_libraries \= {"../../shared/dotdict"}
```
Run:
```
python main.py \--debug
```
### **5\. Realtime**
```
cd src/realtime  
python \-m venv venv  
venv\\Scripts\\activate  
pip install poetry  
poetry install  
python run\_server.py \--debug
```
### **6\. Manager**
```
cd src/manager  
python \-m venv venv  
venv\\Scripts\\activate  
pip install poetry  
poetry install \--no\-root  
python app.py \--debug
```