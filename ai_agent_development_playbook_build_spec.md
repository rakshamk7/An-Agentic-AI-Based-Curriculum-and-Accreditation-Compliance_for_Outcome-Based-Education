# AI Agent Development Playbook & Build Specification
**Project:** Agentic AI OBE Curriculum & STAIR Assessment Compliance Framework  
**Purpose:** A hurdle-free, copy-paste-ready engineering specification designed to be fed directly to an AI coding agent (e.g., Cursor, Claude Code, Windsurf, or GitHub Copilot) to scaffold, build, test, and deploy the entire 14-week project across Phases 1, 2, and 3.

---

## 1. Master System Instructions (Pin as `.cursorrules` / `AGENTS.md`)

Save the block below in the root of your repository as `AGENTS.md` or `.cursorrules` so your AI coding agent never drifts from the architecture, security rules, or UI theme.

```text
# Project Rules & Guardrails

## Tech Stack
- Frontend: Next.js 15 (App Router), TypeScript, Tailwind CSS, Shadcn UI, Framer Motion, Recharts (for compliance graphs).
- Backend: FastAPI (Python 3.11+), SQLAlchemy 2.0 (async), Pydantic v2, Alembic migrations.
- Background Workers: Celery + Redis (for PDF parsing, STAIR indexing, and heavy batch jobs).
- AI Orchestration: LangGraph + Hybrid RAG + STAIR (Structure-Aware ToC Retriever).
- LLM Default: Gemini 2.5 Flash / Gemini 3.8 Flash (fast streaming & JSON outputs).
- Storage: PostgreSQL 16 (with pgvector + JSONB), Redis 7, MinIO (S3-compatible).
- Auth & RBAC: JWT (OIDC-compatible) with strict Row-Level Security (RLS) scoped by `branch_id` and `role` (`FACULTY`, `HOD`, `ADMIN`).

## Strict Engineering Rules
1. NEVER parse PDFs synchronously inside a FastAPI route handler. Always save to MinIO, return `202 Accepted` with a `job_id`, and emit progress over WebSockets (`10%`, `35%`, `70%`, `90%`, `100%`).
2. NEVER generate multiple question paper versions sequentially. Always partition STAIR leaf sections first (zero overlap) and execute via `asyncio.gather()` or Celery/LangGraph fan-out.
3. ALWAYS cache parsed `stair_toc` and `paper_scheme` JSONB in Redis + PostgreSQL keyed by `{subject_id}:{file_sha256}`.
4. ALWAYS validate LLM outputs against strict Pydantic schemas before saving or returning.
5. Compliance Target Window: Treat **93%–97% (~95%)** as `AUDIT_READY`—never block submissions waiting for 100%.
6. UI Theme: Lively educational workspace—Primary Indigo (`#4F46E5`), Approved Teal (`#0D9488`), AI/Bloom's Amber (`#F59E0B`), warm off-white canvas (`#F8FAFC` / `#FFFDF9`), rounded-2xl cards, and dark mode support.
7. Every upload, AI edit, critique, and approval MUST write an immutable record to `audit_logs`.
```

---

## 2. Monorepo Directory Structure

Have your AI agent scaffold this exact folder structure first:

```text
obe-stair-platform/
├── AGENTS.md                        # System rules for AI coding agents
├── docker-compose.yml               # Postgres(pgvector), Redis, MinIO, API, Worker, Web
├── .env.example                     # Shared environment template
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI entry + WebSocket routes
│   │   ├── core/
│   │   │   ├── config.py            # Pydantic settings
│   │   │   ├── security.py          # JWT auth + RBAC dependencies
│   │   │   └── db.py                # Async SQLAlchemy + Redis client
│   │   ├── models/                  # SQLAlchemy models (users, branches, subjects, resources, question_papers, curricula, critiques, audit_logs)
│   │   ├── schemas/                 # Strict Pydantic request/response & LLM JSON schemas
│   │   ├── api/
│   │   │   ├── auth.py              # Login, refresh, /me
│   │   │   ├── admin.py             # Branches, Faculty/HOD CRUD, CSV import, STAIR rebuild
│   │   │   ├── resources.py         # Non-blocking PDF upload (202) + live job status
│   │   │   ├── assessments.py       # Parallel multi-version generator, diff summary, AI revision
│   │   │   ├── curriculum.py        # AI curriculum generator, compliance check (~95%), AI resolver
│   │   │   ├── reviews.py           # HOD approval queue, critiques, alerts
│   │   │   └── exports.py           # PDF/DOCX question papers, compliance reports, SAR packages
│   │   ├── agents/
│   │   │   ├── stair_indexer.py     # Docling/PyMuPDF ToC hierarchy extractor + pgvector embedder
│   │   │   ├── assessment_graph.py  # Fan-out/fan-in multi-version generator + STAIR-AIG check
│   │   │   ├── curriculum_graph.py  # 7-agent NBA/NAAC compliance & mismatch resolver graph
│   │   │   └── cache_service.py     # Redis + Postgres JSONB cache helpers
│   │   └── workers/
│   │       └── tasks.py             # Celery background tasks + WebSocket progress emitter
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── app/
    │   │   ├── layout.tsx           # Educational theme + WebSocket Notification Provider
    │   │   ├── dashboard/           # Role-specific home (Faculty / HOD / Admin)
    │   │   ├── assessments/         # Marks-split builder, live progress bar, version diff drawer
    │   │   ├── curriculum/          # AI generator, compliance charts, ~95% meter, AI resolver
    │   │   ├── reviews/             # HOD critique inbox & inline comments
    │   │   ├── archive/             # Filter by Subject / Semester / Year / Version / Date
    │   │   └── admin/               # Branches, Faculty/HOD directory, backup & index status
    │   ├── components/              # Reusable UI cards, Bloom's pills, Diff viewer, Progress toast
    │   └── lib/                     # Typed API client + WebSocket hook
    └── package.json
