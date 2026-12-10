<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/knowledge-sources/, frontend/src/app/pages/running-graph/components/warning-messages/, src/django_app/tables/models/knowledge_models/, src/django_app/tables/services/knowledge_services/, src/django_app/tables/services/outdated_knowledge_warning_service.py, src/django_app/tables/migrations/0300_clamp_chunk_overlap_to_half_size.py -->
A knowledge collection is a set of documents that agents can search. It is on the **Knowledge** tab of **Storage**. Each document of a collection was a file before you added it.

## Why you need them

An agent cannot read a whole manual each time it answers. A collection lets the agent find only the parts that matter for the question. For example, an agent that plans maintenance can search the equipment manuals for the service interval of one pump.

## RAGs

A collection becomes searchable through a RAG. A RAG is search that gives the agent the relevant parts of the documents. When you create a RAG, EpicStaff indexes the documents of the collection. This uses tokens of your AI model.

There are two kinds:

- **Naive RAG**: EpicStaff splits each document into parts and finds the parts that match the question. It is recommended for small collections and needs few settings.
- **Graph RAG**: EpicStaff finds the things in the documents and the relations between them, and builds a map of them. It is for more complex questions and a broader context. It works best with plain text files.

A collection can have one RAG of each kind. Each RAG uses an embedding model from the **Embeddings** section of [AI models](AI-Models). An embedding model turns text into numbers, so that agents can search the text. A **Graph RAG** also needs a model configuration from the **LLM** section.

When you create a RAG, the list of embedding models shows all embedding model configurations of your organization. EpicStaff selects the default embedding model of your organization first, if your organization has one. For more information, see [AI models](AI-Models#default-models).

## Documents

A collection accepts PDF, CSV, MD, DOCX, TXT, JSON and HTML files. You can add documents in these ways:

- Upload them from your computer when you create the collection, or later with **Add file**.
- Use **Add to collection…** on a file or a folder of the **Files** tab.
- Drag a file from the **Files** tab onto the collection.

You can also create a collection when you drag files onto the **Knowledge** tab, outside the collections. The files can come from your computer or from the **Files** tab. The tab shows **Drop to create a new collection**. EpicStaff creates the collection, adds the files and opens **Create New Collection**.

You cannot drop files from your computer onto a collection that exists. Only files from the **Files** tab go there.

In the **Upload files** step of **Create New Collection**, you can edit the text of a TXT, MD, CSV, JSON or HTML document. The file must be UTF-8 text. If the file is also in other collections, EpicStaff asks if the change applies there too. For the steps, see [How to create a knowledge collection](How-to-Create-a-Knowledge-Collection#edit-the-text-of-a-document).

## Chunk size and chunk overlap

A **Naive RAG** splits each document into parts. **Chunk Size** sets the size of each part. **Chunk Overlap** sets how much text two parts next to each other share. A **Graph RAG** has the same two settings.

**Chunk Overlap** can be at most half of **Chunk Size**. If the value is larger, the form shows "Must be at most half of the chunk size", with the largest value.

Earlier releases accepted a larger overlap. When you upgrade EpicStaff, it lowers such an overlap to half of the chunk size. If the RAG was indexed, its status becomes **Outdated**. EpicStaff also lowers the overlap when you import an older export file.

## Status

Each RAG shows the status of its indexing: **New**, **Processing**, **Completed**, **Outdated**, **Cancelled**, **Partial** or **Failed**.

An indexed RAG becomes **Outdated** when one of these things happens:

- You select an embedding model of another provider. An embedding model of the same provider does not change the status.
- You change the settings of an indexed document of a **Naive RAG**.
- You change the settings of a **Graph RAG**.
- You delete a document that a **Graph RAG** indexed.
- You edit the text of an indexed document.

An **Outdated** RAG still answers searches, but it uses the documents as they were at the last indexing. Index the collection again to use the current documents.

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
- The **Knowledge Retriever** node searches a collection in a flow.
- When you delete a collection, it moves to the **Recycle Bin**.

## Step-by-step instructions

- [How to create a knowledge collection](How-to-Create-a-Knowledge-Collection)
