# Zdravko Kushev — Portfolio

Personal developer portfolio built with **Angular 17** (frontend), **Python Flask** (backend REST API), and **PostgreSQL** (database). Everything runs with a single `docker compose up` command.

---

## Project Structure

```
.
├── backend/
│   ├── app.py            # Flask REST API
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── app.component.ts        # Root shell (navbar + footer)
│   │   │   ├── app.config.ts           # Angular providers
│   │   │   ├── app.routes.ts
│   │   │   ├── services/
│   │   │   │   └── portfolio.service.ts  # HTTP service (projects, skills, contact)
│   │   │   └── components/
│   │   │       ├── hero/               # Landing section
│   │   │       ├── about/              # About section
│   │   │       ├── skills/             # Skills grid (fetched from API)
│   │   │       ├── projects/           # Project cards (fetched from API)
│   │   │       └── contact/            # Contact form (posts to API → DB)
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.css
│   ├── angular.json
│   ├── nginx.conf        # Serves Angular + proxies /api/ to backend
│   ├── proxy.conf.json   # Dev proxy (ng serve → Flask)
│   ├── tsconfig.json
│   └── Dockerfile        # Multi-stage: Node build → Nginx serve
├── compose.yml
├── .env.example
└── README.md
```

---

## Services

### 1. `frontend` — Angular 17 SPA

| | |
|---|---|
| **Image** | `zdravkokushev/portfolio-frontend:latest` |
| **Port** | `4200 → 80` |
| **Builder** | Node 20 → Nginx 1.27 |

Single-page application with four scrollable sections:
- **Hero** — name, title, and CTA links
- **About** — bio and avatar
- **Skills** — skill tags fetched from `/api/skills`
- **Projects** — project cards fetched from `/api/projects`
- **Contact** — validated form that posts to `/api/contact`

Nginx serves the compiled Angular bundle and proxies all `/api/` requests internally to the backend container — the browser never hits the Flask port directly.

### 2. `backend` — Python Flask API

| | |
|---|---|
| **Image** | `zdravkokushev/portfolio-backend:latest` |
| **Internal port** | `5000` (not exposed to host) |

REST endpoints:

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/api/projects` | Returns project list |
| `GET` | `/api/skills` | Returns skill groups |
| `POST` | `/api/contact` | Saves contact message to DB |

On startup, the backend waits for PostgreSQL and auto-creates the `messages` table.

### 3. `db` — PostgreSQL 16

| | |
|---|---|
| **Image** | `postgres:16-alpine` |
| **Port** | Internal only |

Stores contact form submissions in the `messages` table:

```sql
CREATE TABLE messages (
    id         SERIAL PRIMARY KEY,
    name       VARCHAR(120) NOT NULL,
    email      VARCHAR(200) NOT NULL,
    message    TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## Service Communication

```
Browser (port 4200)
    │
    ▼
Nginx (frontend container)
    ├── Static files → serves Angular bundle directly
    └── /api/* → proxies to → Flask (backend:5000)
                                    │
                                    ▼
                              PostgreSQL (db:5432)
```

All inter-service traffic travels on the internal Docker Compose network. Only port **4200** is exposed to the host.

---

## Build & Run

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/zdravkokushev/portfolio.git
cd portfolio

# Optional: customise DB credentials
cp .env.example .env

# Build images and start all services
docker compose up -d --build

# Open in browser
#  http://localhost:4200
```

### Useful Commands

```bash
# Stream logs from all services
docker compose logs -f

# Rebuild only the frontend after a code change
docker compose up -d --build frontend

# Stop containers (keep data)
docker compose down

# Stop containers and remove database volume
docker compose down -v
```

---

## Publishing Docker Images

```bash
docker login

# Backend
docker build -t zdravkokushev/portfolio-backend:latest ./backend
docker push zdravkokushev/portfolio-backend:latest

# Frontend
docker build -t zdravkokushev/portfolio-frontend:latest ./frontend
docker push zdravkokushev/portfolio-frontend:latest
```

Docker Hub:
- `https://hub.docker.com/r/zdravkokushev/portfolio-backend`
- `https://hub.docker.com/r/zdravkokushev/portfolio-frontend`

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DB_NAME` | `portfoliodb` | PostgreSQL database name |
| `DB_USER` | `portfoliouser` | PostgreSQL username |
| `DB_PASSWORD` | `portfoliopass` | PostgreSQL password |