```

---

## 3. Environment Template (`.env.example`)

```env
# Database & Cache
DATABASE_URL=postgresql+asyncpg://obe_user:obe_pass@postgres:5432/obe_db
REDIS_URL=redis://redis:6379/0

# Object Storage (MinIO / S3)
S3_ENDPOINT=http://minio:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin123
S3_BUCKET=obe-stair-files

# Auth
JWT_SECRET=change-me-to-a-long-random-secret
JWT_ALGORITHM=HS256

# AI Models
GEMINI_API_KEY=your-api-key-here
LLM_FAST_MODEL=gemini-2.5-flash
EMBEDDING_MODEL=text-embedding-004

# Compliance Thresholds
COMPLIANCE_TARGET_MIN=93
COMPLIANCE_TARGET_MAX=97
```

---

## 4. Phase-by-Phase Execution Prompts (Copy-Paste to Your AI Agent)

Run these prompts **one at a time**. Do not proceed to the next prompt until the verification check passes.

### Prompt 0 — Infrastructure & Auth Foundation (Phase 1, Weeks 1–2)
> **Prompt:** "Read `AGENTS.md`. Scaffold `docker-compose.yml` (PostgreSQL 16 with `pgvector`, Redis 7, MinIO, FastAPI backend, Celery worker, Next.js 15 frontend), `.env.example`, and the async SQLAlchemy models + Alembic migration for `branches`, `users`, `subjects`, `resources`, `question_papers`, `curricula_and_reports`, `critiques_and_alerts`, and `audit_logs`. Implement JWT auth with RBAC middleware (`FACULTY`, `HOD`, `ADMIN`) and the Admin Master Control endpoints (`/api/admin/branches`, `/api/admin/users`, bulk CSV upload). Also scaffold the Next.js 15 educational theme shell using Indigo `#4F46E5`, Teal `#0D9488`, and Amber `#F59E0B` with dark mode."
* **Verification Gate:** `docker compose up -d` starts cleanly; Admin can create a branch, create a Faculty and HOD user, and log in via JWT.

### Prompt 1 — Decoupled Ingestion, STAIR ToC Indexer & Caching (Phase 1, Weeks 3–4)
> **Prompt:** "Implement `backend/app/agents/stair_indexer.py`, `cache_service.py`, and `workers/tasks.py`. Build `POST /api/resources/upload` so it streams PDFs to MinIO, computes SHA-256, returns `202 Accepted` with a `job_id`, and dispatches a Celery task. The task must parse the Table of Contents/heading hierarchy into `stair_toc_json` (cached in Redis + Postgres under `stair_toc:{subject_id}:{hash}`), extract past-paper exam patterns into `paper_scheme:{subject_id}:{hash}`, store `pgvector` embeddings, and emit WebSocket progress updates (`10%`, `35%`, `70%`, `90%`, `100%`). Build the non-blocking animated upload progress bar toast in Next.js."
* **Verification Gate:** Uploading a 50-page PDF returns `202` in < 300ms, the UI stays responsive with a live progress bar, and re-querying the same subject hits Redis in < 50ms.

### Prompt 2 — Parallel Multi-Version Assessment Generator (Phase 1, Weeks 5–6)
> **Prompt:** "Build `backend/app/agents/assessment_graph.py` and `/api/assessments/generate`. Accept `subject_id`, `assessment_type`, `total_marks`, `marks_split` (e.g., Part A 5x2, Part B 4x10), and `num_versions`. Partition STAIR leaf sections into non-overlapping subsets (one per version), run concurrent drafting + STAIR-AIG quality/Bloom's checks using `asyncio.gather()`, and run a fan-in aggregator to generate a Version Difference Summary (unit focus, Bloom's mix, style shift, 0% overlap). Build the Next.js Interactive Marks-Split Builder and side-by-side Version Comparison Drawer with color-coded Bloom's pills."
* **Verification Gate:** Generating 3 unique versions returns all 3 papers + Difference Summary in ~15–30 seconds with zero duplicate questions across sets.

