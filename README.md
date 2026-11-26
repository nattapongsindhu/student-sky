<div align="center">

# ✈️ Student Sky · GCC Aviation & Pilot Training Operations

<p align="center">
  <strong>Academic & Flight Training Operations Dashboard for Glendale Community College (GCC)</strong><br />
  FAA Part 141 Pathway · Associate of Science in Pilot Training
</p>

[![Live Demo](https://img.shields.io/badge/Live_Demo-student--sky.vercel.app-0284c7?style=for-the-badge&logo=vercel&logoColor=white)](https://student-sky.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js_16-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript_5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Upstash Redis](https://img.shields.io/badge/Upstash_Redis-00E599?style=for-the-badge&logo=redis&logoColor=white)](https://upstash.com/)
[![GCC Canvas LMS](https://img.shields.io/badge/GCC_Canvas_LMS-E72429?style=for-the-badge&logo=instructure&logoColor=white)](https://glendale.instructure.com)

<br />

[🌐 **Visit Live Application**](https://student-sky.vercel.app) • [📖 Documentation](#-table-of-contents) • [🚀 Quick Start](#-quick-setup--local-development)

</div>

---

## 📖 Table of Contents
- [🌟 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🔒 System Isolation & Blast Radius Guarantee](#-system-isolation--blast-radius-guarantee)
- [🛠️ Tech Stack & Architecture](#️-tech-stack--architecture)
- [📋 7-Term Aviation Curriculum & Course Structure](#-7-term-aviation-curriculum--course-structure)
- [🚀 Quick Setup & Local Development](#-quick-setup--local-development)
  - [1. Clone Repository](#1-clone-repository)
  - [2. Environment Variables](#2-environment-variables)
  - [3. Supabase Database Setup](#3-supabase-database-setup)
  - [4. GCC Canvas LMS Token](#4-gcc-canvas-lms-token)
  - [5. Run Development Server](#5-run-development-server)
- [⚙️ Vercel Deployment & Cron Synchronization](#️-vercel-deployment--cron-synchronization)

---

## 🌟 Overview

**Student Sky** is a dedicated academic and flight training operations system engineered for the **Associate of Science in Pilot Training** program at **Glendale Community College (GCC)**, following the **FAA Part 141 Pathway**.

It serves as the central command cockpit for aviation students, instructors, and academic flight operations—seamlessly integrating live course data from the **GCC Canvas LMS**, computing real-time academic risk priority vectors, tracking flight lab logs, and synchronizing automated state daily via secure background jobs.

---

## ✨ Key Features

- **🎯 Real-Time Academic Cockpit:** Centralized dashboard tracking active aviation courses, lecture modules, lab schedules, and flight training progression.
- **⚡ Automated Canvas LMS Synchronization:** Bidirectional synchronization with Glendale Community College Canvas LMS (`/api/v1/courses`, `/api/v1/assignments`, `/api/v1/announcements`) scheduled daily at **06:00 AM PST** via Vercel Cron.
- **🎛️ Manual Sync Console & Telemetry:** On-demand manual sync panel with real-time log streaming, rate-limit protection (via Upstash Redis), and granular sync status tracking.
- **🧠 Deterministic Risk & Priority Engine:** Multi-factor urgency and risk scoring system analyzing deadlines, submission status, weight distributions, and flight lab milestones.
- **📝 Flight Lab Logs & Coursework Notes:** Full tracking capabilities for flight simulator logs, pre-flight inspection notes, and ground school coursework submissions.
- **🛡️ Enterprise-Grade Security & Authentication:** Role-based access control, Row Level Security (RLS) on PostgreSQL, encrypted environment credentials, and protected cron endpoints via shared bearer secrets.
- **📱 Responsive High-Contrast Aviation UI:** Crafted with Tailwind CSS and Lucide Icons, optimized for iPad, tablet electronic flight bags (EFB), and desktop cockpits.

---

## 🔒 System Isolation & Blast Radius Guarantee

To maintain strict operational compliance and data integrity across distinct academic tracks:

* **Repository Isolation:** `student-sky` operates completely independently from other academic dashboards.
* **Database Sandboxing:** Dedicated Supabase PostgreSQL instance with zero cross-tenant data sharing or overlapping foreign keys.
* **Exclusive Canvas Scope:** Hard-scoped exclusively to Glendale Community College (`https://glendale.instructure.com`).
* **Independent Secrets:** Dedicated API tokens, service role keys, and Upstash Redis clusters.

---

## 🛠️ Tech Stack & Architecture

```mermaid
graph TD
    Client["Next.js 16 App Router\n(React 19 + Tailwind CSS)"]
    API["Route Handlers\n(/api/sync, /api/cron, /api/assignments)"]
    Canvas["GCC Canvas LMS API\n(glendale.instructure.com)"]
    Supabase[("Supabase PostgreSQL\n(Row Level Security + Realtime)")]
    Redis["Upstash Redis\n(Rate Limiting)"]
    Cron["Vercel Cron Engine\n(Daily at 06:00 AM PST)"]

    Client -->|User Interactions & Forms| API
    Cron -->|Authorized Trigger (CRON_SECRET)| API
    API -->|Sync Fetch & Ingestion| Canvas
    API -->|Rate Limiting Check| Redis
    API -->|Persist Logs, Courses, Assignments| Supabase
    Supabase -->|Serve Clean Academic State| Client
```

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | [Next.js 16 (App Router)](https://nextjs.org/) + [React 19](https://react.dev/) | High-performance React server and client components |
| **Styling** | [Tailwind CSS 4](https://tailwindcss.com/) + [Lucide Icons](https://lucide.dev/) | Modern utility-first styling with sleek dark-mode aesthetics |
| **Backend** | Next.js API Route Handlers | Serverless endpoints for synchronization, auth, and state manipulation |
| **Database** | [Supabase](https://supabase.com/) (PostgreSQL) | Managed database with strict Row Level Security (RLS) |
| **Rate Limiter** | [Upstash Redis](https://upstash.com/) | Edge-compatible sliding window rate limiter |
| **Integration** | GCC Canvas LMS REST API | Automated course, assignment, and announcement harvesting |
| **Scheduling** | [Vercel Cron](https://vercel.com/docs/cron-jobs) | Scheduled daily execution at 06:00 AM PST (14:00 UTC) |
| **Testing** | [Vitest](https://vitest.dev/) | Unit testing framework for risk and validation engines |

---

## 📋 7-Term Aviation Curriculum & Course Structure

The platform models GCC's full FAA Part 141 commercial and private pilot syllabus:

1. **Term 1 (Foundations):** Private Pilot Ground School (Aviation Regulations, Aerodynamics, Meteorology)
2. **Term 2 (Private Pilot Lab):** Flight Simulator Training, Solo Flight Preparation & Dual Cross-Country
3. **Term 3 (Instrument Rating Ground):** IFR Navigation, Flight Instruments, Air Traffic Control Procedures
4. **Term 4 (Instrument Flight Lab):** Hood / Instrument Flight Training & FAA Instrument Checkride Prep
5. **Term 5 (Commercial Pilot Ground):** Advanced Systems, High Performance Aircraft, Commercial Pilot Knowledge
6. **Term 6 (Commercial Flight Lab):** Commercial Maneuvers, Complex Aircraft Endorsements, Long Cross-Country
7. **Term 7 (Multi-Engine & Capstone):** Multi-Engine Flight Operations, Crew Resource Management (CRM) & Checkride Readiness

---

## 🚀 Quick Setup & Local Development

### 1. Clone Repository

```bash
git clone https://github.com/nattapongsindhu/student-sky.git
cd student-sky
```

### 2. Environment Variables

Create `.env.local` in the project root:

```env
# Application URL
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Supabase Credentials
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key

# Upstash Redis (Rate Limiting)
UPSTASH_REDIS_REST_URL=https://your-redis-instance.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-redis-token

# GCC Canvas LMS Integration
CANVAS_BASE_URL=https://glendale.instructure.com
CANVAS_API_TOKEN=your_gcc_canvas_api_token

# Vercel Cron Secret (Bearer Authorization)
CRON_SECRET=your_secure_cron_secret_random_string
```

### 3. Supabase Database Setup

1. Create a new project in the [Supabase Dashboard](https://supabase.com/dashboard) (e.g. `student-sky`).
2. Open the **SQL Editor** and run:
   - [`supabase/schema.sql`](supabase/schema.sql) — Initializes tables (`courses`, `assignments`, `announcements`, `flight_lab_logs`, `sync_logs`) and RLS policies.
   - [`supabase/seed.sql`](supabase/seed.sql) — Seeds standard GCC Aviation Pilot Training curriculum records.

### 4. GCC Canvas LMS Token

1. Sign in to **GCC Canvas** (`https://glendale.instructure.com`).
2. Go to **Account > Settings**.
3. Under **Approved Integrations**, click **+ New Access Token**.
4. Set Purpose as `student-sky-sync` and generate your token.

### 5. Run Development Server

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to access the dashboard.

---

## ⚙️ Vercel Deployment & Cron Synchronization

1. Import the repository `nattapongsindhu/student-sky` into [Vercel](https://vercel.com).
2. Configure all environment variables in **Project Settings > Environment Variables**.
3. Deploy to production.
4. **Vercel Cron** automatically schedules background synchronization based on [`vercel.json`](vercel.json):

```json
{
  "crons": [
    {
      "path": "/api/cron/canvas-sync",
      "schedule": "0 14 * * *"
    }
  ]
}
```
*(Runs daily at 14:00 UTC / 06:00 AM PST)*.
