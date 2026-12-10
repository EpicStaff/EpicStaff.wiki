<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/files/, frontend/src/app/features/key-value-tables/pages/, frontend/src/app/features/knowledge-sources/pages/collections-list-page/collections-list-page.component.html, frontend/src/app/features/knowledge-sources/components/new-collection-drop-zone/, frontend/src/app/visual-programming/components/flow-files-button/, src/django_app/tables/views/storage_views.py, src/django_app/tables/validators/file_upload_validator.py, src/django_app/tables/services/storage_service/archive_unpacking/, src/django_app/tables/services/base_node_payload_service.py -->
Storage is the data area of an organization. It is the **Storage** item in the sidebar. It keeps the files, the knowledge collections and the key-value tables that your flows and agents use.

## Why you need it

Agents and flows often need data that is not in the prompt. For example, an agent can read a report or search an equipment manual. A flow can keep the number of the last request that it processed, for the next session. Storage keeps this data in one place for the whole organization. All members with the necessary permissions use the same files, collections and tables.

## The tabs of Storage

Storage has three tabs. You see a tab only if your role has the **View** permission for it.

- **Files**
- **Knowledge**
- **Key-Value Tables**

On the **Files** tab and the **Knowledge** tab, a search box finds collections, folders and files. The **Key-Value Tables** tab has its own search for keys.

### Files

The **Files** tab shows the files of the organization in folders. You can upload files, create folders, preview a file and download files or folders. A folder downloads as a ZIP file.

When you upload a compressed file, EpicStaff unpacks it into a new folder with the name of the compressed file. The folders inside it stay the same. EpicStaff unpacks ZIP and TAR files. It does not accept RAR and 7Z files, compressed files with a password, or compressed files that contain program files.

A ZIP file must use the standard Deflate compression, or no compression. EpicStaff does not accept a ZIP file that compresses its files with bzip2 or LZMA. The upload then shows **Rejected** and the reason.

EpicStaff does not accept program files and scripts, for example EXE files. Your administrator sets the largest size of a file and of a compressed file.

When you delete a file or a folder, it moves to the **Recycle Bin**. You can restore it from there for a limited number of days.

### Knowledge

The **Knowledge** tab shows the knowledge collections of the organization. A knowledge collection is a set of documents that agents can search.

A collection can have one or more RAGs. A RAG is search that gives the agent the relevant parts of the documents. Each RAG is a **Naive RAG** or a **Graph RAG**.

You can put a file from the **Files** tab into a collection in these ways:

- Use **Add to collection…** on the file.
- Drag the file onto a collection on the **Knowledge** tab.
- Drag the file onto the **Knowledge** tab, outside the collections. EpicStaff creates a new collection with the file.

When you drag a file and hold it over the **Knowledge** tab, the tab opens. In the collection, the file becomes a document.

For more information, see [Knowledge collections](Knowledge-Collections).

### Key-Value Tables

The **Key-Value Tables** tab shows the key-value tables of the organization. A key-value table keeps values under keys, for example the current status of each maintenance request under its request number.

Flows read and write these tables with the **Key-Value** node. You can also edit the values by hand. The table shows which flow changed each value last.

For more information, see [Key-value tables](Key-Value-Tables).

## How it works with other parts

A file in Storage is not available to every agent. In a flow, an agent can use a file or a folder only when both of these conditions are true:

- A surface of the agent gives access to the file or the folder.
- The flow has the same file or folder, or a folder that contains it.

For example, a surface gives access to the folder "Inspection reports", but the flow has only one file from this folder. Then the agent cannot use the folder or the file. Outside a flow, for example in Agent Chats, only the surface decides. For all cases, see [Surfaces](Surfaces#files-in-flows).

You add files to a flow in two places. In Storage, use **Add to flow** on a file or a folder. In the flow editor, click **Add files**.

Other parts of EpicStaff that use Storage:

- [Surfaces](Surfaces) give agents access to files and knowledge collections.
- The **Knowledge Retriever** node finds the relevant parts of a knowledge collection in a flow.
- The **File Extractor** node takes the text out of a file.
- A session keeps a list of the files in Storage that it changed.

## Step-by-step instructions

- [How to upload files to Storage](How-to-Upload-Files-to-Storage)
- [How to add files to a flow](How-to-Add-Files-to-a-Flow)
- [How to create a knowledge collection](How-to-Create-a-Knowledge-Collection)
- [How to create a key-value table](How-to-Create-a-Key-Value-Table)
