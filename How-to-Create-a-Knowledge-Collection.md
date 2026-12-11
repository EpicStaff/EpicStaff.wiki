<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/knowledge-sources/components/create-collection-dialog/, frontend/src/app/features/knowledge-sources/components/indexing-confirmation-dialog/, frontend/src/app/features/knowledge-sources/components/rag-configuration-dialog/, frontend/src/app/features/knowledge-sources/components/naive-rag-configuration/, frontend/src/app/features/knowledge-sources/components/graph-rag-configuration/, frontend/src/app/features/knowledge-sources/pages/collections-list-page/components/collection-details/collection-rags/, frontend/src/app/features/knowledge-sources/components/new-collection-drop-zone/, frontend/src/app/features/knowledge-sources/components/document-content-editor/, frontend/src/app/features/knowledge-sources/services/collection-creation.service.ts, frontend/src/app/features/knowledge-sources/helpers/chunk-overlap-limit.util.ts, frontend/src/app/features/knowledge-sources/constants/constants.ts -->
This page shows how to create a knowledge collection with a **Naive RAG** or a **Graph RAG**. For example, a collection of equipment manuals that agents can search. A RAG is search that gives the agent the relevant parts of the documents.

## Before you start

- Create a model configuration in the **Embeddings** section of **AI Models**. See [How to create a model configuration](How-to-Create-a-Model-Configuration).
- Your role must allow you to create and edit knowledge collections.

## Create a collection

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Click **Create collection**.

<p align="center"><img src="images/storage-knowledge-tab.png" width="800" alt="The Knowledge tab of Storage with the Create collection button."></p>

4. In **Collection Name**, enter a name, for example "Pump manuals".
5. In **Guidance for Agents**, describe what is in the collection and which questions it answers. The text can have at most 2000 characters.
6. Drag the files into the dialog, or click the area and select the files.
7. Wait until all files finish uploading.
8. Click **Next**.

<p align="center"><img src="images/create-collection.png" width="800" alt="The first step of Create New Collection with the name, the guidance for agents and two uploaded files."></p>

9. Click **Naive RAG**.
10. In **Embedder**, check the embedding model.
11. Click **Next**.

<p align="center"><img src="images/select-rag.png" width="800" alt="The Select RAG step with Naive RAG selected and the embedding model."></p>

12. If a document needs other settings, click **Tune** in its row.
13. In **Editing File Parameters**, change the settings.
14. Click the close icon (×) at the top right of **Editing File Parameters**.

<p align="center"><img src="images/collection-tune.png" width="800" alt="Editing File Parameters with the chunk settings of one document and the close icon."></p>

15. Select the check boxes of the documents that you want to index. The check box next to **FILES** selects all documents.

<p align="center"><img src="images/collection-configure.png" width="800" alt="The Configure step with all documents selected."></p>

16. To change the settings of all selected documents at a time, click **Bulk configuration**.
17. In the **For selected:** row, set the values.
18. Click **Apply**.
19. Click **Save & run indexing**.

<p align="center"><img src="images/collection-bulk.png" width="800" alt="The For selected row of Bulk configuration with the Apply button, and Save &amp; run indexing."></p>

20. Read the estimate of tokens and cost.
21. Click **Start Indexing**.

<p align="center"><img src="images/confirm-indexing.png" width="800" alt="The Confirm Indexing dialog with the estimate of tokens and cost."></p>

Result: EpicStaff indexes the documents. When the RAG shows **Completed**, agents can search the collection.

> Note: EpicStaff creates the collection when you click **Create collection** in step 3, and the RAG when you click **Next** in step 11. If you close the dialog before the end, they stay on the **Knowledge** tab. Open the collection to continue, or delete it.

