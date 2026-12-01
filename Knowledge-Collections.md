<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/knowledge-sources/, src/django_app/tables/models/knowledge_models/, src/django_app/tables/services/knowledge_services/ -->
# Knowledge collections

A knowledge collection is a set of documents that agents can search. It is on the **Knowledge** tab of **Storage**. Each document of a collection was a file before you added it.

## Why you need them

An agent cannot read a whole manual each time it answers. A collection lets the agent find only the parts that matter for the question. For example, an agent that plans maintenance can search the equipment manuals for the service interval of one pump.

## RAGs

A collection becomes searchable through a RAG. A RAG is search that gives the agent the relevant parts of the documents. When you create a RAG, EpicStaff indexes the documents of the collection. This uses tokens of your AI model.

There are two kinds:

- **Naive RAG**: EpicStaff splits each document into parts and finds the parts that match the question. It is recommended for small collections and needs few settings.
- **Graph RAG**: EpicStaff finds the things in the documents and the relations between them, and builds a map of them. It is for more complex questions and a broader context. It works best with plain text files.

A collection can have one RAG of each kind. Each RAG uses an embedding model from the **Embedding** section of [AI models](AI-Models). An embedding model turns text into numbers, so that agents can search the text. A **Graph RAG** also needs a model configuration from the **LLM** section.

## Documents

A collection accepts PDF, CSV, MD, DOCX, TXT, JSON and HTML files. You can add documents in three ways:

- Upload them from your computer when you create the collection, or later with **Add file**.
- Use **Add to collection…** on a file or a folder of the **Files** tab.
- Drag a file from the **Files** tab onto the collection.

## Status

Each RAG shows the status of its indexing, for example **Processing**, **Completed** or **Failed**. If you change the settings of a RAG or its embedding model, the status becomes **Outdated**. Then index the collection again.

## Guidance for agents

**Guidance for Agents** describes what is in the collection and which questions it can answer. Agents read this text to decide when to search the collection.

## How it works with other parts

- [Surfaces](Surfaces) give agents access to collections.
- The **Knowledge Retriever** node searches a collection in a flow.
- When you delete a collection, it moves to the **Recycle Bin**.

## Step-by-step instructions

- [How to create a knowledge collection](How-to-Create-a-Knowledge-Collection)
