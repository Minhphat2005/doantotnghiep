# Smart Learning Assistant – Backend

Backend API built with Python and FastAPI.

## 1. Requirements

- Python 3.11 or newer
- pip

## 2. Create a virtual environment

From the repository root:

```bash
cd backend
python -m venv .venv
```

Activate it:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

## 4. Configure environment

Copy `.env.example` to `.env`, then fill in local configuration values.

Do not commit `.env`, Firebase service-account JSON files, or API keys.

## 5. Run the API

Run from the `backend` directory:

```bash
uvicorn app.main:app --reload
```

- API root: http://127.0.0.1:8000/
- Health check: http://127.0.0.1:8000/api/health
- Swagger docs: http://127.0.0.1:8000/docs

## Current scope

This is the initial application skeleton. Firebase Admin initialization, authentication
middleware, Firestore services, Gemini integration, document processing, and RAG
endpoints will be added in later steps and must be tested before being marked complete.
