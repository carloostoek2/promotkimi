# CLAUDE.md

## Flujo de ramas (obligatorio)

Doc completo: `/home/ubuntu/stacks/FLUJO_RAMAS.md`.

- `dev` es la rama de integración. Cada cambio va en su propia rama desde `dev`
  (`feat/…`, `fix/…`, `docs/…`, `chore/…`, `refactor/…`), commit convencional,
  push de ESA rama y PR contra `dev` (squash merge).
- Prohibido pushear directo a `dev` o a `main`: GitHub lo rechaza (rama protegida)
  y el hook local `pre-push` lo bloquea. No trabajes en `main`.
- `main` es producción: solo entra por PR `dev` → `main` (release, merge commit);
  ese merge dispara el auto-deploy. Hotfix: rama desde `main`, PR a `main`, y
  back-merge a `dev`.
- Antes de mergear un PR: revisión registrada en el PR con veredicto y tests en
  verde. Herramientas: `scripts/nueva-rama.sh`, `scripts/cerrar-pr.sh` en
  `/home/ubuntu/stacks/scripts/`.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PromptVault is a prompt repository system with automatic AI analysis via DeepSeek API. It stores prompts with metadata, categories, and tags, supports image uploads with thumbnail generation, and provides full-text search.

## Tech Stack

- **Frontend**: React 18 + TypeScript + Vite + Tailwind CSS + shadcn/ui + Zustand
- **Backend**: Node.js 20 + Express + TypeScript + Prisma ORM + BullMQ (job queue) + Sharp (image processing)
- **Database**: PostgreSQL (en producción, imagen `postgres-ssl` 18 fijada por digest; 15+ en desarrollo local)
- **Cache/Jobs**: Redis (en producción, imagen 8.2 fijada por digest; 7+ en desarrollo local)
- **Deployment**: Docker Compose en `/home/ubuntu/stacks/promotkimi` (producción en contenedores; ver [docs/CONTENEDORES.md](docs/CONTENEDORES.md)). Railway quedó detenido como respaldo frío y no es el entorno actual.

## Entorno y operación en contenedores (producción)

El código de este repo se despliega en producción con Docker Compose desde el stack `/home/ubuntu/stacks/promotkimi` (la fuente de verdad es `/home/ubuntu/stacks/promotkimi/compose.yaml`). El repo local es `/home/ubuntu/repos/promotkimi`, rama `main`.

- **URL pública:** `https://kimi.srtak.ink` vía `cloudflared-edge` (Cloudflare Tunnel). `promotkimi-web` también escucha en `127.0.0.1:8082` para smoke local; `api`, `postgres` y `redis` no publican puertos en el host.
- **Servicios:** `promotkimi-postgres` (volumen `pgdata`), `promotkimi-redis` (volumen `redisdata`), `promotkimi-migrate` (one-shot `prisma db push --skip-generate`), `promotkimi-api` (`:3001` interno) y `promotkimi-web` (nginx `:80` interno; red `edge` con alias `promotkimi-web`).
- **Datos:** uploads en el bind mount `/home/ubuntu/data/promotkimi/uploads:/app/uploads`; base restaurada desde Railway el 2026-12-14 (129 prompts, 356 versiones).
- **Secretos:** viven en `/home/ubuntu/stacks/promotkimi/secrets/` (700/600) y se montan como Docker Compose secrets en `/run/secrets` (`DATABASE_URL`, `REDIS_URL`, `DEEPSEEK_API_KEY`, `postgres_password`, `redis_password`, `redis.conf`); `entrypoint.sh` exporta los tres primeros. No leas, imprimas ni cites `.env`, `app.env` ni `secrets/`.
- **Operación (solo lectura):** `/home/ubuntu/stacks/scripts/stackctl list`, `... ps promotkimi`, `... health promotkimi`, `... logs promotkimi [servicio]`. Si tu sesión no tiene el grupo `docker` activo, el wrapper reejecuta con `sg docker` o puedes usar `sg docker -c '...'`.
- **Despliegue y auto-deploy:** `/home/ubuntu/stacks/scripts/deploy.sh promotkimi [--tag <version>] [--skip-build] [--dry-run]` requiere aprobación explícita. Un push a `main` dispara GitHub webhook → Komodo Action `autodeploy` → `/home/ubuntu/stacks/scripts/autodeploy.sh promotkimi` → `deploy.sh`. Los cambios entran por PR a `dev` y llegan a `main` con el PR de release `dev` → `main` (ver «Flujo de ramas»); ese merge dispara el auto-deploy en producción, así que deja el repo limpio antes de empujar. Para pausar el auto-deploy edita `ENABLED_STACKS` en `/home/ubuntu/stacks/scripts/autodeploy.conf`.
- **Prohibido:** `docker compose down`, `down -v`, `docker volume rm`, `docker rm -f`, `prune`, borrar volúmenes, bases o respaldos, tocar `cloudflared-edge` y mutar producción sin aprobación. Las migraciones Prisma son one-way: el rollback de imagen no revierte esquema ni datos.
- **Validaciones:** `/home/ubuntu/stacks/scripts/check-all.sh`. El detalle completo (límites, redes, backups, restauración, rollback y reglas) está en [docs/CONTENEDORES.md](docs/CONTENEDORES.md) y en `/home/ubuntu/stacks/AGENTS.md`.

