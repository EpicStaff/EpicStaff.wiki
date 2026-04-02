EpicStaff supports both Docker and Podman installation. You only need to install and use one of them.
Choose whichever tool you prefer, then follow the corresponding setup instructions below.

# Hybrid Setup Guide (Local+Docker)

### **EpicStaff – Hybrid Setup Guide (Local \+ Docker)**

This guide explains how to deploy production AI agents locally. In this hybrid setup, you run the infrastructure dependencies in Docker and execute the backend services directly on your host machine. This makes debugging your self-hosted enterprise AI platform much easier.

## **1\. Clone the Repository**
```
git clone https://github.com/EpicStaff/EpicStaff.git  
cd EpicStaff
```
## **2\. Prerequisites**

* Visual Studio Build Tools  (needed to launch ‘crew’ locally for debugging)
  During installation, select: Desktop development with C++  
* Docker Desktop  
This must be installed and running to support the self-hosted multi-agent stack and production-grade agentic systems.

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

You need Python 3.12. Other versions will cause dependency conflicts. If you maintain multiple Python versions on your system, specify the executable when creating virtual environments for the production Django backend services:
```
python3.12 \-m venv venv
```
Next step:
```
python.exe \-m pip install \--upgrade pip  
cd src
```
## **5\. Start Infrastructure via Docker**

Create the necessary Docker volumes for persistent agent state:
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
Once the system is up, you can stop specific containers you intend to run locally using Docker Desktop or via CLI:
```
docker stop \<container\_name\_or\_id\>
```
Alternatively, you can stop them directly from Docker Desktop.

# **Running Backend Services Locally**

You must launch each service in a separate terminal window. This architecture ensures isolated execution for each component of our async agent coordination framework to help you build custom AI agents.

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

This handles the primary Django agent deployment and orchestration logic for the agentic UI platform.This is the main API and configuration gateway. It manages system configuration, state persistence, and acts as the central control hub connecting the agentic UI platform EpicStaff with all other microservices.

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

The sandbox isolates code execution. You need to adjust the dependency mount directory path for local runs.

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