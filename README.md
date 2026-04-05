# CloudGuardian AI 🛡️

> AI-powered AWS cloud cost optimization platform — detect waste, simulate savings, generate Terraform fixes.

[![CI/CD](https://github.com/your-org/cloudguardian-ai/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/your-org/cloudguardian-ai/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Features

- 🔍 **AI Cost Analysis** — Detect idle/oversized EC2, RDS, storage, and networking waste
- 💰 **Savings Projections** — Simulate immediate, 30-day, 90-day, and annual savings
- 🏗️ **Terraform Generator** — Auto-generate production-ready HCL remediation plans
- 🤖 **AI Assistant** — Natural-language cloud cost engineer powered by Claude/GPT-4
- 🔐 **Secure AWS Connections** — AES-256 encrypted credential storage with JWT auth
- 📊 **Rich Dashboard** — Recharts-powered cost trends, breakdowns, and recommendations
- 📁 **CSV Upload** — Import AWS Cost & Usage Reports for offline analysis

## Architecture

```
cloudguardian/
├── backend/          # Python FastAPI + SQLAlchemy + PostgreSQL
│   ├── app/
│   │   ├── ai/       # Optimization engine, Terraform generator, AI assistant
│   │   ├── core/     # JWT auth, encryption, logging
│   │   ├── models/   # SQLAlchemy ORM models
│   │   ├── routers/  # FastAPI route handlers
│   │   └── schemas/  # Pydantic request/response schemas
│   └── tests/        # pytest async test suite
├── frontend/         # Next.js 14 + TypeScript + Tailwind + Recharts
│   └── src/
│       ├── app/      # Next.js App Router pages
│       ├── components/ # Reusable UI components
│       ├── hooks/    # React Query data fetching hooks
│       └── lib/      # API client, auth store, utilities
├── nginx/            # Reverse proxy configuration
├── docker/           # Docker support files
└── .github/          # CI/CD workflows
```

## Quick Start

### Docker Compose (recommended)

```bash
git clone https://github.com/your-org/cloudguardian-ai
cd cloudguardian-ai

# Start all services
docker-compose up -d

# Access:
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000
# API Docs: http://localhost:8000/api/docs
```

### Local Development

**Backend:**
```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # configure DATABASE_URL, etc.
uvicorn app.main:app --reload
```

**Frontend:**
```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

### Running Tests

```bash
cd backend

# Install test deps
pip install aiosqlite pytest-anyio

# Run all tests
pytest tests/ -v

# With coverage
pytest tests/ -v --cov=app --cov-report=html
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | Login, get JWT tokens |
| GET | `/api/v1/accounts` | List AWS accounts |
| POST | `/api/v1/accounts` | Connect AWS account |
| POST | `/api/v1/analysis` | Start cost analysis |
| GET | `/api/v1/analysis/{id}` | Get analysis results |
| GET | `/api/v1/dashboard/summary` | Dashboard aggregates |
| POST | `/api/v1/terraform/generate` | Generate Terraform plans |
| POST | `/api/v1/assistant/chat` | AI assistant chat |
| POST | `/api/v1/upload/billing-csv` | Upload billing file |

Full API docs at `/api/docs` (development mode).

## Environment Variables

### Backend
```env
DATABASE_URL=postgresql+asyncpg://...
JWT_SECRET_KEY=your-64-char-secret
ENCRYPTION_KEY=your-fernet-key
ANTHROPIC_API_KEY=sk-ant-...   # optional, enables real AI
```

### Frontend
```env
NEXT_PUBLIC_API_URL=https://your-api.com
```

## Deployment

**Frontend → Vercel:**
```bash
cd frontend
vercel --prod
```

**Backend → Any cloud:**
```bash
docker build -t cloudguardian-backend ./backend
docker push your-registry/cloudguardian-backend:latest
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| State Management | Zustand, TanStack Query |
| Charts | Recharts |
| Backend | Python 3.11, FastAPI, Pydantic v2 |
| Database | PostgreSQL 16, SQLAlchemy 2.0 (async) |
| Cache | Redis 7 |
| AI | Anthropic Claude / OpenAI GPT-4 |
| Auth | JWT (python-jose), bcrypt |
| Encryption | Fernet (cryptography) |
| Infrastructure | Docker, Nginx, GitHub Actions |
| Deployment | Vercel (frontend), Docker (backend) |

## License

MIT © CloudGuardian AI