> Note: For the chunk strategies and their settings, see [Settings of a Naive RAG](Knowledge-Collections#settings-of-a-naive-rag). You can keep the default settings. EpicStaff saves the settings when you click **Save & run indexing**. To see the parts of a document before indexing, click **Show** in **Editing File Parameters**.

> Note: **Next** stays unavailable while files are still uploading.

> Note: **Embedder** shows the default embedding model of your organization first, if your organization has one. The list shows all embedding model configurations.

> Note: **Chunk Overlap** can be at most half of **Chunk Size**.

> Note: Each file can be at most 20 MB. If the person who installed EpicStaff set a lower limit, the lower limit applies. The collection accepts PDF, CSV, MD, DOCX, TXT, JSON and HTML files.

> Note: Indexing can take from seconds to hours, by the number and size of the documents.

> Note: To give an agent access to the collection, add it to a surface. See [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface).

## Create a collection with a Graph RAG

### Before you start

- Create a model configuration in the **LLM** section of **AI Models**. The **Graph RAG** uses this model to find the things in the documents and the relations between them.

### Steps

1. Do steps 1 to 8 of [Create a collection](#create-a-collection).
2. Click **Graph RAG**.
3. In **Embedder**, check the embedding model.
4. In **AI Model**, select the model configuration.
5. Click **Next**.

<p align="center"><img src="images/collection-graph-rag.png" width="800" alt="The Select RAG step with Graph RAG selected, the embedding model and the AI model."></p>

6. To change the settings, select **Total re-index** in **Index Mode**.
7. If you selected **Total re-index**, change the settings under **Index Parameters**.
8. Select the check boxes of the documents that you want to index.
9. Click **Save & run indexing**.

<p align="center"><img src="images/collection-graph-configure.png" width="800" alt="The Configure step of a Graph RAG with Total re-index, the index parameters and all documents selected."></p>

10. Read the estimate of tokens and cost.
11. Click **Start Indexing**.

Result: EpicStaff indexes the documents. When the RAG shows **Completed**, agents can search the collection.

> Note: **Next** stays unavailable until you select a model in **AI Model**.

> Note: For the settings, see [Settings of a Graph RAG](Knowledge-Collections#settings-of-a-graph-rag). You can keep the default settings.

## Create a collection from dropped files

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Drag the files from your computer onto the tab, outside the collections. The tab shows **Drop to create a new collection**.
4. Drop the files.

<p align="center"><img src="images/collection-drop.png" width="800" alt="The Knowledge tab while files are dragged onto it, with Drop to create a new collection."></p>

5. Continue with step 4 of [Create a collection](#create-a-collection).

Result: EpicStaff creates the collection and opens **Create New Collection** on the **Upload files** step. The step shows the files.

> Note: You can also drag files from the **Files** tab. When you hold them over the **Knowledge** tab, the tab opens.

> Note: EpicStaff skips the files of a type or a size that a collection does not accept.

## Edit the text of a document

You can edit the text of a TXT, MD, CSV, JSON or HTML document in the **Upload files** step of **Create New Collection**. When you click a document of a collection on the **Knowledge** tab, the same step opens in **Update RAG in Collection**.

### Steps

1. In the list of files, click the document.
2. Click **Edit**.

<p align="center"><img src="images/document-edit-open.png" width="800" alt="A document selected in the Upload files step and the Edit button above its text."></p>

3. Change the text.
4. Click **Save**.

<p align="center"><img src="images/document-edit.png" width="800" alt="The text of a document in the editor with the Save button."></p>

5. If the **Save a shared file** dialog opens, select **Change it in those collections too** to change all collections.
6. If the **Save a shared file** dialog is open, click **Save** in it.

Result: EpicStaff shows "Document saved". If the document was indexed, its RAG becomes **Outdated**.

> Note: The **Save a shared file** dialog opens when the file is also in other collections. If you do not select **Change it in those collections too**, EpicStaff changes the document only in this collection.

> Note: The file must be UTF-8 text. Otherwise, EpicStaff shows "This file is not UTF-8 text, so it cannot be edited."

> Note: If another person saved the document after you opened it, EpicStaff keeps your text and shows **Load current version**.

## Index a Naive RAG again

When a RAG is **Outdated**, index it again so that searches use the current documents. For the reasons, see [Status](Knowledge-Collections#status).

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Click the collection.
4. In **RAG Types**, click **Naive RAG**.

<p align="center"><img src="images/collection-open-rag.png" width="800" alt="A collection on the Knowledge tab with its Naive RAG in RAG Types."></p>

5. Select the check boxes of the documents that you want to index again.
6. Click **Save & run indexing**.
7. Read the estimate of tokens and cost.
8. Click **Re-index**.

<p align="center"><img src="images/collection-reindex.png" width="680" alt="The Confirm Re-indexing dialog with the estimate and the Re-index button."></p>

Result: EpicStaff indexes the documents again. When the RAG shows **Completed**, searches use the current documents.

> Note: The check box in the header row of the table selects all documents. **Save & run indexing** stays unavailable until you select a document.

> Note: The dialog in step 8 is **Confirm Re-indexing** when at least one selected document was indexed before. Otherwise, it is **Confirm Indexing**, and the button is **Start Indexing**.

## Index a Graph RAG again

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Click the collection.
4. In **RAG Types**, click **Graph RAG**.
5. In **Index Mode**, select **Total re-index**.
6. Select the check boxes of the documents that you want to index again.
7. Click **Save & Re-index**.

<p align="center"><img src="images/graph-rag-reindex.png" width="800" alt="Graph RAG Configuration with Total re-index, all documents selected and Save &amp; Re-index."></p>

8. Click **Re-index**.

Result: EpicStaff indexes the documents again with the current settings of the RAG. When the RAG shows **Completed**, searches use the current documents.

> Note: With **Update new**, EpicStaff indexes only the documents that were not indexed before, and you cannot change the settings.
