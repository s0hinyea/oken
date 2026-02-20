# Oken: AI Lab for Builders — Core Values & Project Bible

> This document is the single source of truth for project decisions, constraints,
> and conventions. Read this before writing any code. Update it when decisions change.

---

## 1. Mission

Teach CS students and beginners **how LLM systems actually work** through instant,
visual, interactive demos. Prioritize clarity and fast demo-ability over enterprise
features.

## 2. Audience

- CS students and beginners learning Generative AI.
- Assume they can read code but have never built an LLM app.
- Every UI interaction should produce a visible, understandable result in < 3 seconds.

## 3. V1 Scope — Exactly 4 Modules

| # | Tab              | Purpose                                                                 |
|---|------------------|-------------------------------------------------------------------------|
| 1 | **Token Lab**        | Paste text → token count, cost estimate, context-window %, truncation warning |
| 2 | **Embedding Explorer** | Add 3–10 docs → chunk → embed → query → top-k chunks with similarity scores |
| 3 | **Agent Debugger**   | Minimal ReAct agent with 2 tools (search_docs, calculator). Step-by-step trace. Max 5 steps. |
| 4 | **Eval Runner**      | 5 questions × 3 prompt variants → pass rate, format adherence, hallucination flags, cost, latency |

**Nothing else ships in V1.** No settings page, no admin panel, no extra tabs.

## 4. Hard Constraints

- **NO PDF/OCR** — text-only input in V1.
- **NO multi-user collaboration** — single-user experience per session.
- **NO fancy dashboards** — clean, simple, beginner-readable UI.
- **All activity logged as "runs"** in Supabase (inputs, params, outputs, usage, latency, errors) for replay.
- **Max 5 agent steps** — hard cap to keep demos fast and prevent runaway loops.
- **3–10 documents** for Embedding Explorer — enforced in both frontend and backend.
- **5 eval items × 3 prompt variants** — fixed grid for V1.

## 5. Tech Stack (Fixed)

| Layer        | Technology                                  | Notes                              |
|--------------|---------------------------------------------|------------------------------------|
| Frontend     | React + TypeScript + Vite                   | Chosen over Next.js: simpler for a single-page demo app, no SSR needed |
| Styling      | Tailwind CSS                                | Utility-first, fast to prototype   |
| Backend      | Python FastAPI                              | Async, type-hinted, beginner-friendly |
| Database     | Supabase (Postgres + pgvector)              | Managed, free tier friendly        |
| Auth         | Supabase Auth (JWT)                         | Backend verifies JWT from Bearer token |
| Embeddings   | OpenAI `text-embedding-3-small` (1536 dims) | Single provider for V1            |
| LLM          | OpenAI chat models (gpt-4o-mini default)    | Minimal provider abstraction       |
| Tokenizer    | `tiktoken` (Python)                         | Local, no API call needed          |

### Why these choices?

- **Vite over Next.js**: This is a client-side interactive tool, not a content site. No SSR/SSG benefit. Vite is simpler to reason about.
- **FastAPI over Express**: Python is the lingua franca of AI/ML. Students are more likely to extend the backend in Python.
- **Supabase over raw Postgres**: Zero-config auth, built-in pgvector, free tier, dashboard for debugging.
- **tiktoken locally**: Token counting must be instant — no round-trip to OpenAI for this.

## 6. Architecture Principles

1. **Simplicity over abstraction.** If a beginner can't read the code in 30 seconds, it's too clever.
2. **Explicit over implicit.** Type hints everywhere. No magic. Name things clearly.
3. **Log everything.** Every endpoint writes a `run` record. Inputs, outputs, latency, errors, token usage.
4. **Fail visibly.** Errors show in the UI with helpful messages, not silent failures.
5. **One way to do things.** Don't offer config knobs unless the module requires it.
6. **Comments explain WHY, not WHAT.** The code should be readable on its own.

## 7. Data Model Summary

```
projects          — workspace container (one per user for V1)
├── runs          — every API call is logged as a run (type: tokenize|embed|retrieve|agent|eval)
├── documents     — raw text documents uploaded by the user
│   └── chunks    — text chunks with embeddings (vector column)
├── eval_sets     — named sets of evaluation questions
│   └── eval_items    — individual question + expected answer
│       └── eval_results  — results per (eval_item × prompt_variant)
```

