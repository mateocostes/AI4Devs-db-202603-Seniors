# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LTI is a Talent Tracking System — a full-stack app with a React frontend and an Express/TypeScript backend using Prisma ORM against PostgreSQL.

- Backend: `http://localhost:3010`
- Frontend: `http://localhost:3000`

## Setup

### Database

Start the PostgreSQL container (credentials come from `.env`):
```sh
docker-compose up -d
```

Apply migrations from the `backend/` directory:
```sh
cd backend
npx prisma migrate dev
```

### Install dependencies

```sh
cd backend && npm install
cd ../frontend && npm install
```

## Commands

### Backend (`cd backend`)

| Task | Command |
|------|---------|
| Dev server (hot-reload) | `npm run dev` |
| Build | `npm run build` |
| Start (production build) | `npm start` |
| Run all tests | `npm test` |
| Run a single test file | `npx jest path/to/file.test.ts` |
| Regenerate Prisma client | `npx prisma generate` |

### Frontend (`cd frontend`)

| Task | Command |
|------|---------|
| Dev server | `npm start` |
| Build | `npm run build` |

## Architecture

### Backend layering

The backend follows a strict layered architecture:

```
routes/ → presentation/controllers/ → application/services/ → domain/models/
```

- **`routes/`** — Express router wiring only; no business logic.
- **`presentation/controllers/`** — HTTP request/response handling; delegates to services.
- **`application/services/`** — Orchestration logic (e.g., `candidateService.ts`). Calls `validator.ts` before touching the DB.
- **`application/validator.ts`** — All field-level validation (name, email, Spanish phone format, date format, field lengths matching DB constraints).
- **`domain/models/`** — Active Record-style classes (`Candidate`, `Education`, `WorkExperience`, `Resume`). Each model owns its own Prisma `save()` and static `findOne()`. A `PrismaClient` is instantiated directly inside each model file.

**Important quirk:** `candidateService.ts` saves related records (Education, WorkExperience, Resume) individually after saving the parent Candidate, even though `Candidate.save()` also has nested `create` logic. Only the service path is used for new candidates; the model's nested create code is effectively bypassed.

**PrismaClient is injected on the `Request` object** (`req.prisma`) via middleware in `index.ts`, but the domain models create their own separate `PrismaClient` instances and do not use the injected one.

### Database schema

Four models: `Candidate` (central), with one-to-many relations to `Education`, `WorkExperience`, and `Resume`. Email is unique on `Candidate`. Resume stores file path + MIME type; actual files are uploaded via `POST /upload` (handled by `fileUploadService.ts` using multer).

### Frontend

React (Create React App) with plain JS components. Key components:
- `AddCandidateForm.js` — form for submitting new candidates
- `RecruiterDashboard.js` — main view
- `FileUploader.js` — CV upload widget
- `services/candidateService.js` — fetch calls to the backend API

### API

Only one REST route is currently active:

```
POST /candidates   — add a new candidate (body includes educations[], workExperiences[], cv)
POST /upload       — upload a CV file (multipart/form-data)
```

`GET /candidates/:id` is implemented in the controller but **not wired to a route**.

### Phone validation

The validator enforces Spanish mobile/landline format: must start with 6, 7, or 9 and be exactly 9 digits. Test data using other formats will fail validation.
