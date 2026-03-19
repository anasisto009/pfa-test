# 🛡️ Gunners Guard

> **Cybersecurity SaaS Platform** — Vulnerability scanning · Threat intelligence · AI-powered chatbot · ML anomaly detection · Compliance auditing

![Build](https://img.shields.io/github/actions/workflow/status/anasisto009/PFA-PROJECT-2026-/ci.yml?branch=develop&label=CI)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.11+-green.svg)
![Node](https://img.shields.io/badge/node-20+-brightgreen.svg)
![Status](https://img.shields.io/badge/status-in--development-orange)

---

## What is Gunners Guard?

Gunners Guard is a full-stack cybersecurity SaaS platform built as a **PFA (Projet de Fin d'Année)** at **ESISA, Fès** for the 2025–2026 academic year. It gives organizations a unified security suite combining automated vulnerability scanning (Nmap, OWASP ZAP, Nikto), real-time threat monitoring, ML-based anomaly detection and risk scoring, an AI-powered cybersecurity chatbot built on free open-source LLMs, OWASP Top 10 + ISO 27001 compliance checks, automated PDF audit reports, and team collaboration — all behind a clean multi-tenant dashboard.

Built over **6 weeks** by a team of three fifth-year engineering students, targeting small-to-medium businesses, development teams, and security students who need professional-grade security tooling without enterprise costs.

---

## Team & Ownership

| Member | Role | Owns |
|--------|------|------|
| **Anas** | Full-Stack Lead + AI/ML Lead | Backend (FastAPI Clean Architecture), Frontend (React + Vite), Database schema, Redis, AI chatbot, LLM/RAG integration, ML models |
| **Aymane** | Architecture & DevOps Lead | Project architecture, GitHub repository, branch strategy, PR reviews, CI/CD pipeline |
| **Zakaria** | Data & Deployment Lead | Data pipelines, CVE/threat intel datasets, data analysis, ML training data, deployment |

---

## Tech Stack

### Frontend (Anas)
| Tool | Purpose |
|------|---------|
| React 18 + Vite 5 | SPA framework, fast HMR |
| Tailwind CSS 3 | Utility-first styling |
| Framer Motion | Animations and page transitions |
| Recharts | ML analytics charts, vulnerability trends, risk scores |
| React Query v5 | Server state caching |
| Zustand | Client UI state |
| React Hook Form + Zod | Form management and validation |
| Axios | HTTP client with interceptors |
| Socket.io-client | Real-time WebSocket (scan progress, live alerts) |

### Backend (Anas — Clean Architecture)
| Tool | Purpose |
|------|---------|
| FastAPI (Python 3.11+) | Async REST API, auto Swagger/ReDoc |
| SQLAlchemy 2.x (async) | ORM — maps entities to PostgreSQL tables |
| Alembic | Database migrations |
| Pydantic v2 | DTO validation and serialization |
| Celery + Redis | Background task queue |
| PostgreSQL 15 | Primary relational database |
| Redis 7 | Celery broker + cache + WebSocket pub/sub |
| JWT (httpOnly cookies) | Stateless auth, XSS-safe |
| WeasyPrint + Jinja2 | HTML-to-PDF audit reports |
| SendGrid | Email alerts |
| Twilio | SMS alerts |

### AI / LLM / ML (Anas)
| Tool | Cost | Purpose |
|------|------|---------|
| Groq API | Free | Ultra-fast Llama 3 8B inference |
| HuggingFace Inference API | Free | Mistral 7B fallback |
| Ollama | Free | Local LLM for development |
| LangChain | Free | LLM orchestration and chains |
| ChromaDB | Free | Local vector database for RAG |
| sentence-transformers | Free | Local text embeddings (no API needed) |
| scikit-learn | Free | Anomaly detection, risk scoring, classification |
| Pandas + NumPy | Free | Feature engineering and data processing |

### Data & Deployment (Zakaria)
| Tool | Cost | Purpose |
|------|------|---------|
| NIST NVD API | Free | CVE dataset ingestion |
| Jupyter Notebooks | Free | Data exploration and model evaluation |
| Vercel | Free | Frontend deployment |
| Railway | Free ($5/mo credit) | Backend + Celery deployment |
| Supabase | Free (500MB) | Managed PostgreSQL |
| Upstash | Free (10k req/day) | Managed Redis |
| HuggingFace Spaces | Free | ML model serving and demo |
| GitHub Actions | Free | CI/CD pipeline |

---

## Backend — Clean Architecture

The backend follows **Clean Architecture** with a strict layer separation. Dependencies only flow **inward** — outer layers depend on inner layers, never the reverse.

```
Request → API → Controllers → Services → DAL → Entities (DB)
                     ↕             ↕
                    DTOs         Models
```

### Layer responsibilities

| Layer | Folder | Responsibility |
|-------|--------|---------------|
| **Entities** | `app/entities/` | SQLAlchemy ORM classes — map directly to database tables. Pure data structure, zero business logic. |
| **DTOs** | `app/dto/` | Pydantic v2 schemas for request validation and response serialization. What goes in and what comes out of the API. |
| **DAL** | `app/dal/` | Data Access Layer — all database queries live here. One DAL class per entity. Services never touch the DB directly. |
| **Models** | `app/models/` | Domain/business models — pure Python dataclasses that carry data between layers without being tied to the DB or API shape. |
| **Services** | `app/services/` | Business logic layer — orchestrates DAL calls, applies rules, triggers tasks, calls AI/ML. No FastAPI or DB imports. |
| **Controllers** | `app/controllers/` | FastAPI route handlers — parse requests, call services, return responses. No business logic here. |
| **API** | `app/api/` | Router registration only — mounts all controllers onto the FastAPI app with their prefixes and tags. |
| **Config** | `app/config/` | All settings loaded from `.env` via pydantic BaseSettings. One place for every environment variable. |
| **Tasks** | `app/tasks/` | Celery background tasks — async jobs for scans, ML inference, PDF generation, notifications. |
| **AI** | `app/ai/` | LLM chatbot, RAG pipeline, embeddings, prompt templates, ChromaDB knowledge base. |
| **ML** | `app/ml/` | scikit-learn model training, inference, risk scoring, anomaly detection, recommendations. |
| **Security Tools** | `app/security_tools/` | Nmap, OWASP ZAP, Nikto wrappers and output parsers. |
| **Compliance** | `app/compliance/` | OWASP Top 10 and ISO 27001 rule engines and scoring logic. |
| **WebSocket** | `app/websocket/` | WebSocket connection manager for real-time scan progress and alerts. |
| **Templates** | `app/templates/` | Jinja2 HTML templates for PDF audit report generation. |
| **DB** | `app/db/` | Database session factory and demo data seeder. |

---

## Project Structure

```
gunners-guard/                             # Monorepo root
│
├── .github/                               # Aymane
│   ├── workflows/
│   │   ├── ci.yml                         # lint + test on every PR to develop
│   │   └── deploy.yml                     # deploy on merge to main
│   └── PULL_REQUEST_TEMPLATE.md
│
├── frontend/                              # Anas — React + Vite SPA
│   ├── public/
│   ├── src/
│   │   ├── api/                           # Axios instance + React Query hooks
│   │   │   ├── client.js                  # Axios base config, interceptors, token refresh
│   │   │   ├── auth.api.js
│   │   │   ├── projects.api.js
│   │   │   ├── scans.api.js
│   │   │   ├── alerts.api.js
│   │   │   ├── chat.api.js
│   │   │   ├── ml.api.js
│   │   │   ├── compliance.api.js
│   │   │   ├── reports.api.js
│   │   │   └── organizations.api.js
│   │   │
│   │   ├── components/                    # Reusable UI components
│   │   │   ├── common/                    # Button, Modal, Badge, Spinner, Toast, Input, Select
│   │   │   ├── layout/                    # Sidebar, Navbar, PageLayout, Footer
│   │   │   ├── scans/                     # ScanForm, ScanResults, VulnCard, ScanProgressBar
│   │   │   ├── alerts/                    # AlertFeed, AlertBadge, AlertCard
│   │   │   ├── chat/                      # ChatWindow, MessageBubble, ChatInput, TypingIndicator
│   │   │   ├── reports/                   # ReportCard, AuditReportViewer, DownloadBtn
│   │   │   ├── ml/                        # RiskScoreGauge, AnomalyChart, RecommendationCard
│   │   │   ├── compliance/                # ComplianceScore, OWASPChecklist, ISOChecklist
│   │   │   ├── simulation/                # SimulationStepper, SimulationLog
│   │   │   └── notifications/             # NotificationBell, NotificationFeed
│   │   │
│   │   ├── pages/                         # Route-level page components
│   │   │   ├── auth/                      # Login.jsx, Register.jsx, ForgotPassword.jsx
│   │   │   ├── dashboard/                 # Home.jsx, Projects.jsx, ProjectDetail.jsx
│   │   │   ├── scans/                     # Scans.jsx, ScanDetail.jsx, NewScan.jsx
│   │   │   ├── alerts/                    # Alerts.jsx
│   │   │   ├── chat/                      # Chat.jsx — AI chatbot page
│   │   │   ├── ml/                        # MLDashboard.jsx, RiskScores.jsx, Recommendations.jsx
│   │   │   ├── compliance/                # Compliance.jsx, OWASPReport.jsx, ISOReport.jsx
│   │   │   ├── simulation/                # SimulationLab.jsx, SimulationRunner.jsx
│   │   │   ├── reports/                   # Reports.jsx, ReportViewer.jsx
│   │   │   ├── org/                       # OrgSettings.jsx, Members.jsx
│   │   │   └── settings/                  # AccountSettings.jsx, NotificationPrefs.jsx
│   │   │
│   │   ├── hooks/                         # Custom React hooks
│   │   │   ├── useAuth.js
│   │   │   ├── useWebSocket.js            # real-time scan progress + alerts
│   │   │   ├── useScans.js
│   │   │   └── useNotifications.js
│   │   │
│   │   ├── store/                         # Zustand global state stores
│   │   │   ├── authStore.js
│   │   │   ├── uiStore.js
│   │   │   └── notificationStore.js
│   │   │
│   │   ├── utils/
│   │   │   ├── formatters.js              # date, severity, score formatters
│   │   │   ├── validators.js
│   │   │   └── constants.js
│   │   │
│   │   ├── styles/
│   │   │   └── globals.css
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── router.jsx                     # React Router v6 route definitions
│   │
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── backend/                               # Anas — FastAPI (Clean Architecture)
│   │
│   ├── app/
│   │   │
│   │   ├── config/                        # ── LAYER 0 : Configuration ──────────────
│   │   │   ├── __init__.py
│   │   │   ├── settings.py                # pydantic BaseSettings — loads every .env var
│   │   │   ├── database.py                # async SQLAlchemy engine + session factory
│   │   │   └── redis.py                   # Redis client factory
│   │   │
│   │   ├── entities/                      # ── LAYER 1 : Entities (ORM) ─────────────
│   │   │   ├── __init__.py                # SQLAlchemy Base imported here
│   │   │   ├── user.py                    # User table — id, email, hashed_password, role
│   │   │   ├── organization.py            # Organization table — id, name, plan, owner_id
│   │   │   ├── member.py                  # OrgMember table — org_id, user_id, role
│   │   │   ├── project.py                 # Project table — id, name, org_id, target_url
│   │   │   ├── scan.py                    # Scan table — id, project_id, type, status, started_at
│   │   │   ├── vulnerability.py           # Vulnerability table — id, scan_id, severity, cve_id
│   │   │   ├── alert.py                   # Alert table — id, project_id, severity, message
│   │   │   ├── chat_message.py            # ChatMessage table — id, user_id, role, content
│   │   │   ├── ml_result.py               # MLResult table — id, project_id, risk_score, anomaly_score
│   │   │   ├── compliance_result.py       # ComplianceResult table — id, project_id, framework, score
│   │   │   ├── audit_report.py            # AuditReport table — id, project_id, pdf_path, generated_at
│   │   │   └── notification.py            # Notification table — id, user_id, channel, status
│   │   │
│   │   ├── dto/                           # ── LAYER 2 : DTOs (Pydantic schemas) ────
│   │   │   ├── __init__.py
│   │   │   ├── auth.py                    # RegisterRequest, LoginRequest, TokenResponse
│   │   │   ├── user.py                    # UserResponse, UserUpdateRequest
│   │   │   ├── organization.py            # OrgCreateRequest, OrgResponse, MemberInviteRequest
│   │   │   ├── project.py                 # ProjectCreateRequest, ProjectResponse, ProjectUpdateRequest
│   │   │   ├── scan.py                    # ScanLaunchRequest, ScanResponse, ScanStatusResponse
│   │   │   ├── vulnerability.py           # VulnerabilityResponse, VulnerabilitySummary
│   │   │   ├── alert.py                   # AlertResponse, AlertFilterRequest
│   │   │   ├── chat.py                    # ChatMessageRequest, ChatMessageResponse, ChatHistoryResponse
│   │   │   ├── ml.py                      # RiskScoreResponse, AnomalyResponse, RecommendationResponse
│   │   │   ├── compliance.py              # ComplianceCheckRequest, ComplianceResultResponse
│   │   │   ├── report.py                  # ReportGenerateRequest, ReportResponse
│   │   │   └── notification.py            # NotificationPrefsRequest, NotificationResponse
│   │   │
│   │   ├── dal/                           # ── LAYER 3 : Data Access Layer ──────────
│   │   │   ├── __init__.py
│   │   │   ├── base.py                    # BaseDAL — generic CRUD helpers (get, create, update, delete)
│   │   │   ├── user_dal.py                # UserDAL — get_by_email, create_user, update_password
│   │   │   ├── organization_dal.py        # OrgDAL — create_org, get_members, add_member, remove_member
│   │   │   ├── project_dal.py             # ProjectDAL — get_by_org, create, update, delete
│   │   │   ├── scan_dal.py                # ScanDAL — create_scan, update_status, get_history
│   │   │   ├── vulnerability_dal.py       # VulnDAL — bulk_insert, get_by_scan, get_by_severity
│   │   │   ├── alert_dal.py               # AlertDAL — create_alert, get_by_project, mark_read
│   │   │   ├── chat_dal.py                # ChatDAL — save_message, get_history_by_user
│   │   │   ├── ml_dal.py                  # MLDAL — save_result, get_latest_by_project
│   │   │   ├── compliance_dal.py          # ComplianceDAL — save_result, get_by_project_and_framework
│   │   │   ├── report_dal.py              # ReportDAL — create_report, get_by_project, delete
│   │   │   └── notification_dal.py        # NotifDAL — get_prefs, update_prefs, save_notification
│   │   │
│   │   ├── models/                        # ── LAYER 4 : Domain Models ───────────────
│   │   │   ├── __init__.py
│   │   │   ├── user.py                    # UserModel dataclass — business representation of a user
│   │   │   ├── scan.py                    # ScanModel — enriched scan with parsed vulnerabilities list
│   │   │   ├── vulnerability.py           # VulnerabilityModel — with CVSS score, remediation hint
│   │   │   ├── risk.py                    # RiskProfile — aggregated risk data for a project
│   │   │   └── chat.py                    # ChatSession — full conversation context for LLM
│   │   │
│   │   ├── services/                      # ── LAYER 5 : Services (Business Logic) ───
│   │   │   ├── __init__.py
│   │   │   ├── auth_service.py            # register, login, refresh token, logout
│   │   │   ├── organization_service.py    # create org, invite member, change role, remove member
│   │   │   ├── project_service.py         # create project, get with stats, update, delete
│   │   │   ├── scan_service.py            # launch scan, parse results, store vulns, trigger alerts
│   │   │   ├── alert_service.py           # create alert, evaluate severity, notify
│   │   │   ├── chat_service.py            # handle chat message, call AI service, save history
│   │   │   ├── ai_service.py              # RAG retrieval + LLM generation pipeline (Anas)
│   │   │   ├── ml_service.py              # run anomaly detection, risk scoring, recommendations (Anas)
│   │   │   ├── compliance_service.py      # run OWASP + ISO checks, compute scores
│   │   │   ├── simulation_service.py      # run attack simulation scenarios step by step
│   │   │   ├── report_service.py          # render Jinja2 template + generate PDF
│   │   │   └── notification_service.py    # send email via SendGrid, send SMS via Twilio
│   │   │
│   │   ├── controllers/                   # ── LAYER 6 : Controllers (Route Handlers) ─
│   │   │   ├── __init__.py
│   │   │   ├── auth_controller.py         # POST /register  POST /login  POST /refresh  POST /logout
│   │   │   ├── organization_controller.py # CRUD orgs, invite/remove members, change roles
│   │   │   ├── project_controller.py      # GET / POST / PUT / DELETE /projects
│   │   │   ├── scan_controller.py         # POST /scans  GET /scans/{id}  GET /scans/history
│   │   │   ├── alert_controller.py        # GET /alerts  PUT /alerts/{id}/read  DELETE /alerts/{id}
│   │   │   ├── chat_controller.py         # POST /chat  GET /chat/history
│   │   │   ├── ml_controller.py           # GET /ml/risk-score  GET /ml/anomalies  GET /ml/recommendations
│   │   │   ├── compliance_controller.py   # POST /compliance/run  GET /compliance/results
│   │   │   ├── simulation_controller.py   # GET /simulation/scenarios  POST /simulation/run
│   │   │   ├── report_controller.py       # POST /reports/generate  GET /reports  GET /reports/{id}/download
│   │   │   ├── log_controller.py          # POST /logs/ingest  GET /logs/anomalies
│   │   │   └── notification_controller.py # GET /notifications/prefs  PUT /notifications/prefs
│   │   │
│   │   ├── api/                           # ── LAYER 7 : API Router Registration ─────
│   │   │   ├── __init__.py
│   │   │   ├── deps.py                    # FastAPI dependencies: get_db, get_current_user, require_role
│   │   │   └── v1/
│   │   │       └── router.py              # mounts all controllers — prefix=/api/v1, tags, auth guards
│   │   │
│   │   ├── tasks/                         # ── Celery Background Tasks ────────────────
│   │   │   ├── __init__.py
│   │   │   ├── celery_app.py              # Celery instance + Redis broker configuration
│   │   │   ├── scan_tasks.py              # run_nmap_task, run_zap_task, run_nikto_task
│   │   │   ├── ml_task.py                 # run_risk_scoring_task, run_anomaly_detection_task
│   │   │   ├── report_task.py             # generate_pdf_report_task
│   │   │   └── notification_task.py       # send_email_task, send_sms_task
│   │   │
│   │   ├── ai/                            # ── AI / LLM / RAG Module (Anas) ──────────
│   │   │   ├── __init__.py
│   │   │   ├── chatbot.py                 # main LangChain chatbot pipeline
│   │   │   ├── rag.py                     # RAG: ChromaDB retrieval + LLM answer generation
│   │   │   ├── embeddings.py              # sentence-transformers embedding (local, free)
│   │   │   ├── llm_client.py              # unified client: Groq / HuggingFace / Ollama
│   │   │   ├── prompts.py                 # system prompt + few-shot templates
│   │   │   └── knowledge_base/
│   │   │       ├── build_index.py         # ingest CVE docs into ChromaDB vector store
│   │   │       └── chroma_store/          # ChromaDB vector files (gitignored)
│   │   │
│   │   ├── ml/                            # ── Machine Learning Module (Anas) ────────
│   │   │   ├── __init__.py
│   │   │   ├── train.py                   # train all models — run once after data is ready
│   │   │   ├── predict.py                 # load saved models + run inference
│   │   │   ├── features.py                # extract features from scan results for ML input
│   │   │   ├── recommender.py             # rule-based + ML remediation recommendations
│   │   │   ├── saved_models/              # .pkl trained model files (gitignored)
│   │   │   └── loaders/
│   │   │       ├── cve_loader.py          # load processed CVE features (from data/processed/)
│   │   │       └── threat_loader.py       # load processed threat intel features
│   │   │
│   │   ├── security_tools/                # ── Scanner Wrappers ───────────────────────
│   │   │   ├── __init__.py
│   │   │   ├── nmap_wrapper.py            # run nmap subprocess, parse XML output
│   │   │   ├── zap_wrapper.py             # OWASP ZAP REST API client + result parser
│   │   │   └── nikto_wrapper.py           # run nikto subprocess, parse output
│   │   │
│   │   ├── compliance/                    # ── Compliance Rule Engine ─────────────────
│   │   │   ├── __init__.py
│   │   │   ├── owasp_rules.py             # OWASP Top 10 rule definitions + per-rule scoring
│   │   │   └── iso27001_rules.py          # ISO 27001 control checks + per-control scoring
│   │   │
│   │   ├── websocket/                     # ── Real-Time WebSocket ────────────────────
│   │   │   ├── __init__.py
│   │   │   └── manager.py                 # WebSocket connection manager (connect, broadcast, disconnect)
│   │   │
│   │   ├── templates/                     # ── Jinja2 HTML Templates ──────────────────
│   │   │   └── audit_report.html          # PDF audit report HTML template
│   │   │
│   │   └── db/                            # ── Database Utilities ─────────────────────
│   │       ├── __init__.py
│   │       └── seed.py                    # seed demo admin user + sample org, project, scan data
│   │
│   ├── alembic/                           # Database migrations (Anas)
│   │   ├── versions/                      # one file per migration
│   │   └── env.py                         # imports all entities so Alembic can detect changes
│   │
│   ├── tests/                             # Pytest test suite
│   │   ├── conftest.py                    # test DB session, test client, fixtures
│   │   ├── test_auth.py
│   │   ├── test_organizations.py
│   │   ├── test_projects.py
│   │   ├── test_scans.py
│   │   ├── test_chat.py
│   │   ├── test_ml.py
│   │   ├── test_compliance.py
│   │   └── test_notifications.py
│   │
│   ├── .env.example
│   ├── .env                               # gitignored — never commit this
│   ├── alembic.ini
│   ├── requirements.txt
│   └── main.py                            # FastAPI app entry point — registers api/v1/router.py
│
├── data/                                  # Zakaria — Data module
│   ├── raw/
│   │   ├── cve/                           # raw NVD CVE JSON feeds
│   │   ├── threat_intel/                  # raw threat intelligence feeds
│   │   └── sample_logs/                   # sample server log files
│   │
│   ├── processed/                         # cleaned + feature-engineered datasets
│   │   ├── cve_features.csv
│   │   └── threat_features.csv
│   │
│   ├── notebooks/                         # Zakaria — Jupyter analysis notebooks
│   │   ├── 01_cve_exploration.ipynb
│   │   ├── 02_threat_analysis.ipynb
│   │   ├── 03_feature_engineering.ipynb
│   │   └── 04_model_evaluation.ipynb
│   │
│   ├── scripts/                           # Zakaria — standalone data scripts
│   │   ├── download_cve.py                # fetch latest NVD CVE JSON feeds
│   │   ├── process_cve.py                 # clean + transform CVE into ML features
│   │   ├── download_threat_intel.py       # pull open-source threat intelligence
│   │   └── generate_sample_logs.py        # generate synthetic server logs
│   │
│   └── README.md                          # data pipeline documentation
│
├── docs/                                  # Aymane — project documentation
│   ├── architecture.md                    # Clean Architecture overview + data flow diagram
│   ├── api.md                             # all API endpoints documented
│   ├── deployment.md                      # deployment guide (Zakaria fills this)
│   ├── data-pipeline.md                   # data pipeline docs (Zakaria fills this)
│   └── diagrams/                          # ER diagram, architecture diagram, flow charts
│
├── docker-compose.yml                     # spin up PostgreSQL + Redis locally without installing them
├── .gitignore
└── README.md
```

---

## Data Flow Example — How a Scan Request Travels Through All Layers

```
1. User clicks "Run Scan" in React UI
         ↓
2. frontend/src/api/scans.api.js  →  POST /api/v1/scans
         ↓
3. app/api/v1/router.py           →  routes to scan_controller
         ↓
4. app/controllers/scan_controller.py
   - validates auth (get_current_user dep)
   - parses ScanLaunchRequest DTO
   - calls scan_service.launch_scan()
         ↓
5. app/services/scan_service.py
   - calls project_dal.get_by_id() to verify ownership
   - calls scan_dal.create_scan() to persist scan record
   - dispatches run_nmap_task.delay() to Celery
   - returns ScanResponse DTO
         ↓
6. app/tasks/scan_tasks.py  (runs in background)
   - calls nmap_wrapper.run()
   - parses XML output
   - calls vulnerability_dal.bulk_insert()
   - calls ml_service.run_risk_scoring()
   - calls alert_service.evaluate_and_create()
   - broadcasts progress via websocket/manager.py
         ↓
7. React UI receives real-time progress via WebSocket
   and shows live scan results
```

---

## Getting Started (Windows)

### Prerequisites

| Tool | Version | Download |
|------|---------|----------|
| Node.js | 20+ | https://nodejs.org |
| Python | 3.11+ | https://python.org |
| PostgreSQL | 15+ | https://postgresql.org/download/windows |
| Redis | 7+ | https://github.com/tporadowski/redis/releases |
| Git | 2.40+ | https://git-scm.com |

> **Shortcut:** `docker-compose up -d` starts PostgreSQL + Redis in Docker — no manual install needed.

### 1. Clone
```bash
git clone https://github.com/anasisto009/PFA-PROJECT-2026-.git
cd PFA-PROJECT-2026-
```

### 2. Create the database
```sql
CREATE DATABASE gunnersguard;
CREATE USER gunnersguard_user WITH PASSWORD 'gunnersguard1234';
GRANT ALL PRIVILEGES ON DATABASE gunnersguard TO gunnersguard_user;
```

### 3. Backend (Anas)
```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Fill in your .env — see Environment Variables below
alembic upgrade head
python -m app.db.seed
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 4. Redis (new terminal)
```bash
redis-server.exe
```

### 5. Celery worker (new terminal)
```bash
cd backend && venv\Scripts\activate
celery -A app.tasks.celery_app worker --loglevel=info --pool=solo
```
> Always use `--pool=solo` on Windows.

### 6. Build RAG knowledge base — first time only (Anas)
```bash
cd backend && venv\Scripts\activate
python -m app.ai.knowledge_base.build_index
```

### 7. Train ML models — first time only (Anas)
```bash
python -m app.ml.train
```

### 8. Frontend (new terminal)
```bash
cd frontend && npm install
cp .env.example .env.local
npm run dev
```

### 9. Access
| URL | What |
|-----|------|
| http://localhost:5173 | React app |
| http://localhost:8000/docs | Swagger UI |
| http://localhost:8000/redoc | ReDoc |
| http://localhost:5555 | Celery Flower monitor |

Default login: `admin@gunnersguard.dev` / `Admin1234!`

---

## Environment Variables

### `backend/.env`

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `DATABASE_URL` | ✅ | Async PostgreSQL connection | `postgresql+asyncpg://gunnersguard_user:gunnersguard1234@localhost:5432/gunnersguard` |
| `REDIS_URL` | ✅ | Redis connection | `redis://localhost:6379/0` |
| `JWT_SECRET_KEY` | ✅ | JWT signing secret (min 32 chars) | run `python -c "import secrets; print(secrets.token_hex(32))"` |
| `JWT_ALGORITHM` | ✅ | Signing algorithm | `HS256` |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | ✅ | Access token TTL | `15` |
| `JWT_REFRESH_TOKEN_EXPIRE_DAYS` | ✅ | Refresh token TTL | `7` |
| `FRONTEND_URL` | ✅ | CORS allowed origin | `http://localhost:5173` |
| `LLM_PROVIDER` | ✅ | LLM backend | `groq` or `huggingface` or `ollama` |
| `LLM_MODEL_NAME` | ✅ | Model identifier | `llama3-8b-8192` |
| `GROQ_API_KEY` | ⚪ | Free at console.groq.com | `gsk_...` |
| `HUGGINGFACE_API_KEY` | ⚪ | Free at huggingface.co/settings/tokens | `hf_...` |
| `CHROMA_DB_PATH` | ✅ | ChromaDB local path | `./app/ai/knowledge_base/chroma_store` |
| `SENDGRID_API_KEY` | ✅ | Email alerts | `SG.xxx` |
| `SENDGRID_FROM_EMAIL` | ✅ | Verified sender | `alerts@gunnersguard.dev` |
| `TWILIO_ACCOUNT_SID` | ✅ | SMS alerts | `ACxxx` |
| `TWILIO_AUTH_TOKEN` | ✅ | Twilio token | `your-token` |
| `TWILIO_PHONE_NUMBER` | ✅ | Sending number | `+1234567890` |
| `ZAP_API_URL` | ⚪ | OWASP ZAP URL | `http://localhost:8080` |
| `NVD_API_KEY` | ⚪ | Free at nvd.nist.gov/developers/request-an-api-key | `your-nvd-key` |

### `frontend/.env.local`

| Variable | Required | Example |
|----------|----------|---------|
| `VITE_API_URL` | ✅ | `http://localhost:8000/api/v1` |
| `VITE_WS_URL` | ✅ | `ws://localhost:8000` |

---

## API Reference

| Base URL | `http://localhost:8000/api/v1` |
|----------|-------------------------------|
| Auth | `Authorization: Bearer <token>` |
| Docs | http://localhost:8000/docs |

| Controller | Prefix | Key Endpoints |
|------------|--------|---------------|
| Auth | `/auth` | POST /register · POST /login · POST /refresh · POST /logout |
| Organizations | `/organizations` | CRUD orgs · POST /invite · DELETE /members/{id} |
| Projects | `/projects` | GET / POST / PUT / DELETE |
| Scans | `/scans` | POST /launch · GET /{id} · GET /history |
| Alerts | `/alerts` | GET / · PUT /{id}/read · DELETE /{id} |
| Chat | `/chat` | POST /message · GET /history |
| ML | `/ml` | GET /risk-score · GET /anomalies · GET /recommendations |
| Compliance | `/compliance` | POST /run · GET /results |
| Simulation | `/simulation` | GET /scenarios · POST /run |
| Reports | `/reports` | POST /generate · GET / · GET /{id}/download |
| Notifications | `/notifications` | GET /prefs · PUT /prefs |

---

## ML Models (Anas)

| Model | Algorithm | Input | Output |
|-------|-----------|-------|--------|
| Anomaly Detector | Isolation Forest | scan feature vector | anomaly score 0–1 |
| Risk Scorer | Gradient Boosting | vulnerability profile | risk score 0–100 |
| Threat Classifier | Random Forest | CVE feature vector | threat category label |
| Recommendation Engine | Rule-based + ML ranking | scan context | ordered remediation steps |

Training data prepared by Zakaria's data pipeline in `data/processed/`.

---

## Git Workflow (Aymane owns this)

### Branches

| Branch | Rule |
|--------|------|
| `main` | Production only — PR + 1 review required, never commit directly |
| `develop` | Integration — all features merge here first |
| `feature/name` | One feature per branch from `develop` |
| `fix/name` | Bug fixes from `develop` |

### Daily flow
```bash
git checkout develop && git pull origin develop
git checkout -b feature/your-feature
git add . && git commit -m "feat(scope): what you did"
git push origin feature/your-feature
# Open PR on GitHub → target develop → get 1 review → merge
```

### Commit format
```
type(scope): short description
```
```bash
feat(chat): add RAG pipeline with ChromaDB and LangChain
feat(ml): implement gradient boosting risk scorer
feat(scan): add nmap XML output parser in security_tools
feat(dal): add VulnerabilityDAL bulk_insert method
feat(compliance): implement OWASP Top 10 rule engine
fix(celery): use --pool=solo flag on Windows
fix(auth): correct httpOnly cookie settings for refresh token
docs(arch): add Clean Architecture data flow diagram
test(dal): add unit tests for ProjectDAL
chore(deps): update scikit-learn to 1.4.2
```

### Weekly release tags
```bash
git tag v0.1-week1 && git push origin --tags
```

---

## 6-Week Roadmap

| Week | Anas | Aymane | Zakaria |
|------|------|--------|---------|
| **1** | Config + entities + Alembic migrations + JWT auth (DAL → service → controller → API) + React shell + auth pages | Repo setup, branch rules, CI pipeline, PR template, architecture docs | Download CVE dataset, set up Jupyter notebooks, initial data exploration |
| **2** | Organizations + Projects (full Clean Architecture stack per feature) + dashboard layout + projects frontend | Code review, ER diagram, API docs | CVE data cleaning, feature engineering notebook, threat intel setup |
| **3** | Nmap scanner end-to-end + WebSocket progress + RAG knowledge base + chatbot v1 | Review PRs, update architecture docs | Threat intel pipeline, feature engineering for ML training data |
| **4** | ZAP + Nikto + ML models (anomaly + risk score) + alert engine + SendGrid + Twilio | E2E test setup (Playwright) | ML training data finalization, Railway + Supabase + Upstash setup |
| **5** | OWASP + ISO compliance engine + PDF audit reports + recommendation engine + log monitoring | Run E2E tests, security review | HuggingFace Spaces deploy, Railway backend deploy, Vercel frontend deploy |
| **6** | Attack simulation lab + full integration + UI polish + bug fixes | Final review, 80%+ test coverage, v1.0.0 release tag | Demo data seeding, monitoring setup, deployment docs |

---

## Scripts Reference

### Frontend
```bash
npm run dev          # http://localhost:5173
npm run build        # production build
npm run lint         # ESLint
npm run preview      # preview build locally
```

### Backend
```bash
venv\Scripts\activate
uvicorn main:app --reload --host 0.0.0.0 --port 8000
alembic upgrade head
alembic revision --autogenerate -m "description"
alembic downgrade -1
python -m app.db.seed
pytest
pytest --cov=app --cov-report=term-missing
celery -A app.tasks.celery_app worker --loglevel=info --pool=solo
celery -A app.tasks.celery_app flower
python -m app.ml.train
python -m app.ai.knowledge_base.build_index
```

### Data (Zakaria)
```bash
python data/scripts/download_cve.py
python data/scripts/process_cve.py
python data/scripts/download_threat_intel.py
python data/scripts/generate_sample_logs.py
jupyter notebook data/notebooks/
```

---

## Academic Context

**PFA (Projet de Fin d'Année)** — ESISA, École Supérieure d'Ingénierie en Sciences Appliquées, Fès, Morocco. Academic year 2025–2026, Clean Architecture, applied cybersecurity, LLM/RAG integration, machine learning, and automated compliance auditing.

---

## License

MIT License © 2026 **Anas · Aymane · Zakaria** — ESISA