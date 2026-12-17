# AI-Powered Document QA (RAG)

Ask questions about your documents and get answers grounded in the document itself — not in a model's memory.

> **Status:** Project overview and architecture. The code is being prepared for this repository. This project is **not live** and is not claimed as a production deployment.

---

## Problem

Useful information sits inside long documents, and finding one specific answer means reading or searching through all of them. A general chatbot can also answer confidently without ever looking at your document.

## What I Built

A question-answering application where users upload documents and ask questions about their content. The system retrieves the most relevant passages first, then generates an answer from that retrieved context using Retrieval-Augmented Generation (RAG).

## Architecture

```text
Documents
   │  upload
   ▼
Extract & clean text ──► Split into chunks ──► Embeddings
                                                  │
                                                  ▼
                                            Qdrant vector store
                                                  ▲
User question ──► Embed question ──► Retrieve relevant chunks
                                                  │
                                                  ▼
                                    LLM answer grounded in context
                                                  │
                                                  ▼
                                            FastAPI response
```

1. **Documents in** — accept uploaded documents, extract and clean the text.
2. **Chunking** — split the content into smaller chunks that can be searched precisely.
3. **Embeddings** — convert chunks into vectors that capture meaning.
4. **Vector store** — save embeddings in Qdrant for fast similarity search.
5. **Retrieval** — embed the user's question and retrieve the most relevant passages.
6. **Generation** — the LLM answers using the retrieved context.
7. **API** — FastAPI serves the workflow as an API.

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| RAG framework | LangChain |
| Vector database | Qdrant |
| API | FastAPI |
| AI | LLMs, embeddings, prompt engineering |

## Repository Status

- ✅ Project overview and architecture documented here
- 🚧 Source code is being prepared and will be added to this repository
- ❌ Not live — there is no public deployment of this project yet

## Author

**Anil Polipalli** — AI Engineer | Generative AI, RAG & LLM Applications

- 🌐 Portfolio: https://anilkumarpolipalli24.github.io/portfolio/
- 💼 LinkedIn: https://www.linkedin.com/in/anil-polipalli-4b3701442/
- ✉️ Email: anilpolipalli02@gmail.com
