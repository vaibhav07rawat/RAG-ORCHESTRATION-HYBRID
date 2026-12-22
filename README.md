# RAG Orchestration Hybrid

A document-intelligence application for extracting text and tables from PDFs and images, asking questions about processed documents, and searching indexed content with Retrieval-Augmented Generation (RAG). It combines a FastAPI backend with a clean, responsive dashboard for common OCR and RAG workflows.

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

## Highlights

- **Document OCR:** Submit PDFs and supported image files for page-by-page text extraction.
- **Table workflows:** Extract and export tables from processed documents.
- **Document chat:** Ask questions against OCR-extracted content.
- **RAG tools:** Query indexed content and browse available corpus documents when the required services are configured.
- **Dashboard:** Upload documents, review OCR output, chat, browse corpus entries, and inspect backend status from a responsive web UI.
- **Session and task management:** Track work through backend sessions and task endpoints.

## Architecture

```text
Browser dashboard (frontend/)
          │ HTTP / JSON / multipart upload
          ▼
FastAPI service (backend/)
   ├── OCR and page processing
   ├── Table extraction and export
   ├── Document chat and analysis
   └── Optional RAG, database, and knowledge-graph integrations
```

## Repository layout

```text
backend/       FastAPI service, OCR/RAG modules, routers, and tests
frontend/      Responsive dashboard (HTML, CSS, JavaScript)
documentation/ Architecture and integration documentation
notebooks/     Research and experimentation notebooks
```

## Requirements

- Python 3.12 or newer
- PyTorch build compatible with your operating system and hardware
- Model weights and data configured locally; these are not included in the repository
- Optional database, vector/RAG, LLM, or graph services for their corresponding features

> Hardware and dependency requirements vary by OCR model. Check `backend/requirements.txt` and the project documentation before installation. A CUDA-specific PyTorch dependency may need to be replaced with the build appropriate for your machine.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/vaibhav07rawat/RAG-ORCHESTRATION-HYBRID.git
cd RAG-ORCHESTRATION-HYBRID
```

### 2. Create an environment and install dependencies

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configure models and optional services

Provide the model paths and environment variables required by your local setup. See the files in `documentation/` and the backend configuration for supported settings. Keep secrets in a local `.env` file or environment variables; do not commit credentials, model weights, or private datasets.

### 4. Start the API

From the `backend/` directory:

```bash
uvicorn server_with_task_management:app --host 0.0.0.0 --port 8000
```

- Health check: `http://localhost:8000/health`
- Interactive API documentation: `http://localhost:8000/docs`

### 5. Start the dashboard

In another terminal, from the repository root:

```bash
python -m http.server 5173 --directory frontend
```

Open `http://localhost:5173` in your browser. The dashboard expects the API at `http://localhost:8000` by default. To point it at another API address, use:

```text
http://localhost:5173/?api=http://YOUR_HOST:8000
```

For different frontend and backend origins, configure the backend's CORS policy to allow the dashboard origin. Avoid exposing a development server publicly without suitable authentication and network controls.

## Typical workflow

1. Start the API and open the dashboard.
2. Create or use an OCR session and upload a PDF or image in **OCR Studio**.
3. Review extracted page text and export tables when available.
4. Ask questions in **Chat & RAG**. RAG corpus queries require the optional indexing and service configuration.
5. Check **System** for API health and available performance metrics.

## API overview

The backend provides endpoints for session creation, document upload, chat, analysis, table export, system health, performance metrics, and RAG corpus operations. For the authoritative request schemas, run the API and visit `/docs`.

Common routes include:

| Capability | Route |
|---|---|
| Create session | `POST /session/create` |
| Upload for OCR | `POST /upload/` |
| Chat with document | `POST /chat/` |
| Analyze document text | `POST /analyze/` |
| Export all tables | `GET /export-all/{session_id}` |
| System metrics | `GET /system-stats` |
| Health check | `GET /health` |
| List RAG documents | `GET /rag/documents` |
| RAG chat | `POST /rag-chat/` |

## Tests

Run the backend tests from the `backend/` directory:

```bash
python -m pytest -q
```

Some tests or features may require model files, a GPU, sample documents, environment variables, or external services. Check those prerequisites before interpreting environment-dependent failures.

## Security and data

- Do not commit `.env` files, API keys, credentials, model weights, private documents, or generated OCR output.
- Treat uploaded documents and extracted text as sensitive data; configure storage and access controls for your use case.
- Keep the local development API on a trusted network unless it has been secured for deployment.

## License and attribution

See [`LICENSE`](LICENSE) for the license terms. This repository is a derivative of [RootAggarwal/OCR](https://github.com/RootAggarwal/OCR); consult and preserve the original project's attribution and license requirements when using or redistributing its work.
