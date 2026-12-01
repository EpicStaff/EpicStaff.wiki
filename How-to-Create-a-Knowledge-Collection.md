<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/knowledge-sources/components/create-collection-dialog/, frontend/src/app/features/knowledge-sources/components/indexing-confirmation-dialog/, frontend/src/app/features/knowledge-sources/constants/constants.ts -->
# How to create a knowledge collection

This page shows how to create a collection with a **Naive RAG**. For example, a collection of equipment manuals that agents can search.

## Before you start

- Create a model configuration in the **Embedding** section of **AI Models**. See [How to create a model configuration](How-to-Create-a-Model-Configuration).
- Your role must allow you to create and edit knowledge collections.

## Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Click **Create collection**.
4. In **Collection Name**, enter a name, for example "Pump manuals".
5. In **Guidance for Agents**, describe what is in the collection and which questions it answers.
6. Drag the files into the dialog, or click the area and select the files.
7. Click **Next**.
8. Click **Naive RAG**.
9. In **Embedder**, select the embedding model.
10. Click **Next**.
11. Check the settings of the files. You can keep the default settings.
12. Click **Save & run indexing**.
13. Read the estimate of tokens and cost.
14. Click **Start Indexing**.

Result: EpicStaff indexes the documents. When the RAG shows **Completed**, agents can search the collection.

> Note: Each file can be at most 20 MB. The collection accepts PDF, CSV, MD, DOCX, TXT, JSON and HTML files.

> Note: Indexing can take from seconds to hours, by the number and size of the documents.

> Note: To give an agent access to the collection, add it to a surface. See [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface).
