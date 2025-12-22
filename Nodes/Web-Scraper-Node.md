# 📘 Web Scraper Node

## **Description**
This node is used to scrap web content into knowledge sources.

### **Configuration Fields**

When you click on a Web Scraper node, you’ll see next configuration fields:

| Field | Description |
| ----- | ----- |
| **Node Name** | The unique name of this node inside the flow |
| **Input List** | field to provide list of urls to scrap |
| **Output Variable Path** | **Optional** path to save output of the node |
| **Collection Name** | Knowledge collection where scraped content will be saved |
| **Embedding Confige** | Pick the embedding config that will be used to vectorize scraped content |
| **Time To Expire (minutes)** | **Optional** Leave blank for no expiration. Max 7 days. |
---

### **Input list**
To provide input list, you need to create a list variable that contains urls of websites that needed to be scraped. For example, create it in domain:
```
{
  "url_list": [
    "https://www.wikipedia.org/",
    "https://books.toscrape.com/",
    "https://quotes.toscrape.com/",
    "https://datahub.io/",
    "https://openlibrary.org/",
    "https://www.openstreetmap.org/",
    "https://api.github.com/",  
    "https://httpbin.org/"
  ]
}
```

Then ceate inout map for web scraper node:
```
{
    "urls":"variables.url_list"
}
```

**IMPORTANT:** local name for list must be **urls**, otherwise execution will fail.

### **Time To Expire**
Each time when node executes for same collection, old chunks being deleted and rewritten with new ones.
Setting **Time To Expire** allows you to prevent replacing old chunks with new for set amount of time if there were any changes to node's parameters.