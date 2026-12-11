# AI Research Assistant

A full-stack research assistant built with FastAPI and React. Submit a topic and watch a three-step agent pipeline (Researcher, Analyst, and Writer) run in real time over Server-Sent Events (SSE). The final report is rendered as Markdown.

The app runs in demo mode without an API key. Set an OpenRouter key to generate responses with a live model.

## Features

- Real-time agent status updates over SSE
- Markdown research report output
- Demo mode that works without external API credentials
- Optional OpenRouter integration
- Configurable backend URL and CORS origins

## Project layout

```text
backend/
  main.py              FastAPI app and agent pipeline
  requirements.txt     Python dependencies
  .env.example         Backend environment template
frontend/
  src/                 React application and components
  package.json         Frontend scripts and dependencies
  vite.config.js       Vite configuration
```

## Run locally

Requirements: Python 3.10+ and Node.js 20.19+ or 22.12+.

### Backend

```bash
cd backend
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Optionally copy `.env.example` to `.env` in the `backend` directory and add your OpenRouter key. Without it, the app uses demo responses. Keep `.env` local; the repository ignores it.

```bash
uvicorn main:app --reload --port 8000
```

The backend health endpoint is available at `http://localhost:8000/health`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. By default, the frontend connects to `http://localhost:8000`. To use a different backend URL, copy `frontend/.env.example` to `frontend/.env.local` and set `VITE_API_URL` (for example, `VITE_API_URL=https://your-api.example.com`).

## Environment variables

| Variable | Used by | Purpose | Default |
| --- | --- | --- | --- |
| `OPENROUTER_API_KEY` | Backend | Enables live model responses | Demo mode when unset |
| `ALLOWED_ORIGINS` | Backend | Comma-separated allowed browser origins | Local Vite origins |
| `VITE_API_URL` | Frontend | Backend base URL, without a trailing slash | `http://localhost:8000` |

Keep real credentials in local environment files or deployment settings. Do not commit them.

## Deployment

The frontend and backend can be deployed as separate Render services connected to the same GitHub repository.

### Backend web service

Create a **Web Service** with these settings:

| Setting | Value |
| --- | --- |
| Root Directory | `backend` |
| Runtime | Python |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn main:app --host 0.0.0.0 --port $PORT` |
| Health Check Path | `/health` |

Add these environment variables in Render (do not upload a `.env` file):

| Variable | Value |
| --- | --- |
| `ALLOWED_ORIGINS` | `*` temporarily, then the deployed frontend origin, such as `https://your-frontend.onrender.com` |
| `OPENROUTER_API_KEY` | Your key (optional; without it, the app uses demo responses) |

### Frontend static site

Create a **Static Site** with these settings:

| Setting | Value |
| --- | --- |
| Root Directory | `frontend` |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

Set `VITE_API_URL` to the backend service URL, for example `https://your-backend.onrender.com`. This value is used at build time. After the frontend deploys, replace the backend's temporary `ALLOWED_ORIGINS` value with the exact frontend origin (no trailing slash), then redeploy the backend.

To verify locally before deploying, run `npm run build` from `frontend`. The backend exposes `GET /health` and FastAPI's `/docs` endpoint.

Run the backend from `backend` with:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

Configure `VITE_API_URL` to the deployed backend URL and `ALLOWED_ORIGINS` to the deployed frontend origin. Add `OPENROUTER_API_KEY` to the backend environment only if live model responses are needed.