All tables have `user_id` for RLS. All tables have `created_at` timestamps.

## 8. API Design Principles

- RESTful, predictable URLs: `/api/v1/{module}/{action}`
- Every response includes: `data`, `error`, `meta` (with `latency_ms`, `token_usage` where applicable)
- Request bodies use JSON; no form-data in V1.
- Auth: Bearer token in `Authorization` header, verified against Supabase JWT.
- Errors return proper HTTP status codes with structured error body.

## 9. Frontend Conventions

- **4 routes** mapping to 4 tabs: `/token-lab`, `/embedding-explorer`, `/agent-debugger`, `/eval-runner`
- Component naming: `PascalCase` for components, `camelCase` for utilities.
- State management: React `useState`/`useReducer` + context. No Redux — app is small.
- API calls: thin `fetch` wrapper with typed request/response. No heavy HTTP libraries.
- Each tab is self-contained: own folder with components, hooks, types.

## 10. Backend Conventions

- One router file per module: `token_lab.py`, `embedding.py`, `agent.py`, `eval.py`
- Shared: `auth.py` (JWT verify), `db.py` (Supabase client), `logging.py` (run logger), `config.py` (env vars)
- All endpoints are `async`.
- Pydantic models for all request/response schemas.
- Environment variables via `.env` file, loaded with `pydantic-settings`.

## 11. Security Basics

- All API endpoints require a valid Supabase JWT (except `/health`).
- Row-Level Security (RLS) enabled on all Supabase tables.
- API keys (OpenAI, Supabase) live in `.env`, never committed.
- `.env.example` provided with placeholder values.

## 12. What We're NOT Building (V1 Anti-Scope)

- Multi-model comparison (only OpenAI in V1)
- PDF/image/OCR ingestion
- Streaming responses (nice-to-have for V2)
- User profile/settings page
- Export/download features
- Rate limiting / billing
- Admin dashboard
- Deployment/CI pipeline (manual deploy is fine for V1)
- WebSocket connections
- File uploads (text is pasted, not uploaded)

## 13. Definition of Done (per feature)

- [ ] Backend endpoint works with correct request/response contract
- [ ] Run is logged to Supabase with all fields populated
- [ ] Frontend tab calls the endpoint and displays results clearly
- [ ] Error states are handled and shown to the user
- [ ] Types/interfaces match between frontend and backend
- [ ] Code is readable by a beginner (no unexplained complexity)

## 14. Implementation Plan (PR-sized steps)

Each step is 30–90 minutes of focused work.

### Step 1: Repo Scaffolding + Environment + Health Check
- Initialize monorepo structure (frontend + backend folders)
- Backend: FastAPI app, config, Supabase connection, `/health` endpoint
- Frontend: Vite + React + TypeScript + Tailwind, 4-tab shell with router
- `.env.example` files for both
- Verify frontend ↔ backend connectivity

### Step 2: Supabase Schema + Auth
- SQL migration: all V1 tables with pgvector, indexes, RLS policies
- Backend: JWT verification middleware
- Frontend: Supabase Auth (email/password sign-in), auth context
- Protected routes

### Step 3: Token Lab (Full Feature)
- Backend: `/api/v1/tokenize` endpoint with tiktoken + cost table
- Frontend: Token Lab tab with text input, live token count, cost display, context window gauge
- Run logging

### Step 4: Document Ingest + Chunking
- Backend: create document, chunk text (simple fixed-size splitter), compute embeddings, store chunks
- Frontend: Embedding Explorer — document input panel (add/remove docs)
- Run logging

### Step 5: Embedding Search + Visualization
- Backend: query embedding, pgvector similarity search, top-k retrieval
- Frontend: query input, results display with similarity scores
- Run logging

### Step 6: Agent Debugger
- Backend: ReAct loop with search_docs + calculator tools, max 5 steps, step-by-step logging
- Frontend: Agent Debugger tab with step timeline visualization
- Run logging

### Step 7: Eval Runner
- Backend: eval set CRUD, run evaluations (5 items × 3 prompts), rubric checks
- Frontend: Eval Runner tab with grid display of results
- Run logging

### Step 8: Polish + Integration Testing
- Error handling sweep across all endpoints
- UI polish, loading states, empty states
- End-to-end testing of all 4 tabs
- README with setup instructions

---

*Last updated: 2026-02-20*
*Maintainer: Oken dev team*
