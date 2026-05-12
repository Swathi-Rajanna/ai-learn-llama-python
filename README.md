
# Invoice Intelligence — RAG-based PDF Query Service

A learning project exploring **Retrieval-Augmented Generation (RAG)** for structured document understanding — specifically extracting and querying information from PDF invoices using vector search and LLMs.

Built as a hands-on deep-dive into document AI pipelines, directly connected to real-world invoice automation and dispute resolution workflows.

---

## What It Does

- Accepts PDF invoices via a REST API
- Extracts and chunks text from PDFs using `pdfplumber`
- Embeds and stores chunks in a **ChromaDB** vector store
- Answers natural language queries against the invoice content using **OpenAI**
- Exposes metrics via **Prometheus** for observability

**Example queries it can answer:**
- *"What is the total invoice amount?"*
- *"Who is the vendor?"*
- *"What are the line items and their costs?"*
- *"What is the payment due date?"*

---

## Architecture

```
PDF Upload
    │
    ▼
pdfplumber (text extraction)
    │
    ▼
Text Chunking
    │
    ▼
OpenAI Embeddings
    │
    ▼
ChromaDB (vector store)
    │
    ▼
Query → Similarity Search → LLM → Answer
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API Framework | FastAPI + Uvicorn / Gunicorn |
| PDF Parsing | pdfplumber |
| Vector Store | ChromaDB |
| LLM & Embeddings | OpenAI API |
| Observability | Prometheus + prometheus-fastapi-instrumentator |
| Config | python-dotenv |

---

## Getting Started

### Prerequisites

- Python 3.10+
- OpenAI API key

### Installation

```bash
git clone https://github.com/Swathi-Rajanna/ai-learn-llama-python.git
cd ai-learn-llama-python

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -e .
```

### Configuration

Create a `.env` file in the root:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

### Run the Service

```bash
uvicorn main:app --reload
```

API will be available at `http://localhost:8000`

Metrics available at `http://localhost:8000/metrics`

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/upload` | Upload a PDF invoice |
| `POST` | `/query` | Ask a question against uploaded invoice |
| `GET` | `/health` | Health check |
| `GET` | `/metrics` | Prometheus metrics |

---

## Key Learnings

This project was built to explore:

- **RAG pipeline design** — chunking strategies, embedding models, retrieval tuning
- **Vector databases** — ChromaDB setup, similarity search, collection management
- **PDF parsing challenges** — handling tables, multi-column layouts, and inconsistent invoice formats
- **Production patterns** — wrapping an AI service in FastAPI with observability from the start, not as an afterthought

These learnings directly inform document intelligence work in production — including invoice parsing pipelines and automated dispute resolution workflows.

---

## What's Next

- [ ] Add support for multi-invoice querying
- [ ] Experiment with open-source embedding models (sentence-transformers)
- [ ] Add LlamaIndex as an alternative RAG framework
- [ ] Support for structured output (JSON extraction from invoices)
- [ ] Swap OpenAI for local LLM via Ollama for cost-free inference

---

## Author

**Swathi Rajanna** — Engineering Manager at Maersk GSC  
[LinkedIn](https://linkedin.com/in/swathi-rajanna) · [GitHub](https://github.com/Swathi-Rajanna)
