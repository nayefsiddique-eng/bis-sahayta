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

## System Architecture Overview

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="bis-sahayta System Architecture" width="100%"/>
</p>

---

## Full System Architecture

```mermaid
flowchart TD
    subgraph Client Layer
        UI["React Web Client (Vite, Lucide UI, Markdown, TTS Service)"]
    end

    subgraph API Gateway & Proxy
        ViteProxy["Vite Dev Server Proxy (/api/*)"] --> FastAPI["FastAPI Backend (Port 8000)"]
    end

    subgraph Security & Middleware
        FastAPI --> AuthMiddleware["X-API-Key Tracing & Authentication"]
        AuthMiddleware --> CORS["CORS & Request Logging"]
    end

    subgraph Backend API Routers
        CORS --> ChatRouter["/api/chat & /api/sessions"]
        CORS --> DocRouter["/api/documents"]
        CORS --> CompRouter["/compliance"]
        CORS --> FlashRouter["/api/flashcards"]
        CORS --> VoiceRouter["/voice (WebSocket)"]
    end

    subgraph Core Engines & Services
        ChatRouter --> RAGService["RAG Vector Service (FAISS + SentenceTransformers)"]
        ChatRouter --> LLMService["LLM Provider (Google Gemini 2.5 Flash / Mock)"]
        DocRouter --> OCRService["Multi-Tier Document Extractor"]
        CompRouter --> CompEngine["QCO Compliance Engine"]
        ChatRouter --> SessionDB["SQLite Session Store (sessions.db)"]
    end

    subgraph Multi-Tier PDF & Image Extraction
        OCRService --> E1["1. pdfplumber (Native PDF Text)"]
        OCRService --> E2["2. pdfminer.six (Fallback PDF Parser)"]
        OCRService --> E3["3. PyMuPDF fitz"]
        OCRService --> E4["4. Tesseract OCR Engine (Scanned Images)"]
    end

    UI --> ViteProxy
```

---

## Quick Start Guide

### Prerequisites
- **Python**: `3.10` or higher
- **Node.js**: `v18` or higher
- **npm**: `v9` or higher

---

### 1. Backend Setup (FastAPI)

```powershell
# 1. Navigate to backend directory
cd backend

# 2. Create and activate a Python virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1   # On Linux/macOS: source venv/bin/activate

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Copy environment configuration file
Copy-Item .env.example .env

# 5. Add your Gemini API key in backend/.env:
# GEMINI_API_KEY="your_api_key_here"

# 6. Start backend development server
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

---

### 2. Frontend Setup (React + Vite)

```powershell
# Open a new terminal and navigate to frontend
cd frontend

# 1. Install dependencies
npm ci

# 2. Copy frontend environment config
Copy-Item .env.example .env

# 3. Start Vite frontend dev server
npm run dev -- --host 127.0.0.1
```

Once running, open your browser to **`http://127.0.0.1:5173/`**.

---

## Environment Configuration

### Backend (`backend/.env`)

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `API_KEY` | `demo-key-123` | Secret header key expected by backend middleware (`X-API-Key`) |
| `LLM_PROVIDER` | `gemini` | AI Provider selection (`gemini` or `mock`) |
| `GEMINI_API_KEY` | `""` | Google AI Studio API key |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Gemini model name |
| `OCR_PROVIDER` | `mock` | OCR Engine (`mock` or `tesseract`) |
| `UPLOAD_DIR` | `storage/uploads` | Directory path for uploaded user files |
| `VECTORSTORE_DIR` | `storage/vectorstore` | FAISS index and chunk storage path |

### Frontend (`frontend/.env`)

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `VITE_API_KEY` | `demo-key-123` | Matches backend `API_KEY` for header requests |

---

## Testing & Verification Suite

### Backend Unit & Integration Tests (117 Tests)

```powershell
cd backend
python -m pytest -q
```

### Python Syntax Verification

```powershell
cd backend
python -m compileall -q app
```

### Frontend Production Build

```powershell
cd frontend
npm run build
```

### Automated End-to-End Live Acceptance Test

With the backend running on `http://127.0.0.1:8000`:
```powershell
cd backend
python scratch/e2e_live_test.py
```

---

## Multilingual Speech Synthesis (TTS) Engine

The frontend includes an advanced, browser-native TTS service ([frontend/src/services/ttsService.js](frontend/src/services/ttsService.js)):

- **Automatic Script Language Detection**: Detects Devanagari (Hindi/Marathi), Telugu, Urdu, Bengali, Tamil, Kannada, Malayalam, Gujarati, and English using Unicode character ranges.
- **Markdown & Citation Pre-cleaning**: Strips raw Markdown syntax (`#`, `**`, ` ``` `, URLs) and citation tags (`[1]`, `[2]`) prior to speech synthesis.
- **Long Response Chunking**: Splits responses into natural paragraph and clause boundaries, queuing chunks sequentially to prevent browser speech cutoffs.
- **Voice Fallback Hierarchy**: Matches exact locale (`hi-IN`, `te-IN`) $\rightarrow$ language prefix $\rightarrow$ Indian English voice $\rightarrow$ system default voice.

---

## Repository Directory Map

```text
bis-sahayta/
├── backend/
│   ├── app/
│   │   ├── main.py              # Application entrypoint & FastAPI app setup
│   │   ├── core/
│   │   │   ├── config.py        # Settings & environment variables
│   │   │   ├── exceptions.py    # Global exception handlers
│   │   │   └── middleware.py    # Authentication & tracing middleware
│   │   ├── routers/
│   │   │   ├── chat.py          # Chat, session & document RAG router
│   │   │   ├── documents.py     # Document upload & text extraction router
│   │   │   ├── compliance.py    # QCO compliance router
│   │   │   ├── flashcards.py    # Revision cards generator router
│   │   │   └── voice.py         # Voice WebSockets router
│   │   └── services/
│   │       ├── llm_service.py   # Gemini & Mock LLM provider integrations
│   │       ├── rag_service.py   # FAISS vector store & retrieval engine
│   │       ├── ocr_service.py   # Multi-tier PDF & OCR extraction pipeline
│   │       └── session_db.py    # SQLite session persistence DB
│   ├── storage/                 # Storage for uploads & FAISS index
│   ├── tests/                   # 117-test pytest suite
│   ├── requirements.txt         # Python package dependencies
│   └── README.md                # Backend specific documentation
├── frontend/
│   ├── src/
│   │   ├── main.jsx             # React main component & UI pages
│   │   ├── styles.css           # Global stylesheet
│   │   └── services/
│   │       └── ttsService.js    # Multilingual TTS engine
│   ├── package.json             # Pinned npm dependencies
│   └── vite.config.js           # Vite server & proxy configuration
├── scripts/
│   └── smoke.ps1                # Verification PowerShell script
└── README.md                    # Root project documentation
```

---

## Security & Contribution Governance

- Vulnerability reporting: [`SECURITY.md`](SECURITY.md)
- Contribution workflow: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Change history: [`CHANGELOG.md`](CHANGELOG.md)
