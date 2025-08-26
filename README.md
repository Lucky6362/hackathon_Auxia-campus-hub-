# Campus Hub — Final (Auth, Roles, Uploads, SSE, RAG, Docker)

## Run with Docker (recommended)
```bash
cd campus-hub-final
# export your OpenAI key first (optional for /ask)
export OPENAI_API_KEY=sk-...      # Linux/macOS
# PowerShell: $env:OPENAI_API_KEY="sk-..."
docker compose up --build
```
Open **http://localhost:8080**.

- API: http://localhost:8000
- Web UI: http://localhost:8080
- Web proxies `/api` and `/uploads` to the API

Default users (create via API signup or run local seed):
- admin: `admin@campus.local` / `admin123`
- student: `student@campus.local` / `student123`

## Local (without Docker)
See `server/README.md` and `client/README.md`.

## Features
- JWT auth with roles (admin/student)
- Notices & Lost+Found CRUD (admin post for notices)
- File uploads with image previews
- Search across notices & lost+found
- OpenAI-backed RAG (`/ask`) over notice context
- Realtime events via SSE (`/events`)
- Docker Compose: Postgres + API + nginx web
