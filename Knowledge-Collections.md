<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/knowledge-sources/, frontend/src/app/pages/running-graph/components/warning-messages/, src/django_app/tables/models/knowledge_models/, src/django_app/tables/services/knowledge_services/, src/django_app/tables/services/outdated_knowledge_warning_service.py, src/django_app/tables/migrations/0300_clamp_chunk_overlap_to_half_size.py -->
A knowledge collection is a set of documents that agents can search. It is on the **Knowledge** tab of **Storage**, in the list on the left (1). Each document of a collection was a file before you added it.

## Why you need them

An agent cannot read a whole manual each time it answers. A collection lets the agent find only the parts that matter for the question. For example, an agent that plans maintenance can search the equipment manuals for the service interval of one pump.

## RAGs

A collection becomes searchable through a RAG. The RAGs of a collection are under **RAG Types** (2). A RAG is search that gives the agent the relevant parts of the documents. Before a RAG can search, EpicStaff indexes the documents for it.

Indexing does not start by itself. You start it after you configure the RAG, and EpicStaff first shows an estimate of tokens and cost. Indexing uses tokens of the embedding model. A **Graph RAG** also uses tokens of its AI model.

There are two kinds:

- **Naive RAG**: EpicStaff splits each document into parts and finds the parts that match the question. It is a good choice for small collections and needs few settings.
- **Graph RAG**: EpicStaff finds the things in the documents and the relations between them, and builds a map of them. It is for more complex questions and a broader context. It works best with plain text files.

**Create New Collection** also shows **Hybrid RAG**, but you cannot select it.

A collection can have one RAG of each kind. If you create a RAG of a kind that the collection already has, EpicStaff asks you first. **Replace** permanently deletes the old RAG and its index, and then creates the new RAG. This needs the **Delete** permission for **Knowledge**.

Each RAG uses an embedding model from the **Embeddings** section of [AI models](AI-Models). An embedding model turns text into numbers, so that agents can search the text. A **Graph RAG** also needs a model configuration from the **LLM** section.

