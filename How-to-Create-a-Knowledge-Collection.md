<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/knowledge-sources/components/create-collection-dialog/, frontend/src/app/features/knowledge-sources/components/indexing-confirmation-dialog/, frontend/src/app/features/knowledge-sources/components/new-collection-drop-zone/, frontend/src/app/features/knowledge-sources/components/document-content-editor/, frontend/src/app/features/knowledge-sources/services/collection-creation.service.ts, frontend/src/app/features/knowledge-sources/helpers/chunk-overlap-limit.util.ts, frontend/src/app/features/knowledge-sources/constants/constants.ts -->
This page shows how to create a knowledge collection with a **Naive RAG**, for example a collection of equipment manuals that agents can search. A RAG is search that gives the agent the relevant parts of the documents.

## Before you start

- Create a model configuration in the **Embeddings** section of **AI Models**. See [How to create a model configuration](How-to-Create-a-Model-Configuration).
- Your role must allow you to create and edit knowledge collections.

## Create a collection

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Click **Create collection**.
4. In **Collection Name**, enter a name, for example "Pump manuals".
5. In **Guidance for Agents**, describe what is in the collection and which questions it answers.
6. Drag the files into the dialog, or click the area and select the files.
7. Wait until all files finish uploading.
8. Click **Next**.
9. Click **Naive RAG**.
10. In **Embedder**, make sure that the correct embedding model is selected.
11. Click **Next**.
12. Check the settings of the files. You can keep the default settings.
13. Click **Save & run indexing**.
14. Read the estimate of tokens and cost.
15. Click **Start Indexing**.

Result: EpicStaff indexes the documents. When the RAG shows **Completed**, agents can search the collection.

> Note: **Next** stays unavailable while files are still uploading.

> Note: **Embedder** shows the default embedding model of your organization first, if your organization has one. The list shows all embedding model configurations.

> Note: **Chunk Overlap** can be at most half of **Chunk Size**.

> Note: Each file can be at most 20 MB. The collection accepts PDF, CSV, MD, DOCX, TXT, JSON and HTML files.

> Note: Indexing can take from seconds to hours, by the number and size of the documents.

> Note: To give an agent access to the collection, add it to a surface. See [How to give an agent access with a surface](How-to-Give-an-Agent-Access-with-a-Surface).

## Create a collection from dropped files

### Steps

1. In the sidebar, click **Storage**.
2. Click the **Knowledge** tab.
3. Drag the files from your computer onto the tab, outside the collections. The tab shows **Drop to create a new collection**.
4. Drop the files.
5. Continue with step 4 of [Create a collection](#create-a-collection).

Result: EpicStaff creates the collection and opens **Create New Collection** on the **Upload files** step. The step shows the files.

> Note: You can also drag files from the **Files** tab. Hold them over the **Knowledge** tab until it opens.

> Note: EpicStaff skips the files of a type or a size that a collection does not accept.

## Edit the text of a document

You can edit the text of a TXT, MD, CSV, JSON or HTML document in the **Upload files** step of **Create New Collection**.

### Steps

1. In the list of files, click the document.
2. Click **Edit**.
3. Change the text.
4. Click **Save**.
5. If the **Save a shared file** dialog opens, select **Change it in those collections too** to change all collections.
6. If the **Save a shared file** dialog is open, click **Save** in it.

Result: EpicStaff shows "Document saved". If the document was indexed, its RAG becomes **Outdated**.

> Note: The **Save a shared file** dialog opens when the file is also in other collections. If you do not select **Change it in those collections too**, EpicStaff changes the document only in this collection.

> Note: The file must be UTF-8 text. Otherwise, EpicStaff shows "This file is not UTF-8 text, so it cannot be edited."

> Note: If another person saved the document after you opened it, EpicStaff keeps your text and shows **Load current version**.
