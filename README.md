# BIM Compliance Intelligence System

**RAG-enabled compliance analysis for Building Information Models**

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![API](https://img.shields.io/badge/API-FastAPI-009688)
![Vector Store](https://img.shields.io/badge/Vector%20Store-FAISS-orange)
![Use](https://img.shields.io/badge/Use-Academic%20%26%20Research-lightgrey)

This system parses IFC models, product data sheets, process documents, building regulations and project requirements. A deterministic rule engine decides compliance, and Retrieval-Augmented Generation (RAG) answers plain-language questions with traceable, auditable reasoning.

## Contents

- [Overview](#overview)
- [Design Principles](#design-principles)
- [Architecture](#architecture)
- [Data Layers](#data-layers)
- [Compliance Engine](#compliance-engine)
- [RAG Pipeline](#rag-pipeline)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Project Status](#project-status)
- [License](#license)

## Overview

In BIM workflows, compliance information is spread across disconnected sources:

| Source | Format | Purpose |
|---|---|---|
| Geometry | IFC | What is actually built |
| Product specifications | Excel / PDF | Material properties and fire ratings |
| Process documents | PDF / Excel | Construction procedures |
| Regulations | PDF | Legal compliance thresholds |
| Project requirements | Excel / PDF | Project-specific standards |

The system unifies these five layers into one explainable pipeline.

**Intended users:** BIM engineers, fire safety reviewers, compliance teams and digital construction teams.

## Design Principles

- **Deterministic before generative.** Verdicts are rule-based. The LLM is used only for explanation.
- **Explainable by design.** Answers cite their source layer (L1–L5).
- **Local-first.** Parsing, rule evaluation and vector search run on your machine. If you enable a hosted LLM (Groq or Gemini), the question and retrieved context are sent to that provider.
- **Built for engineering use.** Missing data is reported explicitly as `MISSING_PROPERTY`.

## Architecture

```mermaid
flowchart TD
    A["Data ingestion<br/>L1 IFC · L2 Product · L3 Process · L4 Regulations · L5 Requirements"]
    B["Deterministic compliance engine<br/>compliance_inference.json"]
    C["Unified FAISS vector store"]
    Q["User question"]
    R["Query router<br/>(intent detection)"]
    S["Structured responder<br/>(anti-hallucination)"]
    L["Optional LLM layer<br/>(explanation only)"]
    O["Engineer-readable answer"]

    A -->|JSON records| B
    A --> C
    B --> C
    Q --> R
    C --> R
    R --> S
    S --> L
    S --> O
    L --> O
```

## Data Layers

| Layer | Role | Input | Output | Contents |
|---|---|---|---|---|
| **L1** IFC Model | What is built | `.ifc` | `L1_ifc.json` | Element IDs, entity types, materials, properties (Width, Length, FireRating) |
| **L2** Product Data | What it is | Excel / PDF | `L2_product.json` | System type, fire ratings, manufacturer constraints, compressive strength |
| **L3** Process | How it is built | PDF / Excel | `L3_process.json` | Construction procedures used as RAG context |
| **L4** Regulations | The authority | PDF | `L4_regulation.json` | Clauses with thresholds, element types and operators |
| **L5** Requirements | The context | Excel / PDF | `L5_requirement.json` | Required fire ratings, scope, compliance priority |

An example L4 source is the Tamil Nadu Combined Development and Building Rules, 2019.

## Compliance Engine

Located in `src/inference/compliance_engine.py`, the engine:

1. **Matches** L1 elements to L4 rules by `element_type_normalized`.
2. **Merges** L2 product data to fill properties missing from L1.
3. **Evaluates** numeric thresholds using `>=`, `<=`, `>` and `<`.
4. **Assigns** a status: `COMPLIANT`, `NON_COMPLIANT` or `MISSING_PROPERTY`.

Example record from `compliance_inference.json`:

```json
{
  "element_id": "1IwQbMyrr3zPxzRC_0XKuh",
  "element_name": "YC-ST-WA-EIP",
  "element_type": "IfcWall",
  "property": "FireRating_min",
  "effective_value": 60,
  "required_value": 120,
  "operator": ">=",
  "unit": "min",
  "status": "NON_COMPLIANT",
  "gap": -60,
  "suggestion": "Upgrade to a product with higher fire resistance rating meeting the required 120 min.",
  "source_rule": "Fire resistance clause 45...",
  "source_layer": "L4"
}
```

## RAG Pipeline

| Component | Technology |
|---|---|
| Vector store | FAISS (local) |
| Embeddings | `sentence-transformers` |
| LLM (optional) | Groq (Llama 3) or Gemini |
| Query routing | Custom intent detection |
| Hallucination control | `StructuredResponder` |

### Query Routing

| Question type | Example | Sources |
|---|---|---|
| Compliance | "Which walls fail fire safety?" | `compliance_inference.json` |
| Element information | "What is the width of beams?" | L1 and L2 |
| Regulations | "What does clause 58 say?" | L4 |
| Product | "Which products meet EI120?" | L2 |
| General | "Explain TNCDBR 2019 setbacks" | Full semantic retrieval |

## Getting Started

### Prerequisites

- Python 3.9 or later
- Git
- A Groq or Gemini API key (for LLM explanations)

### Installation

```bash
git clone https://github.com/Mounika-S-S/bim_rag.git
cd bim_rag
python -m venv venv
```

Activate the virtual environment:

```bash
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Configuration

```bash
cp .env.example .env         # Windows: copy .env.example .env
```

Add your `GROQ_API_KEY` or `GEMINI_API_KEY` to `.env`. Do not commit this file.

## Usage

**Command line**

```bash
python -m src.app
```

**API server**

```bash
uvicorn src.api:app --reload --port 8000
```

Interactive API docs are served by FastAPI at `http://localhost:8000/docs` by default.

**Web frontend** (in a second terminal)

```bash
cd frontend
python -m http.server 5500
```

Then open `http://localhost:5500`.

**Typical workflow:** create a project → upload L1–L5 files → run inference → build the vector store → ask questions.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/ping` | Health check |
| `GET` | `/projects` | List projects |
| `POST` | `/projects` | Create a project |
| `POST` | `/upload` | Upload and parse a layer file |
| `POST` | `/run-inference` | Run the compliance engine |
| `POST` | `/build-vector-store` | Embed records into FAISS |
| `POST` | `/query` | Ask a compliance question |
| `POST` | `/feedback` | Rate an answer |
| `POST` | `/history/clear` | Clear session history |
| `DELETE` | `/project` | Delete a project and its data |

## Project Structure

```
bim_rag/
├── src/
│   ├── app.py          # CLI entry point and orchestration
│   ├── api.py          # FastAPI REST layer
│   ├── core/           # Schema, JSON storage, model manager
│   ├── ingestion/      # IFC parser, L4 pipeline
│   ├── l2/             # Product data pipeline
│   ├── l3/             # Process document pipeline
│   ├── l4/             # Regulation clause segmenter
│   ├── l5/             # Requirements pipeline
│   ├── inference/      # Compliance engine
│   ├── rag/            # Unified FAISS vector store
│   ├── reasoning/      # LLM client, structured responder
│   ├── retrieval/      # Query router, retriever
│   ├── embedding/      # Embedding utilities
│   ├── evaluation/     # RAGAS, BLEU, ROUGE metrics
│   ├── finetuning/     # Feedback logging
│   └── utils/          # Shared helpers
├── data/
│   ├── processed/      # Per-project records and FAISS index
│   └── chat_history/   # Session logs
├── frontend/           # Web UI
├── evaluation/         # Evaluation scripts and reports
├── notebooks/          # Colab fine-tuning notebooks
├── tests/              # Unit and integration tests
├── requirements.txt
└── .env
```

## Technology Stack

| Area | Technology |
|---|---|
| IFC parsing | `ifcopenshell` |
| PDF extraction | `pdfplumber`, `PyMuPDF`, `PyPDF2` |
| Excel parsing | `pandas`, `openpyxl` |
| Retrieval | `faiss-cpu`, `sentence-transformers` |
| LLM | `groq` (Llama 3), Gemini |
| REST API | `fastapi`, `uvicorn` |
| Evaluation | `ragas`, `rouge-score`, `nltk` |
| Fuzzy matching | `fuzzywuzzy` |

## Project Status

| Feature | Status |
|---|---|
| L1–L5 ingestion | ✅ Complete |
| Deterministic compliance engine | ✅ Complete |
| FAISS vector store | ✅ Complete |
| Structured responder | ✅ Complete |
| REST API and web frontend | ✅ Complete |
| Chat history and sessions | ✅ Complete |
| Feedback logging | ✅ Complete |
| RAGAS / BLEU / ROUGE evaluation | ✅ Complete |
| LLM fine-tuning pipeline (Colab) | ⏳ In progress |

## Disclaimer

This tool supports compliance review and does not replace verification by a qualified professional or approval by the relevant authority.

## License

For academic and research purposes. See `LICENSE` for details.
