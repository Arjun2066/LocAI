
# LocAI

<div align="center">
  <img src="assets/locAI_PIC.pngLocAI_PIC.png" alt="LocAI Logo" width="500"/>
</div>

### Your research workspace. Your AI. Your device.

LocAI is an open-source, browser-based AI research workspace designed to help you organize documents, search knowledge semantically, and conduct research using locally running AI models.

The goal is simple: **bring AI-powered research directly into the browser without depending on external AI APIs or sending your documents to remote servers.**

> 🚧 **Work in Progress:** LocAI is currently in its early development stage. Features and architecture are subject to change.

## ✨ Vision

LocAI aims to provide a private research environment where users can:

- Import PDFs and Markdown documents.
- Organize and manage a personal document library.
- Search documents using natural language.
- Retrieve relevant information using semantic and hybrid search.
- Ask questions across multiple documents.
- Generate answers grounded in source material.
- Explore research through an AI agent that gathers and evaluates evidence.
- Access their research without requiring a permanent backend.

## 🔒 Local-First AI

Privacy is a core design principle.

LocAI is being designed around a 100% local-AI architecture:

- **Local LLM inference:** Language models run directly in the browser.
- **Local embeddings:** Document embeddings are generated on the user's device.
- **Local search:** Document retrieval and indexing happen locally.
- **Local persistence:** Documents and indexes are stored in browser storage.
- **No external AI APIs:** Core AI functionality does not depend on cloud AI providers.

Model downloads and initial application setup may require an internet connection. Offline functionality will be developed as part of the project.

## 🛠️ Planned Technology Stack

| Technology | Purpose |
|---|---|
| TypeScript | Application logic and type safety |
| React | User interface |
| Vite | Development and build tooling |
| Transformers.js | Local embedding generation |
| WebLLM | Browser-based LLM inference |
| Orama | Semantic and hybrid search |
| IndexedDB | Local data persistence |
| PDF.js | PDF text extraction |
| Web Workers | Background processing |

## 🏗️ Development Roadmap

- [ ] **Phase 1 — Foundation**
  - [ ] Set up React + TypeScript application.
  - [ ] Build the research workspace interface.
  - [ ] Implement PDF and Markdown uploads.
  - [ ] Extract and process document text.
  - [ ] Implement local document persistence.

- [ ] **Phase 2 — Search Engine**
  - [ ] Implement document chunking.
  - [ ] Generate local embeddings.
  - [ ] Integrate Orama.
  - [ ] Implement semantic search.
  - [ ] Implement hybrid retrieval.

- [ ] **Phase 3 — Local AI**
  - [ ] Integrate WebLLM.
  - [ ] Implement local model management.
  - [ ] Build the RAG pipeline.
  - [ ] Generate answers with source citations.

- [ ] **Phase 4 — Research Agent**
  - [ ] Implement query decomposition.
  - [ ] Build multi-document retrieval.
  - [ ] Implement evidence collection.
  - [ ] Add evidence sufficiency checks.
  - [ ] Generate research summaries.

- [ ] **Phase 5 — Advanced Features**
  - [ ] Offline support.
  - [ ] Document comparison.
  - [ ] Research report generation.
  - [ ] Performance optimization.
  - [ ] Extensible document processing architecture.

## 🎯 Project Philosophy

LocAI is not intended to be just another PDF chatbot.

The long-term goal is to build a modular research engine that combines local AI inference, intelligent retrieval, and evidence-driven agent workflows.

The emphasis is on:

- Privacy by design.
- Modular architecture.
- Reliable retrieval.
- Verifiable answers.
- Performance on consumer hardware.
- Open-source development.

## 🤝 Contributing

LocAI is being developed as an open-source project. Contributions, discussions, bug reports, and ideas will be welcome as the project matures.

## 📜 License

MIT License (planned).

---

**LocAI — Private research. Local intelligence. Verifiable answers.**
