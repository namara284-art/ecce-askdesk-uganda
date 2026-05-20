# ECCE AskDesk Uganda — Deploy-Ready Build

This build is prepared for online deployment as a single FastAPI web service.

What changed for deployment:
- The backend now serves the frontend at `/`.
- The frontend automatically uses the deployed site URL as the API base.
- A Render configuration file is included: `render.yaml`.
- A health check endpoint is available at `/api/status`.
- Python runtime is pinned in `runtime.txt`.

## Local test

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

Then open:

```text
http://127.0.0.1:8000
```

Use that address instead of opening `frontend/index.html` directly for the deployment-ready version.

## Deploy

Follow `DEPLOY_TO_RENDER_STEP_BY_STEP.md`.
