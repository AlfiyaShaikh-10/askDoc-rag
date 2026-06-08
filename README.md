# AskDoc: RAG-Powered PDF Assistant

A **Retrieval-Augmented Generation (RAG)** system designed to ingest, chunk, and embed PDF documents into a **ChromaDB** vector store. This enables **semantic search** and **context-aware Q&A** over any PDF, orchestrated by **LangChain** and powered by **Groq** for ultra-fast LLM inference.

##  Architecture Overview

The pipeline follows a standard RAG flow:

1.  **Ingestion**: Load PDF content.
2.  **Chunking**: Split text into manageable segments.
3.  **Embedding**: Convert text to vectors.
4.  **Storage**: Save vectors in **ChromaDB**.
5.  **Retrieval**: Search for relevant context based on user query.
6.  **Generation**: Use **Groq** to generate answers using the retrieved context.
