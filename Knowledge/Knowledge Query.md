## **Knowledge Query**

You can set up knowledge query for the task to make knowledge extraction more accurate. To do it, input knowledge query in cell near associated task:
![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Knowledge_Query.png)

### How it works:
* If knowledge source is assigned to agent or crew, agent will try to extract chunks from it according to context of task
* If no knowledge query provided, agent will auto-generate the query (2 summary sentences) based on provided context (task fields and agent data)
    * Auto-generated query will be used for chunk extraction
    * Extracting knowledges is accurate, but accuracy might defer depending on provided task
* If knowledge query provided, agent won't auto-generate it
    * Provided query will be used for chunk extraction
    * You receive more controll on extracting knowledges