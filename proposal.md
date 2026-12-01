# Project Proposal: CodeMap — Semantic Source-Code Navigator

## 1. Problem Statement
When developers join a new team or contribute to an unfamiliar open-source repository, they waste hours navigating complex codebases to understand architecture and locate specific logic. Traditional keyword search (e.g., Ctrl+F) fails to capture semantic intent (e.g., searching "how is user authentication handled?" won't find a function named `verify_jwt_token`). CodeMap solves this by providing a semantic, natural-language search engine for Python repositories that grounds every answer in exact file paths and line numbers, strictly preventing AI hallucinations.

## 2. Intended Users
*   **Primary:** Software engineers onboarding to new internal codebases or open-source projects.
*   **Secondary:** Code reviewers and technical leads needing to quickly trace data flows or understand legacy modules.

## 3. Functional & Non-Functional Requirements Summary
**Functional:**
*   Import and index Python repositories (parsing functions, classes, docstrings, and AST relations).
*   Implement lexical (keyword), semantic (embedding), and hybrid retrieval.
*   Retrieve and rank relevant code snippets from natural-language queries with exact file/line citations.
*   Provide a developer-facing explanation pane with confidence limits.
*   Support multi-step architecture questions and caller/callee navigation.
*   Handle repository revisions via incremental re-indexing.
*   Include a saved "investigation notebook" for query history and annotations.

**Non-Functional:**
*   **Zero Hallucinations:** Never fabricate functions, paths, or line numbers.
*   **Safety:** Never execute imported source code; parse safely using AST/Tree-sitter.
*   **Performance:** Cache embeddings, control memory usage, and report query latency.
*   **Security:** Exclude secrets/sensitive files by configuration; enforce upload limits.

## 4. Dataset & Environment
*   **Primary Dataset:** CodeSearchNet (Python subset) for benchmarking and initial indexing.
*   **User Data:** Users can import their own local Python repositories.
*   **License Review:** CodeSearchNet is MIT licensed. User code will be processed locally and not redistributed.

## 5. Architecture & Methodology
*   **Frontend:** React or Streamlit (for rapid, clean UI development).
*   **Backend:** FastAPI (Python) for high-performance async handling of search and indexing.
*   **Parsing:** `tree-sitter` or Python `ast` module for safe, static code parsing (no execution).
*   **Vector Database:** FAISS or ChromaDB for local, CPU-friendly embedding storage.
*   **Embedding Model:** `all-MiniLM-L6-v2` (local, fast) or OpenAI `text-embedding-3-small` (API).
*   **LLM:** OpenAI GPT-4o-mini or Anthropic Claude Haiku for grounded code explanation (using strict RAG context).

```mermaid
graph TD
    A[User Uploads/Selects Repo] --> B[Static Parser AST/Tree-sitter]
    B --> C[Extract Symbols, Docstrings, Paths]
    C --> D[Embedding Model]
    D --> E[(Vector DB: FAISS/Chroma)]
    F[User Natural Language Query] --> G[Query Embedding]
    G --> E
    E --> H[Hybrid Retriever BM25 + Vector]
    H --> I[LLM Grounded Explanation]
    I --> J[UI: Code Snippet + Line Citations]
