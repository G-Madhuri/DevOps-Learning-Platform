# DevLab — Cloud-Based DevOps Learning Platform

DevLab is an interactive, gamified learning platform for DevOps, SRE, and Cloud Engineers. It features real Docker-based playground labs with stateful CLI simulations, custom step-by-step validations, automated course/academy certifications, and achievements dashboards.

---

## 🚀 Architecture Overview

```
                               ┌────────────────────────────────┐
                               │          User Browser          │
                               │           (xterm.js)           │
                               └───────────────┬────────────────┘
                                               │
                                       HTTP / WebSockets
                                               │
                                               ▼
                               ┌────────────────────────────────┐
                               │        Nginx Web Proxy         │
                               │ (Reverse Proxy, Gzip, Headers) │
                               └───────┬────────────────┬───────┘
                                       │                │
                             /api /ws  │                │  / (Frontend)
                                       ▼                ▼
                               ┌───────────────┐┌───────────────┐
                               │ FastAPI App   ││ Next.js App   │
                               └───────┬───────┘└───────────────┘
                                       │
                      ┌────────────────┴────────────────┐
                      ▼                                 ▼
             ┌─────────────────┐               ┌─────────────────┐
             │ Upstash Redis   │               │ Neon PostgreSQL │
             │  (REST Cache)   │               │  (Primary DB)   │
             └─────────────────┘               └─────────────────┘
                      │                                 │
         ┌────────────┴────────────┐             ┌──────┴──────┐
         ▼                         ▼             ▼             ▼
  [Active Sessions]        [Rate Limiting] [User Accounts] [Course Progress]
```

### Key Subsystems:
1. **Interactive Workspace**: Displays lesson instructions on the left, an interactive terminal on the right (powered by `xterm.js` and WebSockets), and validation status check gates at the bottom.
2. **Stateful CLI Simulators**: When Docker or container runtime is unavailable (e.g. running in serverless or restricted clouds), the backend falls back to customized stateful command simulators:
   - `LinuxShell`, `DockerShell`, `GitShell`, `GitHubActionsShell`, `CICDShell`, `JenkinsShell`, `TerraformShell`, `AnsibleShell`, `AWSShell`, `AzureShell`, `MonitoringShell`, `ObservabilityShell`.
3. **Task Validation Engine**: Analyzes command history and simulated telemetry configurations dynamically using regular expression mappings and filesystem checking to grade task steps in real-time.
4. **Credentialing & Gamification**:
   - **Roadmap Catalog**: Orders 13 DevOps tracks into a logical beginner-to-expert roadmap.
   - **Dynamic Certificates**: Instantly generates downloadable credentials for both individual courses and full academies.
   - **Badges & Streaks**: Unlocks career specialization badges for completing learning paths, and flame milestones for daily learning streaks (3, 7, 15, 30, 50, 100, 365 days).

---

## 🛠️ Tech Stack & Dependencies

| Layer | Technology | Details |
|---|---|---|
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, xterm.js (browser terminal) | TypeScript compilation & dynamic cache sync |
| **State / Data** | TanStack Query v5, React Hook Form, Zod | Fast client-side mutations and verification checks |
| **Backend** | FastAPI, SQLAlchemy 2.0, Alembic, Docker SDK for Python, WebSockets | Async execution + multi-tenant container orchestrations |
| **Caching / Security**| Upstash Redis (REST), HTTP Rate-Limiter | 10 req/min sliding window limit for auth |
| **Proxy Gateway** | Nginx Web Server | Gzip compression & upgrade header mapping |
| **Database** | SQLite (development) / PostgreSQL (production) | DB switchable via `DATABASE_URL` driver variable |
| **Containerization** | Docker Engine, Ubuntu 24.04, Docker-in-Docker | Real terminal execution sandboxes |

---

## 📂 Folder Structure

```
DevLab/
├── nginx/                  # Nginx web server gateway config
│   └── nginx.conf          # Reverse proxy upstreams & compression settings
├── backend/                # FastAPI REST API & WebSockets
│   ├── app/
│   │   ├── api/v1/         # Route groups (auth, users, labs, labs_linux)
│   │   ├── core/           # Config settings, JWT, Upstash Redis client
│   │   ├── courses/        # Course definitions & lessons mapping
│   │   ├── db/             # Base ORM config, database seed fixtures
│   │   ├── models/         # User, LabSession, CourseProgress ORM models
│   │   └── services/       # Modular Runtimes & check validators
│   ├── alembic/            # DB migrations (course_progress table definitions)
│   └── tests/              # Pytest verification suite (76 tests passing)
├── frontend/               # Next.js 16 Web App
│   ├── app/                # App Router pages (/dashboard, /labs, /achievements, /certificates)
│   ├── components/         # Reusable layouts & CourseViewer component
│   └── services/           # Axios API connectors
├── docker-compose.yml      # Orchestrates all multi-container services
```

---

## ⚙️ Environment Variables

The following parameters must be declared inside `.env` configurations:

```env
DATABASE_URL=postgresql://your_user:your_password@your_host:5432/your_db?sslmode=require
JWT_SECRET=your_jwt_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
NEXT_PUBLIC_API_URL=http://localhost:80/api/v1
UPSTASH_REDIS_REST_URL=https://your-upstash-redis-db.upstash.io
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_rest_token_here
```

---

## 🚀 Local Development Setup

### Option 1: Docker Compose (All Services)

```bash
# Start all database, caching, web server gateway, and client services
docker-compose up --build

# Access the platform at http://localhost
```

### Option 2: Local Run (Manual Launch)

#### Caching (Redis)
Ensure `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are set in `.env` inside the `backend` folder. If they are empty, the app will run with a resilient in-memory rate-limiter and cache.

#### Backend
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate         # Windows
# source venv/bin/activate      # macOS/Linux

pip install -r requirements.txt
python app/db/seed.py
uvicorn app.main:app --reload --port 8000
```

#### Frontend
```bash
cd frontend
npm install
npm run dev                     # Accessible at http://localhost:3000
```

---

## 🧪 Running Integration Tests

To run the complete Pytest integration suite containing all 76 validation test cases:

```bash
cd backend
.\venv\Scripts\python -m pytest
```

---

## 📘 Reusable Academy Architecture

DevLab follows a clean, decoupled **Academy → Courses → Lessons → Interactive Labs → Capstone → Certificate** hierarchy. 

### 1. Beginner Roadmap Sequence
Catalog tracks are ordered by default in the catalog catalog layout to help guide beginners step-by-step:
1. **Linux** (Shell foundations)
2. **Git** (Version control)
3. **Docker** (Container packaging)
4. **CI/CD** (Automated pipelines)
5. **GitHub Actions** (Modern workflows)
6. **Jenkins** (Continuous integration)
7. **Ansible** (Config automation)
8. **Terraform** (IaC code)
9. **AWS** (Cloud infrastructures)
10. **Azure** (Cloud infrastructures)
11. **Kubernetes** (Orchestration clusters)
12. **Monitoring** (Metrics tracking)
13. **Observability** (Logs/traces)

### 2. Custom Specialization Badges
The **Achievements** tab showcases credentials earned by completing specialized tracks:
- **Roadmap Badges**: Awarded for completing DevOps Beginner, Cloud Engineer, AWS Cloud Engineer, SRE, Platform Engineer, etc.
- **Streak Badges**: Tracks daily grinds at milestones of 3, 7, 15, 30, 50, 100, and 365 days.

---

## 📄 License

MIT © DevLab Team
