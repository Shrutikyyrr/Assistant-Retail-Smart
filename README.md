# Smart Retail Assistant

A starter implementation of a Smart Retail Assistant platform that integrates backend APIs, demand forecasting, document search, and a multi-agent service.

## Project structure

- `backend/` — FastAPI backend, API routes, services, and tests.
- `ml/` — Machine learning pipeline, model training, evaluation, and persistence.
- `agents/` — Agent orchestration, RAG search service, and prompt templates.
- `infra/` — Docker and infrastructure support.
- `.github/workflows/` — GitHub Actions CI pipeline.
- `docs/` — Architecture, deployment, and reflection documentation.

## Quick start

1. Create a Python environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

2. Run the API locally:

```bash
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

3. Run tests:

```bash
cd backend
pytest app/tests
```

## Azure Web App CI/CD

This project is configured for automatic GitHub Actions deployment to Azure App Service from `.github/workflows/azure-webapp.yml`. It does not use Docker. Every push to the `main` branch triggers the workflow and deploys the `backend/` folder.

### 1. Fix Git scope before pushing

The current machine has a Git repository at `/Users/shrutimishra`, which makes Git try to track personal folders outside this project. Create or use a repository inside this project folder before pushing:

```bash
cd "/Users/shrutimishra/Documents/Assistant Smart Retail"
git init
git add .
git commit -m "Configure Azure Web App CI/CD"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-repo>.git
git push -u origin main
```

If `git init` says the repo already exists somewhere above this folder, move/remove that parent repo only if you intentionally created it. Do not push from `/Users/shrutimishra`.

### 2. Create the Azure Web App

Create a Linux Azure App Service for Python 3.12. In the Azure Portal, set the startup command to:

```bash
bash startup.sh
```

Also add these App Service application settings using the values from your local `backend/.env`:

```text
MONGO_URI
MONGO_DB
GROQ_API_KEY
AZURE_OPENAI_ENDPOINT
AZURE_OPENAI_API_KEY
AZURE_OPENAI_DEPLOYMENT
AZURE_SEARCH_ENDPOINT
AZURE_SEARCH_INDEX
AZURE_SEARCH_KEY
TEXT_ANALYTICS_ENDPOINT
TEXT_ANALYTICS_KEY
AZURE_STORAGE_CONNECTION_STRING
AZURE_BLOB_CONTAINER
SCM_DO_BUILD_DURING_DEPLOYMENT=true
```

### 3. Configure GitHub

In your GitHub repository, add this repository variable:

```text
AZURE_WEBAPP_NAME=<your Azure Web App name>
```

Add this repository secret:

```text
AZURE_WEBAPP_PUBLISH_PROFILE=<downloaded publish profile XML from Azure Web App>
```

If you want the workflow to run the current API tests, add repository variable `RUN_TESTS=true` and add all runtime environment values above as GitHub Actions secrets too. The tests call live cloud-backed routes, so they need real service credentials.

### 4. Deploy

Push to the `main` branch or run the workflow manually from the GitHub Actions tab. GitHub Actions will install dependencies from `backend/requirements.txt` and deploy the `backend/` folder to Azure Web App.

## Notes

- The backend includes endpoints for ingestion, prediction, search, and agent orchestration.
- `ml/` includes starter model code and training / evaluation scripts.
- `agents/` contains a placeholder RAG search service and agent manager for multi-agent orchestration.
- `backend/startup.sh` starts the FastAPI app with Gunicorn and Uvicorn workers for App Service.
