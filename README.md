# SkillMatch AI

> **Your Skills. Your Future. Your Perfect Match.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-0F172A?style=for-the-badge&logo=vercel)](https://skillmart-ai-app.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-2563EB?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)

An AI-powered employment readiness, mock interview, and campus placement intelligence platform built with **Next.js 16**, **React 19**, **TypeScript**, **Supabase**, **LiveKit**, and **Google Gemini**.

Live deployment: **[skillmart-ai-app.vercel.app](https://skillmart-ai-app.vercel.app/)**

---

## Overview

SkillMatch AI helps students and job seekers prepare for technical hiring through real-time AI voice/video mock interviews, automated ATS resume evaluation, skill-gap roadmaps, and GitHub portfolio analysis—while providing **Recruiter** and **College Placement** portals (configured for institutional workflows such as Karpagam College of Engineering).

---

## Key Features

| Module | Capabilities |
|---|---|
| **Authentication & Security** | Email/password signup, OTP verification, password recovery, MFA for placement admins, `scrypt` salted password hashing, HMAC-signed OTPs, and audit logging |
| **Live AI Voice & Video Interview** | Real-time webcam & audio interview studio powered by LiveKit WebRTC + Python LiveKit agent (`agent/`), turn-taking state machine, and Gemini/TTS support |
| **AI Interview Evaluation** | Automated post-interview feedback with radar charts (Recharts), technical & communication scoring, and Q&A breakdown with improved answers |
| **Resume ATS Analyzer** | Upload PDF, DOCX, or TXT resumes (`pdf-parse`, `pdfjs-dist`, `mammoth`) for AI alignment scoring, missing keyword detection, and rewrite suggestions |
| **GitHub Portfolio Analyzer** | Analyzes public GitHub repositories via `/api/github/analyze` and generates resume-ready project bullets and skill insights |
| **Skill Gap & Learning Tracks** | Role-aligned skill tracking and curated learning resources across DSA, Web Development, System Design, and Databases |
| **Recruiter & College Portals** | Dedicated dashboards for recruiters (`/recruiter/*`) and college placement teams (`/college/*`) with student rosters and readiness analytics |
| **Dual Persistence & Demo Mode** | Works with Supabase PostgreSQL (RLS-enabled) and atomic server-side JSON storage (`data/college_auth_store.json`), plus graceful demo fallback when keys are omitted |

> **Note on Legacy Routes:** Candidate `/jobs` and `/applications` routes intentionally redirect to `/dashboard` in the current release while the recruiter portal retains job posting management (`/recruiter/jobs`).

---

## Architecture

```mermaid
flowchart LR
    U[Candidate / Recruiter / College Admin] --> NEXT[Next.js 16 App Router + React 19]
    NEXT --> API[Next.js Route Handlers /api/*]
    API --> AUTH[College Auth Store + Supabase Auth/RLS]
    API --> GEM[Google Gemini API]
    API --> GH[GitHub REST API]
    NEXT <--> LK[LiveKit Cloud WebRTC]
    LK <--> AGENT[Python LiveKit Interview Agent]
    AGENT --> GEM
```

```text
SkillMart-AI/
├── src/
│   ├── app/
│   │   ├── (marketing)/         # Public landing, features, solutions, pricing pages
│   │   ├── (auth)/              # Login, signup, OTP verification, password reset
│   │   ├── (candidate)/         # Dashboard, interviews, resume analyzer, skills, portfolio, learn
│   │   ├── (recruiter)/         # Recruiter dashboard, job postings, applicant pipeline
│   │   ├── (college)/           # College placement dashboard, student roster, analytics
│   │   ├── admin/               # Admin overview dashboard
│   │   └── api/                 # Server-side Route Handlers (auth, interview, resume, github, college)
│   ├── components/              # Reusable UI primitives (Card, Badge, Progress) & layout shell
│   ├── lib/                     # Gemini client with model fallback, Supabase helpers, email & auth stores
│   ├── types/                   # TypeScript domain definitions
│   └── __tests__/               # Vitest unit test suites (api-routes, college-auth, schemas, utils)
├── agent/                       # Python LiveKit interview agent (pyproject.toml, src/main.py)
├── scripts/                     # Supabase migration & verification utilities
├── supabase/migrations/         # PostgreSQL schema & RLS policies
└── .github/workflows/ci.yml     # CI pipeline: type-check, lint, Vitest, Next.js build, Python agent check
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend Framework** | Next.js 16 (App Router), React 19, TypeScript 5 |
| **Styling & UI** | Tailwind CSS v4, Lucide Icons, Recharts |
| **Forms & Validation** | React Hook Form, Zod v4 |
| **AI & Real-Time Media** | Google Gemini (`@google/generative-ai`), LiveKit (`livekit-client`, `livekit-server-sdk`, Python `livekit-agents`) |
| **Database & Storage** | Supabase (PostgreSQL + RLS + Private Storage) + Atomic JSON store |
| **Document Parsing & Email** | `pdf-parse`, `pdfjs-dist`, `mammoth`, `nodemailer` |
| **Testing & CI/CD** | Vitest, ESLint, GitHub Actions, Vercel |

---

## Getting Started

### Prerequisites

- **Node.js** 22+
- **Python** 3.11+ (for the LiveKit voice agent)
- Optional for full cloud mode: [Supabase](https://supabase.com), [LiveKit Cloud](https://livekit.io), and [Google AI Studio](https://aistudio.google.com/) API keys

### 1. Clone & Install

```bash
git clone https://github.com/Manoj3626/SkillMart-AI.git
cd SkillMart-AI
npm install
```

### 2. Configure Environment Variables

```bash
cp .env.example .env.local
```

Leave external keys empty to explore the UI in **demo mode**, or populate `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `LIVEKIT_*`, and `AI_API_KEY` for live persistence and AI responses.

### 3. Database Setup

Run the SQL migrations in `supabase/migrations/` (`001_initial_schema.sql` and `002_college_auth_schema.sql`) inside your Supabase SQL Editor and create a private storage bucket named `resumes`. See [`DATABASE_SETUP.md`](./DATABASE_SETUP.md) for detailed architecture and verification steps.

### 4. Run the Web Application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Run the Python Voice Agent (Optional)

```bash
cd agent
cp .env.example .env
pip install -e .
python -m src.main dev
```

---

## Verification & Quality Checks

```bash
npm run type-check   # TypeScript verification
npm run lint         # ESLint check
npm run test         # Vitest unit tests (api-routes, college-auth, schemas, utils)
npm run build        # Production Next.js build
```

---

## Security Practices

- Server-only secrets (`SUPABASE_SERVICE_ROLE_KEY`, `AUTH_SECRET`) are never exposed to client bundles.
- LiveKit room tokens are minted server-side and scoped per session.
- Uploaded resumes reside in a private Supabase bucket with Row Level Security (RLS) isolating user records.
- Passwords use per-user salted `scrypt` hashes, and OTP challenges use HMAC-SHA256 verification.
