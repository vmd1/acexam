# Acexam

A free AI-powered exam revision platform for UK students. Students practice
real AQA/Edexcel/OCR past-paper questions on an exam-paper-style canvas and
get instant, mark-scheme-accurate AI feedback — no subscriptions, no paywalls.

See plan.md (project wiki) for the full product spec (ingestion pipeline,
marking DSL, misconception tracking, etc.) and [CLAUDE.md](CLAUDE.md) for a
map of the codebase's architecture.

## Quickstart (Docker)

```bash
cp backend/.env.example .env   # then set MINIO_ROOT_USER / MINIO_ROOT_PASSWORD at minimum
docker compose up --build
```

Add `127.0.0.1 acexam.localhost` to `/etc/hosts`, then visit
`http://acexam.localhost`. The API is served under `http://acexam.localhost/api`.

Services: `postgres` (5432), `redis` (6379), `minio` (S3-compatible storage,
routed via Traefik), `traefik` (80, reverse proxy + internal marking-server
routing), `backend` (2 replicas, bind-mounted, `--reload`-friendly), `frontend`
(Vite dev server, bind-mounted). Migrations and dev seed data run
automatically on backend startup.

Backend environment variables (`JWT_SECRET`, `GEMINI_API_KEY`,
`OPENAI_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`, `SEED_ADMIN_EMAIL/PASSWORD`,
`MINIO_ROOT_USER/PASSWORD`, `S3_BUCKET`, `TRAEFIK_INTERNAL_TOKEN`) are set in
[docker-compose.yml](docker-compose.yml) and overridable via a root `.env`.
None of these have insecure defaults for anything beyond local dev — see the
`:?` guards in the compose file for values you must set yourself.
