# YouDummy

A Full Stack Web Development Learning Platform.

## Project Overview
YouDummy is a learning platform for full stack web development. This repository is a monorepo containing a Next.js frontend and a Django backend.

## Architecture

### Frontend
- Framework: Next.js 15 (App Router)
- Library: React 19
- Language: TypeScript
- Styling: Tailwind CSS, shadcn/ui
- Animations: Framer Motion
- State Management: TanStack Query
- Forms: React Hook Form, Zod
- API Client: Axios

### Backend
- Language: Python 3.13
- Framework: Django 5, Django REST Framework
- Authentication: JWT
- Async: Celery, Redis, Django Channels
- Database: PostgreSQL

## Requirements
- Node.js & pnpm
- Python 3.13
- Docker & Docker Compose

## Folder Structure
- `/frontend`: Next.js 15 App
- `/backend`: Django 5 App
- `/docker`: Docker configuration
- `/docs`: Documentation
- `/scripts`: Utility scripts
- `/.github`: GitHub Actions CI/CD workflows

## Installation & Local Setup

### Using Docker (Recommended)
1. Copy `.env.local.example` to `frontend/.env.local`
2. Copy `.env.example` to `backend/.env`
3. Run `docker-compose up --build`

### Manual Setup
**Frontend:**
```bash
cd frontend
pnpm install
pnpm dev
```

**Backend:**
```bash
cd backend
python -m venv .venv
# Activate venv
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Coding Standards
- Use Prettier and ESLint for the frontend.
- Absolute imports are configured using `@/`.
- Backend utilizes standard Django conventions.