Railway no es el entorno actual: sus deployments están detenidos como respaldo frío y el auto-deploy se desactivó el 2026-12-15; `railway.yaml` se conserva solo como legado.

## Comandos comunes (desarrollo local)

Los comandos siguientes son solo para desarrollo local desde este repo; no reemplazan el runtime de contenedores de producción (consulta [docs/CONTENEDORES.md](docs/CONTENEDORES.md)).

```bash
# Iniciar el stack completo en desarrollo (requiere PostgreSQL y Redis locales)
npm run dev

# Construir frontend
npm run build

# Construir backend
npm run build:backend

# Migraciones de esquema en desarrollo (desde backend/)
# En producción las aplica el contenedor one-shot migrate con `prisma db push --skip-generate`
cd backend && npx prisma migrate dev --name <name>
cd backend && npx prisma generate

# Prisma Studio (editor visual de la base)
cd backend && npx prisma studio

# Tests y validaciones de desarrollo
cd backend && npm test
cd backend && npx tsc --noEmit
npm run lint
```

## Architecture

```
src/                          # Frontend React app
├── components/prompts/       # Prompt-specific components (CreateModal, DetailModal, PromptCard, PromptGrid)
├── stores/                   # Zustand stores (promptStore, uiStore)
├── services/api.ts           # API client for backend calls
└── types/                    # TypeScript definitions

backend/src/                  # Express API
├── controllers/              # Route handlers (prompt, tag)
├── routes/                  # API route definitions
├── services/                # Business logic (AI analysis, image processing)
├── workers/                 # BullMQ workers for async job processing
├── config/queue.ts          # Redis queue configuration
└── app.ts                   # Express app setup

backend/prisma/schema.prisma  # Database schema (Prompt, Tag, PromptTag, AnalysisJob)
```

## API Routes

- `GET /api/prompts` - List prompts (supports `?category=`, `?search=`, `?isFavorite=true`, `?intent=`, `?target=`, `?inputMode=`, `?preservation=`). Invalid enum query params return 400.
- `POST /api/prompts` - Create prompt
- `GET/PUT/DELETE /api/prompts/:id` - CRUD operations
- `POST /api/prompts/:id/favorite` - Toggle favorite
- `POST /api/prompts/:id/image` - Upload image
- `GET /api/tags` - List all tags
- `GET /api/tags/suggest?q=` - Tag suggestions

## Key Integrations

- **DeepSeek**: AI-powered prompt analysis. Configure `DEEPSEEK_API_KEY` and `DEEPSEEK_MODEL` in backend `.env`
- **Redis**: Powers the BullMQ job queue for async AI analysis tasks
- **Sharp**: Generates thumbnails for uploaded prompt images

## Database Schema

Core entities:
- **Prompt**: Stores prompt content, category, metadata, AI analysis results, image URLs
- **Tag**: User-defined tags with usage count
- **PromptTag**: Many-to-many join table
- **AnalysisJob**: Tracks async AI analysis jobs (status, attempts, result)

## Environment Variables

> Nota de producción: en contenedores, `DATABASE_URL`, `REDIS_URL` y `DEEPSEEK_API_KEY` se montan como secretos en `/run/secrets` y `entrypoint.sh` los exporta; `.env` y `app.env` del stack solo contienen configuración no sensible. Lo siguiente aplica a desarrollo local (`backend/.env` y `.env` de la raíz).

Frontend (`.env`):
- `VITE_API_URL` - Backend API URL (default: http://localhost:3001)

Backend (`backend/.env`):
- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection string
- `DEEPSEEK_API_KEY` - DeepSeek API key (https://platform.deepseek.com)
- `DEEPSEEK_MODEL` - Model to use (default: deepseek-v4-flash; legacy deepseek-chat deprecated 2026-07-24)
- `PORT` - Server port (default: 3001)
- `WEB_URL` - Frontend URL for CORS
- `UPLOAD_DIR` - Upload directory path