# 🎓 VidyaTech AI

> A full-stack academic platform where students and faculty share one smart system — a personal AI study assistant that answers **only from your own notes**, an adaptive study planner, burnout tracking, faculty analytics, class communities, and AI-generated quizzes.

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FAISS](https://img.shields.io/badge/Vector%20Search-FAISS-blueviolet?style=for-the-badge)](https://faiss.ai/)
[![Groq](https://img.shields.io/badge/LLM-Groq-orange?style=for-the-badge)](https://console.groq.com)
[![License](https://img.shields.io/badge/Build-No%20build%20step-success?style=for-the-badge)]()

---

## 📋 Table of Contents

- [✨ Overview](#-overview)
- [🏗️ System Architecture](#️-system-architecture)
- [🚀 Features](#-features)
- [🧰 Tech Stack](#-tech-stack)
- [⚙️ Prerequisites](#️-prerequisites)
- [🛠️ Getting Started](#️-getting-started)
- [📁 Project Structure](#-project-structure)
- [🌐 API Overview](#-api-overview)
- [🔒 Security & Data Model](#-security--data-model)
- [⚠️ Known Limitations](#️-known-limitations)
- [🩺 Troubleshooting](#-troubleshooting)

---

## ✨ Overview

VidyaTech AI combines everything a study platform needs into one app served from a **single FastAPI backend** with a **single-file vanilla JS frontend** — no build step, no framework, no fuss.

|  |  |
| --- | --- |
| 📚 **Students** | Chat with your own notes, get an adaptive study plan, see live readiness scores, take reverse quizzes, and export cheat sheets |
| 👩‍🏫 **Faculty** | View doubt-cluster analytics, assign tasks, run communities, and generate grounded MCQ quizzes |
| 🔐 **Privacy-first** | Every user's documents live in their own isolated FAISS index — nobody can ever retrieve another user's data |

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["🖥️ Client (Browser)"]
        UI["index.html<br/>Vanilla JS + Chart.js + marked/DOMPurify + KaTeX"]
        TTS["Web Speech API<br/>(60s spoken recap)"]
        UI --- TTS
    end

    subgraph API["⚡ FastAPI Backend (main.py)"]
        AUTH["Auth<br/>/register · /login"]
        DOCS["Documents & RAG<br/>/upload · /agent-chat"]
        PLAN["Planner<br/>syllabus → schedule · heatmap · recap · cheatsheet"]
        HUB["Study Hub<br/>reverse quiz · chat history · export"]
        HEALTH["Health<br/>burnout risk & trends"]
        COMM["Communities<br/>join codes · shared tasks & notes"]
        QUIZ["Quizzes<br/>generate · assign · take · results"]
        FAC["Faculty<br/>analytics · assign-task"]
        PROG["Progress & Career<br/>mastery tree · skill gaps · scholarships"]
    end

    subgraph Services["🧠 Domain Services"]
        RAG["rag_service.py<br/>FAISS index + Groq agents<br/>(Tutor · Quiz Master · Summarizer)"]
        PLANNER["planner_service.py"]
        ANALYTICS["analytics_service.py"]
        HEALTHSVC["health_service.py"]
        HEATMAP["heatmap_service.py"]
        RECAP["recap_service.py"]
        RQUIZ["reverse_quiz_service.py"]
        CHEAT["cheatsheet_service.py"]
        QUIZSVC["quiz_service.py"]
        PROGSVC["progress_service.py"]
        CAREER["career_service.py"]
        COMMUNITY["community_service.py"]
        EXPORT["export_service.py<br/>PDF / DOCX"]
    end

    subgraph Data["💾 Data Layer"]
        DB[("SQLite / PostgreSQL<br/>SQLAlchemy + Alembic")]
        VEC[("Per-user FAISS indexes<br/>scope = user:<id>")]
        DISK[("Local disk<br/>uploads · community_notes/")]
    end

    subgraph External["☁️ External Services"]
        GROQ["Groq API<br/>openai/gpt-oss-120b"]
        EMB["sentence-transformers<br/>all-MiniLM-L6-v2"]
    end

    UI -->|"REST / JSON (port 8000)"| API
    DOCS --> RAG
    PLAN --> PLANNER
    PLAN --> HEATMAP
    PLAN --> RECAP
    HUB --> RQUIZ
    HUB --> EXPORT
    HEALTH --> HEALTHSVC
    COMM --> COMMUNITY
    QUIZ --> QUIZSVC
    FAC --> ANALYTICS
    PROG --> PROGSVC
    PROG --> CAREER

    RAG --> VEC
    RAG --> GROQ
    RAG --> EMB
    PLANNER --> DB
    ANALYTICS --> DB
    HEALTHSVC --> DB
    COMMUNITY --> DB
    COMMUNITY --> DISK
    QUIZSVC --> GROQ
    EXPORT --> DISK
    AUTH --> DB
    DOCS --> DISK

    style Client fill:#1f2937,color:#fff
    style API fill:#0e7490,color:#fff
    style Services fill:#374151,color:#fff
    style Data fill:#14532d,color:#fff
    style External fill:#7c2d12,color:#fff
```

**How a request flows through the system:**

1. The single-file frontend (`index.html`) calls the FastAPI backend over REST on port `8000`.
2. `main.py` routes the request to the right domain service (`rag_service`, `planner_service`, etc.).
3. The RAG pipeline embeds uploaded documents with `all-MiniLM-L6-v2` into a **per-user FAISS index**, retrieves relevant chunks with a relevance cutoff, and prompts the Groq LLM with a role-specific agent (Tutor / Quiz Master / Summarizer) — so off-topic questions are **refused, not hallucinated**.
4. Structured state (users, schedules, quizzes, communities) lives in SQLite/PostgreSQL via SQLAlchemy; file blobs live on local disk.

---

## 🚀 Features

### For Students 🎒

- **📄 Chat with your own material** — upload notes/PDFs/DOCX and ask a multi-agent AI (Tutor, Quiz Master, Summarizer) that answers strictly from *your* uploaded content, with a relevance cutoff so off-topic questions are refused instead of hallucinated.
- **🗓️ Adaptive planner** — import a syllabus and get a day-by-day study schedule (harder topics scheduled earlier, last day reserved for revision).
- **🗺️ Syllabus heatmap** — live 🟢/🟡/🔴 per-topic coverage plus an overall **Exam Readiness** score, computed from how well your notes actually cover each scheduled topic.
- **🗣️ 60-second spoken recap** of any topic via the browser's Web Speech API — no audio files or TTS backend needed.
- **🔄 Reverse quiz** — explain a topic in your own words and get graded against your source material, with missing points and misconceptions called out.
- **📋 One-page cheat sheet** — definitions, formulas, likely exam questions — exportable as **PDF or DOCX**.
- **🔥 Burnout tracking** — risk computed from your *real* scheduled workload, overdue tasks, and query volume — not hardcoded labels.
- **👥 Communities** — join faculty-created communities with a 6-digit code, receive shared tasks and notes, take faculty-assigned quizzes.
- **🌳 Progress tree & Career tools** — track topic mastery, then get a skill-gap matrix, resume bullets, and scholarship matching/essays.

### For Faculty 👩‍🏫

- **📊 Doubt-cluster analytics** — department-level insights derived from the *actual text* of student queries, plus resource-utilization stats.
- **✅ Task assignment** — assign to one student or an entire department/community.
- **🏘️ Communities** — create communities, share notes (auto-summarized by AI on upload), track member progress.
- **🧪 AI-authored quizzes** — generate MCQs grounded in your own uploaded reference material, assign them, and view per-student results.

---

## 🧰 Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend** | FastAPI, SQLAlchemy, Alembic |
| **Database** | SQLite by default (automatic fallback) · PostgreSQL via `DATABASE_URL` |
| **Vector search** | FAISS (`faiss-cpu`) + `sentence-transformers` (`all-MiniLM-L6-v2`) |
| **LLM** | Groq API (`openai/gpt-oss-120b`) |
| **Document parsing** | `pypdf`, `python-docx` |
| **Export** | `reportlab` (PDF), `python-docx` (DOCX) |
| **Frontend** | Single-file `index.html` — vanilla JS, Chart.js, marked.js + DOMPurify, KaTeX · **no build step** |

---

## ⚙️ Prerequisites

- **Python 3.10+** and `pip`
- A free **Groq API key** — sign up at [console.groq.com](https://console.groq.com) and create a key. This powers every AI feature (chat agents, quiz generation, summaries, grading, community note summaries).
- SQLite needs no setup and is used by default. PostgreSQL is optional (see below).

---

## 🛠️ Getting Started

> **TL;DR** — `pip install -r requirements.txt` → set `GROQ_API_KEY` in `.env` → `uvicorn main:app --reload` → open `index.html`. Done. ✅

### 1. Get the project into a folder and open a terminal there

```bash
cd Test4.0
```

### 2. Create and activate a virtual environment

Recommended so this project's packages don't clash with anything else on your machine.

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The first install pulls `sentence-transformers` and its embedding model (~100 MB) plus `faiss-cpu` — this can take a few minutes. The embedding model is downloaded automatically on the app's first run (needs internet once; it's cached locally after that).

### 4. Configure environment variables

Create a file named `.env` in the project root (same folder as `main.py`):

```env
GROQ_API_KEY=your_real_groq_api_key
DATABASE_URL=sqlite:///./vidyatech.db
```

- `GROQ_API_KEY` is **required** — without it, every AI feature (chat, quizzes, summaries, recap, cheat sheets, career tools) will fail.
- `DATABASE_URL` is optional. If you omit it entirely, the app falls back to a local SQLite file (`vidyatech.db`) automatically — good enough to run the whole project with zero extra setup. To use PostgreSQL instead:

```env
  DATABASE_URL=postgresql://user:password@localhost:5432/vidyatech_db
```

(make sure the database itself already exists — the app/Alembic creates tables, not the database).

`.env` is read automatically at startup (`python-dotenv`) — **don't commit it**; add it to `.gitignore`.

### 5. Create the database tables

The simplest path for local/demo use — tables are created automatically the first time the server starts (`init_db()` runs on startup), so you can usually **skip straight to step 6**.

If you'd rather manage schema changes properly with Alembic (recommended if you'll be editing the models in `database.py`):

```bash
mkdir versions          # one-time: alembic needs this folder to exist
alembic revision --autogenerate -m "baseline"
alembic upgrade head
```

Whenever you change a model afterward:

```bash
alembic revision --autogenerate -m "describe the change"
alembic upgrade head
```

### 6. Run the backend

```bash
uvicorn main:app --reload
```

The API is now running at `http://127.0.0.1:8000` (interactive docs at `http://127.0.0.1:8000/docs`).

### 7. Open the frontend

Just open `index.html` directly in your browser (double-click it, or right-click → **Open With** → your browser). It's hardcoded to talk to `http://127.0.0.1:8000`, so make sure the backend from step 6 is running first.

An internet connection is needed the first time you load the page (it pulls Chart.js, marked.js, DOMPurify, and KaTeX from a CDN).

**That's it** — register an account (choose **Student** or **Faculty**), and you're in. 🎉

---

## 📁 Project Structure

```javascript
Test4.0/
├── main.py                    # FastAPI app: all routes wired up here
├── database.py                # SQLAlchemy models + DB connection/engine
│
├── rag_service.py             # FAISS indexing, retrieval, Groq multi-agent chat
├── planner_service.py         # Syllabus parsing → adaptive schedule
├── heatmap_service.py         # Syllabus coverage heatmap scoring
├── recap_service.py           # 60-second topic recap generation
├── reverse_quiz_service.py    # "Explain it back" prompt + grading
├── cheatsheet_service.py      # One-page revision sheet builder
├── quiz_service.py            # Faculty MCQ quiz generation/grading
├── progress_service.py        # Topic mastery / progress tree
├── career_service.py          # Skill-gap matrix, resume bullets, scholarships
├── health_service.py          # Burnout/stress snapshot computation
├── analytics_service.py       # Faculty doubt-cluster & resource analytics
├── community_service.py       # Community join-code + membership helpers
├── export_service.py          # PDF / DOCX export of AI responses
│
├── env.py, script.py.mako     # Alembic migration environment
├── alembic.ini                # Alembic config (reads DATABASE_URL, no secrets)
├── requirements.txt
└── index.html                 # Entire frontend (no build step)
```

---

## 🌐 API Overview

The full interactive reference is auto-generated at `http://127.0.0.1:8000/docs` once the server is running. Broad groups of endpoints:

| Group | Endpoints |
| --- | --- |
| 🔑 **Auth** | `/register`, `/login`, `DELETE /users/{id}` |
| 📄 **Documents / RAG** | `/upload`, `/documents`, `/agent-chat`, `/clear` |
| 🗓️ **Planner** | `/planner/import-syllabus`, `/planner/schedule/{user_id}`, `/planner/tasks`, `/planner/heatmap/{user_id}`, `/planner/recap`, `/planner/cheatsheet` |
| 💬 **Study Hub** | `/chat-history/{user_id}`, `/studyhub/reverse-quiz/prompt`, `/studyhub/reverse-quiz/evaluate`, `/export/pdf`, `/export/docx` |
| ❤️ **Health** | `/student/health/{user_id}`, `/student/health/{user_id}/trend` |
| 👥 **Communities** | `/communities`, `/communities/join`, `/communities/{id}`, `/communities/{id}/assign-task`, `/communities/{id}/notes` |
| 🧪 **Quizzes** | `/quizzes/generate`, `/quizzes/{id}/assign`, `/quizzes/{id}/take`, `/quizzes/{id}/submit`, `/quizzes/{id}/results` |
| 👩‍🏫 **Faculty** | `/faculty/analytics/{department}`, `/faculty/assign-task` |
| 🌱 **Progress & Career** | `/progress/tree/{user_id}`, `/progress/sprint/start`, `/progress/sprint/grade`, `/career/gap-matrix`, `/career/resume-bullets`, `/career/scholarships` |

---

## 🔒 Security & Data Model

Every student's and faculty member's uploads live in their **own isolated FAISS index** (`scope = user:<id>`), so nobody's queries or documents are ever retrievable by another user.

The one deliberate exception is **community notes**, which are visible to every member of that community **by design**.

---

## ⚠️ Known Limitations

- 🔑 Login is email-only with no password/session mechanism — fine for a local demo, but **replace with real authentication** before deploying this anywhere public.
- 📝 The syllabus topic extractor is heuristic (line/heading based); dense prose syllabi are parsed less reliably than line-per-topic ones.
- 🪪 Faculty-only endpoints check role by looking up the caller's `user_id` in the database rather than a real session/JWT — again, fine for local/demo use only.
- 💽 Community note files are stored on local disk (`./community_notes/...`); swap for object storage (S3, etc.) before running multiple server instances or on ephemeral disks.
- 🌐 CORS is currently wide open (`allow_origins=["*"]`) to make local development easy — **tighten this before deploying**.

---

## 🩺 Troubleshooting

| Symptom | Likely cause & fix |
| --- | --- |
| **"Failed to fetch" in the browser / requests hanging** | The backend isn't running, or isn't on port 8000. Check the `uvicorn` terminal for errors. |
| **AI features return errors** | Almost always a missing/invalid `GROQ_API_KEY` in `.env`, or the free-tier Groq quota being exhausted. |
| **First request is slow** | The embedding model download/load happens on first use; subsequent requests are fast. |
| **`alembic` command not found / import errors** | Make sure your virtual environment is activated before running Alembic commands. |

---

<div align="center">

**Built with ❤️ for students and faculty.**

</div>
