# **Part 3 - Instruction for import/export on linux**

### **1\. Importing/exporting database**

To perform export of crew_pgdata volume (database) use next command:
```
docker run --rm \
  -v crew_pgdata:/data \
  -v /my/path:/backup \
  alpine sh -c "cd /data && tar cf /backup/backup.tar ."
```
Where:
* /my/path - absolute path to directory where backup will be stored
* crew_pgdata - name of database volume
* backup.tar - name of exported archive
As a result you will get .tar.gz archive with your backup.

---

To perform import of database volume use next command:
```
docker run --rm \
  -v crew_pgdata:/data \
  -v /my/path/backup.tar:/backup.tar:ro \
  --name db_import \
  alpine sh -c "cd /data && tar xf /backup.tar"
```
Where:
* /my/path - absolute path to directory where backup will be stored
* crew_pgdata - name of database volume
* backup.tar - name of archive with exported database
---

### **2\. Importing/exporting flows**

You can export JSON files containing data of your agents, flows or tools and later use them during import.

Flow export can be performed by selecting Export option from context menu of flow:

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_3_1.png)

The exported JSON file will be downloaded on your device.

Export file contains information about

* Flow configuration  
* Used projects configuration  
* Used agents configuration  
* Used tools configuration  
* LLMs configuration

To import flow you need to do next steps:

1. Open flows page  
2. Click import button

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Cookbook_3_2.png)

3. Use file selector to choose import JSON  
4. Confirm file upload

Imported flow will be available in the flows list.

## **3\. Notes on Exporting/Importing Flows**

* If flow contains projects, agents, LLMs and/or tools configurations, they will be imported as well.
* LLMs API keys are being ignored during the export/import process. They must be set manually after import.

---
## Quick navigation
[Previous step](<../wiki/Part2---Instruction-for-update-on-linux>)

[Next step](<../wiki/Part4---Create-simple-flow>)