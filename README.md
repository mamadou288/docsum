# DocuSum

DocuSum is a document summarization platform. This repository contains the monorepo foundation with a Django backend and Nuxt 3 frontend, ready for feature development.

## Tech Stack

| Layer         | Technology                          |
| ------------- | ----------------------------------- |
| Backend       | Django 5 + Django REST Framework    |
| Frontend      | Nuxt 3 (Vue 3)                     |
| Database      | PostgreSQL 16                       |
| Cache / Queue | Redis 7                             |
| Task Queue    | Celery + Celery Beat                |
| Auth (JWT)    | djangorestframework-simplejwt       |
| Containers    | Docker + Docker Compose             |

## Project Structure

```
docsum/
├── apps/
│   ├── backend/          # Django API server
│   │   ├── config/       # Django project configuration
│   │   ├── manage.py
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   └── frontend/         # Nuxt 3 client
│       ├── pages/
│       ├── layouts/
│       ├── nuxt.config.ts
│       ├── package.json
│       └── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- (Optional) Python 3.12+ and Node.js 20+ for local development outside Docker

### 1. Clone and configure

```bash
git clone <repo-url> docsum
cd docsum
cp .env.example .env
```

Edit `.env` with your own values if needed (defaults work for local Docker development).

### 2. Run with Docker Compose

```bash
docker compose up --build
```

This starts all services:

| Service    | URL / Port           |
| ---------- | -------------------- |
| Backend    | http://localhost:8000 |
| Frontend   | http://localhost:3000 |
| PostgreSQL | localhost:5432        |
| Redis      | localhost:6379        |

### 3. Verify

- **Health check:** `curl http://localhost:8000/api/health/` → `{"status": "ok"}`
- **Frontend:** Open http://localhost:3000 in a browser

### Local Development (without Docker)

**Backend:**

```bash
cd apps/backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**Frontend:**

```bash
cd apps/frontend
npm install
npm run dev
```

## What Is Initialized

- Django project with DRF, JWT auth config, CORS, Celery/Redis configuration
- Health check endpoint at `/api/health/`
- Nuxt 3 app with default layout, homepage, and API base URL config
- Docker setup for all services (backend, frontend, db, redis, worker, beat)
- Environment variable management via `django-environ`

## What Is NOT Implemented Yet

The following are intentionally deferred for future development:

- User authentication / registration flows
- Document upload and management
- AI-powered summarization (OpenAI integration)
- Chat functionality
- Billing and payments (Stripe integration)
- Business-specific Django apps
- Production deployment configuration
- CI/CD pipelines