When you create a RAG, the list of embedding models shows all embedding model configurations of your organization. EpicStaff selects the default embedding model of your organization first, if your organization has one. For more information, see [AI models](AI-Models#default-models).

## Documents

A collection accepts PDF, CSV, MD, DOCX, TXT, JSON and HTML files. The documents of a collection are under **Collection Files** (3). You can add documents in these ways:

<p align="center"><img src="images/knowledge-collection.png" width="800" alt="A collection with a completed Naive RAG and two files."></p>

- Upload them from your computer when you create the collection, or later with **Add file**.
- Use **Add to collection…** on a file or a folder of the **Files** tab.
- Drag a file from the **Files** tab onto the collection.

You can also create a collection when you drag files onto the **Knowledge** tab, outside the collections. The files can come from your computer or from the **Files** tab. The tab shows **Drop to create a new collection**. EpicStaff creates the collection, adds the files and opens **Create New Collection**.

You cannot drop files from your computer onto a collection that exists. Only files from the **Files** tab go there.

When you add a file from the **Files** tab, EpicStaff copies it into the collection. If you change or delete the file on the **Files** tab later, the document does not change. To use the new version, delete the document and add the file again. EpicStaff skips a file when the collection already has a document with the same name and size.

In the **Upload files** step of **Create New Collection**, you can edit the text of a TXT, MD, CSV, JSON or HTML document. The file must be UTF-8 text. If the file is also in other collections, EpicStaff asks if the change applies there too. For the steps, see [How to create a knowledge collection](How-to-Create-a-Knowledge-Collection#edit-the-text-of-a-document).

## Settings of a Naive RAG

A **Naive RAG** splits each document into parts, and each document has its own settings. **Chunk Strategy** sets how EpicStaff splits the document. **Chunk Size** sets the size of each part. **Chunk Overlap** sets how much text two parts next to each other share. The default is **token**, with a size of 1000 and an overlap of 150.

| Chunk strategy | For which files | More settings |
|---|---|---|
| **token** | All files | None |
| **character** | All files | **Regex**: a pattern that marks where a part ends. |
| **markdown** | MD files only | **Headers to Split On**, **Return Each Line**, **Strip Headers** |
| **HTML** | HTML files only | **Preserve Links**, **Normalize Text**, **External Metadata**, **Denylist Tags** |
| **JSON** | JSON files only | None |
| **csv** | CSV files only | **Rows In Chunk** (default 150) and **Headers level** (default 1), in place of the size and the overlap |

**Chunk Size** can be from 20 to 8000. **Chunk Overlap** can be at most half of **Chunk Size**. If the value is larger, the form shows "Must be at most half of the chunk size", with the largest value.

Earlier releases accepted a larger overlap. When you upgrade EpicStaff, it lowers such an overlap to half of the chunk size. If the RAG was indexed, its status becomes **Outdated**. EpicStaff also lowers the overlap when you import an older export file.

## Settings of a Graph RAG

A **Graph RAG** has one set of settings for all its documents, under **Index Parameters**:

| Setting | What it does | Default |
|---|---|---|
| **Chunk Strategy** | Splits the documents by **tokens** or by **sentences**. | **tokens** |
| **Chunk Size** | The size of each part, from 100 to 10000. | 1200 |
| **Chunk Overlap** | How much text two parts next to each other share. At most half of **Chunk Size**. | 100 |
| **Entity Types** | The kinds of things that EpicStaff finds in the documents, for example equipment or location. | organization, person, geo, event |
| **Max Gleanings** | How many more times the AI model reads each part to find things that it missed. More passes use more tokens. | 1 |
| **Max Cluster Size** | The largest number of things in one group of the map. | 10 |

You can change these settings only when **Index Mode** is **Total re-index**. A **Graph RAG** works best with TXT files. For other files, the RAG shows "Non-txt files may not be properly processed, resulting in empty search results."

## Status

Each RAG shows the status of its indexing:

| Status | Meaning |
|---|---|
| **New** | The RAG is not indexed yet. |
| **Processing** | Indexing runs now. |
| **Completed** | All documents are indexed. |
| **Outdated** | The RAG is indexed, but something changed after the indexing. |
| **Cancelled** | Somebody stopped the indexing. |
| **Partial** | Some documents are indexed and some failed. Only a **Naive RAG** has this status. |
| **Failed** | Indexing failed. |

If a **Naive RAG** shows **Failed** or **Partial**, open it from **RAG Types**. Each document that failed shows the error under its row. For example, the provider key of the embedding model is wrong.

After indexing, you can see how many tokens it used. Click the arrow icon next to the RAG in **RAG Types**. Its tooltip is **Show indexing usage**. It shows **Last indexing** and **Total**, with the tokens and the cost.

To delete a RAG, click the close icon (×) on its row. Its tooltip is **Delete RAG**. The delete is permanent, and the RAG does not go to the Recycle Bin.

An indexed RAG becomes **Outdated** when one of these things happens:

- You select an embedding model of another provider. An embedding model of the same provider does not change the status.
- You change the settings of an indexed document of a **Naive RAG**.
- You change the settings of a **Graph RAG**.
- You delete a document that a **Graph RAG** indexed.
- You edit the text of an indexed document.

An **Outdated** RAG still answers searches, but it uses the documents as they were at the last indexing. Index the RAG again to use the current documents. See [Index a Naive RAG again](How-to-Create-a-Knowledge-Collection#index-a-naive-rag-again) and [Index a Graph RAG again](How-to-Create-a-Knowledge-Collection#index-a-graph-rag-again).

When a session starts, EpicStaff checks the RAGs that the nodes of the flow search. This includes the nodes of the flows that Subflow nodes run. If a RAG is **Outdated**, the session shows a message under **Warnings**. The message names the collection, the node and the reason. The session still runs. For more information, see [Sessions](Sessions).

## Views of a Graph RAG

After indexing, a **Graph RAG** has two more tabs: **Graph Visualization** and **Data Tables**.

- **Graph Visualization** shows the things that EpicStaff found in the documents and the relations between them. **Group by Community** gives the same color to the things of one group. **Fit** shows the whole map.
- When you click a thing or a relation, its details have **Open in**. It opens the item in a table of **Data Tables**.
- In **Data Tables**, **Linked to** shows only the rows that are linked to a row of another table.

## Guidance for agents

**Guidance for Agents** describes what is in the collection and which questions it can answer. Agents read this text to decide when to search the collection.

## How it works with other parts

- [Surfaces](Surfaces) give agents access to collections.
- The [Knowledge Retriever](Nodes#data--code) node searches a collection in a flow.
- When you delete a collection, it moves to the [Recycle Bin](Recycle-Bin). The delete takes it out of the **Knowledge Retriever** nodes and the surfaces that use it. A restore does not put it back into them. A deleted document or RAG does not go to the Recycle Bin. You cannot restore it. See [What happens when you delete](Recycle-Bin#what-happens-when-you-delete).

## Step-by-step instructions

- [How to create a knowledge collection](How-to-Create-a-Knowledge-Collection)
