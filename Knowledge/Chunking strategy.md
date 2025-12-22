## **File Settings: Chunking strategy**

Once a file is uploaded, you’ll configure how it’s broken down ("chunked") for vector search.

### **Parameters:**

1. **Chunk Strategy** – Choose how to split the content:  
   * **Token** – Splits based on number of tokens (language model units).  
   * **Character** – Splits based on character count.  
   * **Markdown** – Parses and splits using markdown structure (headers, lists).  
   * **JSON** – Parses JSON objects.  
   * **HTML** – Parses structured HTML content.

2. **Chunk Size** –  The size of each chunk (in tokens, characters, etc., depending on the strategy). Affects how much content the model can reference at once.  
    **Tip**: Larger sizes \= more context, but slower search.

3. **Chunk Overlap** –  Number of tokens/chars that repeat between chunks. Prevents splitting mid-sentence or mid-paragraph.  
   ⚠️ Must be smaller than chunk size.

![image](https://github.com/EpicStaff/EpicStaff-resources/blob/main/wiki-images/Chunking_strategy.png)