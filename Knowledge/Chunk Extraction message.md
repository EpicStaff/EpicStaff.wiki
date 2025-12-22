## **Chunk Extraction Message**

When agent calls for knowledge during flow execution, message about this will be displayed on frontend.
This makes much easier to monitor why did agent provide answer like that.
---
### Such message provides next data:
* Knowledge query
* Quantity of found chunks
* Search limit
* Similarity threshold
* Chunks data:
    * File name
    * Similarity value
    * Chunk content

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Chunk_Extraction_message.png)

## Additional info
* Chunk extraction message can be expanded or collapsed
* If retreved chunks takes too much size, they can be scolled with verticall srollbar inside message
* This message will be displayed **only** if knowledge available