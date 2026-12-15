# UniAssist AI

An AI-powered university student assistant built with Python, Retrieval-Augmented Generation (RAG), and Large Language Models (LLMs).

> **Project status:** Initial setup — development has not started yet.

## Overview

UniAssist AI is a planned academic assistant that will help university students find answers to questions about academic regulations, courses, credit hours, examinations, and other university information.

The system will retrieve relevant information from approved university documents and use an LLM to generate clear answers grounded in those sources.

## Planned features

- Ask academic questions in natural language.
- Retrieve relevant passages from university documents using RAG.
- Display document sources and page references where available.
- Support Arabic and English queries.
- Avoid unsupported answers when the knowledge base does not contain enough information.
- Provide a simple web-based chat interface.
- Evaluate retrieval quality and answer faithfulness.

These are planned features, not implemented capabilities yet.

## Planned technology stack

| Component | Candidate technology |
|---|---|
| Programming language | Python |
| User interface | Streamlit |
| RAG orchestration | LangChain or a lightweight custom pipeline |
| Embeddings | Multilingual sentence-transformer model |
| Vector database | ChromaDB |
| Language model | Selected after evaluating suitable hosted models |
| Deployment | Streamlit Community Cloud with external model inference |

The final choices may change after testing model quality, Arabic/English performance, latency, and deployment cost.

## Planned architecture

1. **Document ingestion:** Load approved PDF and text documents.
2. **Preprocessing:** Extract text, clean it, and preserve document metadata.
3. **Chunking:** Split documents into searchable passages.
4. **Embedding:** Convert passages into vector representations.
5. **Vector storage:** Store embeddings and metadata in ChromaDB.
6. **Retrieval:** Find passages relevant to a student's question.
7. **Generation:** Provide retrieved context to the selected LLM.
8. **Response:** Return an answer with source references when available.

## Repository structure

The codebase and folders will be added incrementally as the project is implemented.

## Development roadmap

- [ ] Set up the Python project and virtual environment.
- [ ] Collect and organize approved university documents.
- [ ] Implement document ingestion and text extraction.
- [ ] Build the embedding and vector-storage pipeline.
- [ ] Implement retrieval and source-aware answer generation.
- [ ] Integrate and evaluate suitable LLMs.
- [ ] Build the Streamlit chat interface.
- [ ] Add automated tests and RAG evaluation.
- [ ] Deploy the application and document the live demo.

## Running the project

The application is not implemented yet. Setup and run instructions will be added when the first working version is ready.

## Responsible use

UniAssist AI is an educational information assistant. Answers should be checked against the cited official university documents. The application is not an official university service and must not replace guidance from university staff.

## Author

**Abdelrahman Fathy**  
Computer and Data Science Graduate — Artificial Intelligence

- GitHub: [@Abdelrahman20244](https://github.com/Abdelrahman20244)

---

Built with Python and a focus on reliable, source-grounded academic assistance.
