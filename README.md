# 🔍 RAG Search Techniques – Hands-on Implementation

## 📌 About

This repository contains my hands-on experiments with different Retrieval-Augmented Generation (RAG) search techniques using Python and LangChain.

The main goal was to understand how different search methods work, how documents are retrieved based on user queries, and how embedding models and vector databases help improve information retrieval.

Rather than focusing only on theory, I implemented these techniques through practical coding exercises.

## 🚀 Implementations

### 1. Semantic Search
- Explored semantic chunking using LangChain's `SemanticChunker`.
- Used embeddings to understand the meaning of text.
- Implemented similarity-based document retrieval.
- Experimented with the `all-MiniLM-L6-v2` embedding model.

### 2. Hybrid Search
- Combined keyword-based search and semantic search.
- Implemented BM25 for keyword retrieval.
- Used ChromaDB for vector-based retrieval.
- Explored how combining both approaches helps retrieve relevant documents.

### 3. Technical Documentation Search
- Built a hands-on search system for technical documentation.
- Implemented BM25 keyword search and semantic search.
- Combined search results using Reciprocal Rank Fusion (RRF).
- Used an LLM to generate answers based on retrieved documents.

## 🛠️ Tech Stack

- **Language:** Python
- **Framework:** LangChain
- **Embedding Models:**
  - `all-MiniLM-L6-v2`
  - `nomic-embed-text`
- **LLM:** `llama3.2`
- **Vector Database:** ChromaDB
- **Retrieval:** BM25, Semantic Search, Hybrid Search
- **Model Runtime:** Ollama
- **Environment:** Google Colab / Jupyter Notebook

## 🧠 Key Concepts Explored

- Semantic Search
- Keyword-Based Search (BM25)
- Hybrid Search
- Semantic Chunking
- Text Embeddings
- Vector Similarity
- Vector Database
- Reciprocal Rank Fusion (RRF)
- Retrieval-Augmented Generation (RAG)

## 📂 Repository Structure

```text
Rag_Search/
│
├── Semantic_Search.ipynb
├── Hybrid_search.ipynb
├── Techinical_Documentation_Search.ipynb
└── README.md
```

## 🎯 Learning Outcomes

Through these hands-on implementations, I gained practical experience in:

- Understanding different RAG retrieval techniques.
- Exploring how embedding models convert text into numerical representations.
- Understanding the difference between keyword and semantic retrieval.
- Combining multiple retrieval methods using hybrid search.
- Working with ChromaDB as a vector database.
- Exploring local embedding and LLM models using Ollama.
- Understanding how retrieved context is used to generate answers.

## 👨‍💻 Learning Approach

This repository represents my practical learning journey in exploring RAG search techniques, embedding models, vector databases, and information retrieval using Python.

**Learning by building, experimenting, and understanding how things work.**
