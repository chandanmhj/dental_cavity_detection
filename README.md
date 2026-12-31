Explore a research prototype for dental image analysis and PDF reporting. Results require professional review.

# Dental Cavity Detection

This repository contains a small dental-cavity analysis project with two parts:
- Backend: FastAPI service that analyzes uploaded dental X-ray images and returns predictions and a downloadable PDF report.
- Frontend: Vite + React app that lets users upload images and view results.

## Prerequisites
- Python 3.9+ for the backend
- Node.js 18+ and npm/yarn for the frontend

## Backend (server)
- Location: `server`
- Purpose: exposes the analysis API and a PDF-report endpoint.

Quick start (from repository root):

Windows (PowerShell):
```
cd server
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
# or: uvicorn server.main:app --reload --host 127.0.0.1 --port 8000
```

Notes:
 - The server exposes `/health` (GET), `/predict` (POST multipart file `file`) and `/download-pdf` (POST multipart file `file`).
 - The backend entrypoint is `main.py` which uses `uvicorn` when run directly.
 - Dependencies are listed in `server/requirements.txt`.

Key backend files:
- `server/main.py`: FastAPI app, endpoints, and PDF generation.
- `server/model.py`: image analysis and prediction logic.
- `server/schemas.py`: pydantic models used in API responses.
- `server/pdf_report.py`: PDF helper and related utilities.
- `server/utils.py`: miscellaneous helpers.

## Frontend (client)
- Location: `client`
- Purpose: React + Vite app for uploading images and showing predictions.

Quick start (from repository root):
```
cd client
npm install
npm run dev
```

Notes:
 - The frontend uses Vite dev server (default host `http://localhost:5173`).
 - API calls are made to the backend `/predict` and `/download-pdf` endpoints using `axios`.

Key frontend files:
- `client/src/App.jsx`: main app layout and routing.
- `client/src/main.jsx`: app bootstrap.
- `client/src/components/Upload.jsx`: image upload component.
- `client/index.html`: entry HTML used by Vite.

## How to use
1. Start the backend (see Backend section).
2. Start the frontend (see Frontend section).
3. Open the frontend URL shown by Vite, upload an X-ray image, and request prediction.
4. Use the PDF download option to get a PDF report from the backend.

## Troubleshooting
- If the backend fails to start, ensure dependencies are installed and that no other service is using port 8000.
- If CORS errors appear in the browser, confirm the backend is running and that the frontend is calling the correct host/port.

## Next steps / Improvements
- Add a `Makefile` or `scripts` to simplify common tasks.
- Add tests for the backend prediction functions.
- Add Dockerfiles to containerize backend and frontend for consistent deployment.

---
If you want, I can also add a `docker-compose.yml`, or create a one-command script to start both services locally.
