<p align="center">
  <img src="assets/branding/banner.svg" alt="BIS SAHAYTA â€” STANDARDS &amp; DOCUMENT INTELLIGENCE" width="100%"/>
</p>

<p align="center">
  <a href="#problem-statement">Problem</a> Â·
  <a href="#proposed-solution">Solution</a> Â·
  <a href="#core-capabilities">Capabilities</a> Â·
  <a href="#system-architecture">Architecture</a> Â·
  <a href="#installation">Installation</a> Â·
  <a href="#testing--evaluation">Testing</a> Â·
  <a href="#security-considerations">Security</a>
</p>

---

**BIS SAHAYTA** â€” Multilingual RAG, 4-tier PDF/OCR extraction & compliance engine for BIS standards.

## Working Product Showcase

<p align="center">
  <img src="assets/demos/demo.gif" alt="BIS SAHAYTA Live Demonstration" width="92%"/>
</p>

| Api Docs | Mobile |
| :---: | :---: |
| ![Api Docs](assets/screenshots/api-docs.png) | ![Mobile](assets/screenshots/mobile.png) |

| Overview |
| :---: |
| ![Overview](assets/screenshots/overview.png) |

---

## Problem Statement

Navigating Bureau of Indian Standards (BIS) Quality Control Orders and dense technical PDFs across Indian languages is slow and error-prone.

## Proposed Solution

BIS Sahayta combines a 4-tier PDF/OCR extraction pipeline with FAISS vector retrieval, citation verification, QCO compliance checking, and a React client featuring automatic script detection for multilingual browser TTS.

---

## Core Capabilities

- 4-tier document extraction (`pdfplumber`, `pdfminer.six`, `PyMuPDF`, `Tesseract OCR`)
- FAISS vector search with citation verification and Gemini/Mock LLM routing
- Multilingual browser-native TTS supporting Devanagari, Telugu, Urdu, Bengali, Tamil, and English

---

## System Architecture

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="BIS SAHAYTA System Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
  React[React + Multilingual TTS] --> API[FastAPI X-API-Key Gate]
  API --> OCR[4-Tier PDF/OCR]
  API --> RAG[FAISS Vector RAG + Citation Check]
  API --> QCO[QCO Compliance Engine]
```

---

## Technology Stack

Python 3.10+, FastAPI, FAISS, SentenceTransformers, React, Vite, Pytest

---

## Installation

```bash
git clone https://github.com/nayefsiddique-eng/bis-sahayta.git
cd bis-sahayta/backend && pip install -r requirements.txt
python -m uvicorn app.main:app --port 8000 --reload
# Frontend: cd ../frontend && npm ci && npm run dev
```

See [`.env.example`](backend/.env.example) for required environment variables and [`CONTRIBUTING.md`](CONTRIBUTING.md) for development guidelines.

## API & Interactive Documentation

When running locally, interactive OpenAPI / Swagger documentation is served at `http://127.0.0.1:8000/docs`.

---

## Testing & Evaluation

- **Automated Suite:** `117` backend `pytest` tests (`cd backend && python -m pytest -q`) plus `npm run build` production verification.

---

## Security Considerations

API routes enforce `X-API-Key` middleware, request rate limiting, and explicit CORS origin controls.

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and disclosure practices.

## Known Limitations

Local OCR defaults to `mock` mode unless Tesseract binaries are installed on the host.

## Roadmap

- Automated BIS QCO gazette feed synchronization
