# secure-rag-knowledge-assistant
A role-aware RAG knowledge assistant using hybrid retrieval (BM25 + BGE), Reciprocal Rank Fusion, cross-encoder reranking, grounded DeepSeek responses, and semantic caching with access-scope and knowledge-version validation.
# Secure RAG Knowledge Assistant

## Overview

This project implements a Retrieval-Augmented Generation (RAG) knowledge assistant designed to provide accurate, evidence-based answers from an organization's internal knowledge base.

The system combines keyword-based retrieval, dense semantic search, Reciprocal Rank Fusion (RRF), and cross-encoder reranking to retrieve relevant information before generating a response using an LLM.

It also demonstrates role-based document access, source attribution, safe fallback responses, and semantic caching with access-scope and knowledge-version validation.

The goal is to explore how a RAG system can be designed to improve retrieval quality, maintain answer grounding, and reduce unnecessary LLM calls while respecting document access restrictions.

## Key Features

- **Document Ingestion:** Parse and normalize PDF, HTML, CSV, and text-based knowledge sources.
- **Hybrid Retrieval:** Combine BM25 keyword retrieval with BGE dense semantic retrieval.
- **Reciprocal Rank Fusion (RRF):** Merge multiple ranked result lists into a unified ranking.
- **Cross-Encoder Reranking:** Re-score retrieved candidates to improve evidence relevance.
- **Role-Based Access Control:** Filter documents based on trusted application roles, department permissions, and active source status.
- **Grounded Answer Generation:** Generate answers using retrieved evidence through the DeepSeek API.
- **Source Attribution:** Preserve source IDs, filenames, and document locations to support traceability.
- **Safe Fallback:** Return a controlled response when sufficient authorized evidence is unavailable.
- **Semantic Caching:** Reuse semantically similar questions while validating access scope and knowledge versions.
- **Cache Compatibility Checks:** Reject cache entries when permissions or source versions no longer match.
- **Basic Retrieval Trace:** Track retrieved record IDs and response latency without logging full sensitive document contents.

## Architecture

```text
                 KNOWLEDGE INGESTION
                         |
          PDF / HTML / CSV / TXT Sources
                         |
              Parse and Normalize
                         |
              Validate Source Records
                         |
              Chunk / Add Metadata
                         |
                  Create Embeddings
                         |
                 Knowledge Base
                         |
                         v
                    QUERY PLANE
                         |
                  User Question
                         |
                 Authenticate
                         |
              Determine User Role
                         |
               Filter Authorized Data
                         |
              +----------+----------+
              |                     |
          BM25 Search          BGE Dense Search
              |                     |
              +----------+----------+
                         |
                 Reciprocal Rank
                     Fusion
                         |
               Candidate Retrieval
                         |
              Cross-Encoder Reranking
                         |
                 Build Evidence
                         |
               Grounded LLM Answer
                         |
                Source Attribution
                         |
                 Safe Fallback
                         |
                         v
                Semantic Cache
          Access Scope + Version Check
```

## Technology Stack

- Python
- Pandas
- NumPy
- PyPDF
- BeautifulSoup
- Rank-BM25
- Sentence Transformers
- BGE Small Embedding Model
- Cross-Encoder Reranker
- DeepSeek API
- Google Colab

## Models Used

**Embedding Model:** `BAAI/bge-small-en-v1.5`

**Reranking Model:** `cross-encoder/ms-marco-MiniLM-L-6-v2`

**LLM:** DeepSeek API

## Security and Reliability Concepts

The project explores several important design principles:

- User permissions should come from trusted application state rather than the user's question.
- Retrieval should only consider active documents authorized for the user's role.
- Answers should be grounded in retrieved evidence.
- Source identity and version information should be preserved.
- Semantic similarity alone should not determine whether a cached answer is safe to reuse.
- Cache entries should be rejected when access scope or knowledge versions change.
- The system should avoid generating unsupported answers when approved evidence is missing.

## How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Upload the knowledge-base source files along with the required manifest CSV.
4. Configure the DeepSeek API key securely using Colab Secrets.
5. Run the notebook cells in order.
6. Test successful retrieval, grounded answer generation, fallback behavior, and cache validation.

## Example Use Cases

- Internal HR policy assistant
- Finance and expense policy assistant
- Operations knowledge assistant
- Role-aware enterprise document search
- Evidence-grounded question answering

## Learning Outcomes

This project demonstrates practical understanding of:

- RAG pipeline design
- Document ingestion and metadata management
- Hybrid information retrieval
- Semantic embeddings
- Reciprocal Rank Fusion
- Cross-encoder reranking
- Role-based access filtering
- Grounded LLM response generation
- Source provenance
- Semantic caching
- Retrieval and response traceability

## Project Status

Educational prototype demonstrating RAG system design concepts. It is not a production-ready enterprise deployment.

## Author

Mradul Yadav

B.Tech Computer Science and Engineering | Aspiring Data Scientist

GitHub: https://github.com/mradul0412
