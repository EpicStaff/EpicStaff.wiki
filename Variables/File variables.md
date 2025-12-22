## **File variables**

## **Accessing file variables**
When files are uploaded with a run-session endpoint, they can be used as **variables.files.{key}.** Each file object when used in python node has: **file.data, file.name, file.content\_type.**

* **file.content\_type** \- mime type  
* **file.data** \- base64 encoded file data  
* **file.name** \- original file name