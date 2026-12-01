# CodeMap — Semantic Source-Code Navigator

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-green)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

## 📖 Overview
**CodeMap** is an intelligent, semantic search engine for Python repositories. When developers inherit an unfamiliar codebase, traditional keyword search (Ctrl+F) fails to capture semantic intent. CodeMap solves this by parsing source code safely via AST, generating semantic embeddings, and allowing developers to ask natural-language questions (e.g., *"Where is the database connection initialized?"*). 

Crucially, CodeMap is built on a **strict zero-hallucination policy**: every explanation and code snippet is strictly grounded in the actual repository files, complete with exact file paths and line number citations.

## ✨ Key Features
- **Safe Static Parsing:** Extracts functions, classes, and docstrings using Python's `ast` module without executing untrusted code.
- **Hybrid Retrieval:** Combines lexical search (BM25) with semantic vector search (Sentence Transformers) for maximum recall.
- **Zero-Hallucination Grounding:** LLM explanations are strictly constrained to retrieved context; no invented functions or paths.
- **Code Navigation:** Visualize caller/callee relationships and navigate through dependencies.
- **Investigation Notebook:** Save queries, annotate code snippets, and export research sessions.
- **Incremental Indexing:** Detects file changes via hashing and updates the index without full re-ingestion.

## 🏗️ Architecture & Data Flow

```mermaid
graph TD
    A[User Uploads/Selects Python Repo] --> B[Safe AST Parser]
    B --> C[Extract Symbols, Docstrings, Paths]
    C --> D[Embedding Model: all-MiniLM-L6-v2]
    D --> E[(Vector DB: FAISS / ChromaDB)]
    C --> F[(Keyword Index: BM25)]
    
    G[User Natural Language Query] --> H[Query Embedding & Tokenization]
    H --> E
    H --> F
    E --> I[Hybrid Retriever & Reranker]
    F --> I
    I --> J[LLM Grounded Explanation Engine]
    J --> K[UI: Code Snippet + Exact Line Citations]
