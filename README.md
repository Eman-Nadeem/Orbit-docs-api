# Orbit Docs AI API — Module 8 Submission

**Project:** Production-Style AI Backend API

A versioned FastAPI backend built from the supplied Module 8 Orbit Docs starter. It supports document-grounded Q&A, SQLite persistence, API-key/JWT authentication, role-based access, request throttling, secure text uploads, provider timeout/retry handling, background reports, idempotency, standardized errors and automated tests.

## 1. Requirements

- Python 3.11+
- pip
- Internet only for installing Python dependencies or configuring a hosted AI provider. The default mock provider runs offline.

## 2. Install and run (Windows PowerShell / CMD)

```bash
# 1) Extract this ZIP and open its folder
python -m venv .venv
# PowerShell:
.venv\Scripts\Activate.ps1
# CMD:
.venv\Scripts\activate.bat

python -m pip install --upgrade pip
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env` and set a unique random `JWT_SECRET` (32+ characters). Never commit `.env`.

```bash
uvicorn aiapi.main:app --reload
```

Open interactive Swagger UI at **http://127.0.0.1:8000/docs** and ReDoc at **http://127.0.0.1:8000/redoc**.

## 3. Demo credentials

These credentials are for local assessment only and are deliberately non-production examples. Use the `X-API-Key` header to call `POST /v1/auth/token`, then use the returned token as `Authorization: Bearer <token>`.

| Account | API key | Role |
|---|---|---|
| demo-reader | demo-key-123 | reader |
| demo-editor | demo-key-456 | editor |
| demo-admin | demo-key-789 | admin |

Reader: ask questions/read allowed records. Editor: reader permissions plus document uploads and report creation. Admin: all permissions including deleting questions and cleaning completed jobs.

## 4. API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Liveness check |
| GET | `/ready` | Database readiness check |
| POST | `/v1/auth/token` | Exchange API key for JWT |
| POST / GET | `/v1/questions` | Ask a question / list caller history |
| GET / DELETE | `/v1/questions/{id}` | Read one / admin delete |
| POST / GET | `/v1/documents` | Upload `.md`/`.txt` / list documents |
| POST | `/v1/reports` | Start background report (`Idempotency-Key` supported) |
| GET | `/v1/jobs/{id}` | Poll job status |
| POST | `/v1/admin/cleanup` | Admin cleanup of completed/failed jobs |
| POST | `/v1/ask/stream` | Server-sent event answer stream |

Swagger's `/docs` page is generated from the route definitions and Pydantic schemas.

## 5. Security and reliability notes

- API keys are compared using `hmac.compare_digest`; JWTs are signed with HS256 and expire.
- All protected routes enforce role checks; rate limiting uses a per-process sliding window and returns HTTP 429.
- Uploads allow only UTF-8 `.md` and `.txt`, enforce a byte limit, discard client path components and save with a random server-generated name.
- Provider calls run in a worker thread with a configured timeout and bounded retries. Provider failures return safe 502/504 errors without exposing exception details.
- Report jobs persist in SQLite. An idempotency key returns the original job for the same caller/topic and rejects conflicting reuse with HTTP 409.
- Request IDs are returned in `X-Request-ID` and standardized error payloads. Unexpected exceptions are logged server-side and masked from clients.
- The default `mock` provider is free/offline and answers from retrieved passages. The optional Azure OpenAI adapter is configured only through environment variables.

**Production deployment considerations:** replace demo API keys with a managed identity/secret store; use a strong secret; use HTTPS; move rate limiting to Redis for multi-worker deployments; use a durable queue (e.g. Celery/RQ) for jobs; add database migrations, malware scanning and object storage for uploads; configure CORS narrowly; and add monitoring/retention policies. The included in-memory limiter and FastAPI background tasks are suitable for this assignment/demo, not horizontally scaled production workloads.

## 6. Tests

Run the original starter tests without editing them:

```bash
python -m pytest -q
```

The supplied `tests/test_api.py` covers successful requests, validation, request IDs, health/readiness, API keys, JWT expiry/invalid tokens, roles, private history, upload validation/searchability, body size, rate limiting, provider timeout/crash, report completion, idempotency and safe job errors.

For a concise smoke test, start Uvicorn in one terminal and run in another:

```bash
python smoke_test.py
```

**Test execution note for this generated archive:** the build environment used to assemble this ZIP did not have SQLModel installed and outbound package installation was unavailable. Therefore a passing test result is not claimed here. Install `requirements.txt` in your local virtual environment and run the command above; save the real terminal output in `screenshots/pytest-results.png` before submission.

## 7. Project structure

```text
EmanNadeem_TRN-2026-000844/
├── aiapi/                 # FastAPI application, routers, services, models
├── data/docs/             # Sample policy/FAQ source documents
├── data/uploads/          # Runtime upload storage (empty in clean checkout)
├── tests/test_api.py      # Original starter tests (unchanged)
├── screenshots/           # Swagger reference preview + test screenshot instructions
├── .env.example           # Safe configuration template; no real secrets
├── Dockerfile
├── requirements.txt
├── smoke_test.py
└── README.md
```