### Prompt 3 — HOD Critique Loop, Alerts & AI Revision (Phase 1, Weeks 6)
> **Prompt:** "Implement `/api/reviews` and WebSocket notifications. Faculty can submit any generated version to their branch HOD. HODs see submitted papers, add inline critiques or click Approve/Request Revision. Every action triggers a real-time WebSocket alert to the target user. When critiques are returned, implement `POST /api/assessments/{paper_id}/ai-revise` which reads the critique + STAIR resources, rewrites ONLY the flagged questions, increments `version_label` (e.g., `v2.0 -> v2.1`), and shows a diff. On approval, emit a confirmation message naming the exact selected version and lock the record read-only."
* **Verification Gate:** End-to-end test: Faculty submits `v2.0` → HOD critiques Q3b → Faculty receives live alert → clicks **Update with AI** → `v2.1` created → HOD approves → exact approved version message appears.

### Prompt 4 — AI Curriculum Generator & ~95% Compliance Checker (Phase 2, Weeks 7–8)
> **Prompt:** "Build `backend/app/agents/curriculum_graph.py` and `/api/curriculum/*` implementing the 7-agent loop (Orchestrator, Parsing, Accreditation Retrieval, Gap Analysis, Critique & Refinement, Recommendation, Verification). Support two modes: (1) upload an existing syllabus PDF for compliance checking, and (2) generate a complete OBE syllabus from scratch (subject code, semester, credits, domain) with an auto-generated compliance report. Implement the **~95% Target Window** (93%–97% = `AUDIT_READY`). Store every report with `subject_id`, `semester`, `academic_year`, `version`, and timestamp."
* **Verification Gate:** Both uploaded and AI-generated syllabi return structured JSON with overall compliance %, clause-cited mismatches, and `AUDIT_READY` status when ≥ 93%.

### Prompt 5 — Graphical Stats UI, AI Mismatch Resolver & Archive (Phase 2, Weeks 9–11)
> **Prompt:** "Build the Next.js Curriculum Compliance Dashboard using Recharts (compliance gauge showing the ~95% target zone, CO–PO coverage bar chart, Bloom's Taxonomy pie chart) plus a prioritized mismatch list. Add a one-click **AI Mismatch Resolver** (`POST /api/curriculum/{id}/resolve`) that rewrites flagged sections based on the compliance report and auto-regenerates the compliance score. Build the timestamped Archive Explorer filterable by Subject, Semester, Academic Year, and Version, with PDF/DOCX downloads for both rectified documents and compliance reports."
* **Verification Gate:** Clicking Resolve updates the syllabus, bumps the compliance score into the ~95% window, and downloads clean PDF/DOCX files.

### Prompt 6 — Security Audit, SAR Export & Production Rollout (Phase 3, Weeks 12–14)
> **Prompt:** "Add automated integration tests verifying PostgreSQL RLS / RBAC isolation (Faculty cannot read other branches or unapproved papers; HOD cannot edit Admin settings). Build `/api/exports/sar` to bundle approved syllabi, CO–PO matrices, question paper blueprints, and compliance reports into a downloadable Self-Assessment Report (SAR) ZIP/PDF. Add a scheduled PostgreSQL + MinIO backup script and an Admin System Health page showing Redis cache hit rates, Celery queue depth, and immutable `audit_logs`."
* **Verification Gate:** All RBAC isolation tests pass (`403 Forbidden` on cross-branch access), SAR export downloads cleanly, and backup script succeeds.

---

## 5. Common Hurdles & How to Prevent Them

| Hurdle | Prevention Built Into This Spec |
| :--- | :--- |
| **AI agent breaks JSON formatting during generation** | Force Pydantic v2 structured outputs (`response_schema`) on every Gemini Flash call with 1 automatic retry. |
| **Duplicate questions across `v1`, `v2`, `v3`** | Partition STAIR leaf sections *before* `asyncio.gather()` fan-out rather than asking one prompt for all versions. |
| **Slow UI / timed-out PDF uploads** | Always return `202 Accepted` + Celery background worker + WebSocket progress bar. |
| **Agent mixes up Faculty vs. HOD permissions** | Centralize RBAC dependencies in `backend/app/core/security.py` and test every endpoint with `403` assertions. |
| **Stuck trying to hit 100% compliance** | Hard-code `COMPLIANCE_TARGET_MIN=93` and `COMPLIANCE_TARGET_MAX=97` (~95% window) as `AUDIT_READY`. |
| **Agent rewrites unrelated files** | Feed **one prompt at a time** above and commit to Git after every passed Verification Gate. |