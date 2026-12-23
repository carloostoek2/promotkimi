# PromptVault (promotkimi)

Sistema de Repositorio de Prompts con Análisis Automático mediante IA

## 📦 Estado actual: contenedores (verificado 2026-12-19)

La producción de `promotkimi` corre en **Docker Compose** en el servidor local, no en Railway:

- **Stack (fuente de verdad):** `/home/ubuntu/stacks/promotkimi/compose.yaml`; repo: `/home/ubuntu/repos/promotkimi` (rama `main`).
- **URL pública:** `https://kimi.srtak.ink` vía `cloudflared-edge` (Cloudflare Tunnel).
- **Contenedores:** `promotkimi-postgres`, `promotkimi-redis`, `promotkimi-migrate` (one-shot), `promotkimi-api` y `promotkimi-web`; `web` también escucha en `127.0.0.1:8082` para smoke local.
- **Datos:** volumen `pgdata` para PostgreSQL, volumen `redisdata` para Redis y bind mount `/home/ubuntu/data/promotkimi/uploads:/app/uploads` para archivos; base restaurada desde Railway el 2026-12-14 (129 prompts, 356 versiones).
- **Secretos:** montados como Docker Compose secrets en `/run/secrets` desde `/home/ubuntu/stacks/promotkimi/secrets/`; `.env` y `app.env` solo contienen configuración no sensible.
- **Operación y despliegue:** `stackctl`, `deploy.sh` y auto-deploy por merge del PR de release a `main` (Komodo). Los cambios entran por PR a `dev` (rama propia desde `dev`, ver `/home/ubuntu/stacks/FLUJO_RAMAS.md`); el merge a `main` dispara el despliegue en producción, así que deja el repo limpio antes de empujar.
- **Railway:** quedó **detenido como respaldo frío** desde el 2026-12-14; no es el entorno actual.

Detalle completo (servicios, límites, redes, datos, migraciones, respaldos, restauración, rollback, validaciones y reglas de seguridad): [docs/CONTENEDORES.md](docs/CONTENEDORES.md).

## 🚀 Características

- ✅ Crear prompts con análisis automático IA (DeepSeek)
- ✅ Crear prompts sin análisis (modo manual)
- ✅ Editar prompts y metadata
- ✅ Eliminar prompts
- ✅ Copiar prompts al portapapeles
- ✅ Subir imágenes de ejemplo
- ✅ Categorización automática (Imagen, Video, Texto, Audio)
- ✅ Sistema de tags inteligente
- ✅ Búsqueda full-text y filtros
- ✅ Favoritos
- ✅ Vista de tarjetas mobile-first
- ✅ Modales para creación y detalle
- ✅ Notificaciones toast

## 🏗️ Arquitectura

```
Frontend (React + TypeScript + Vite)
    ↓
Backend (Node.js + Express + TypeScript)
    ↓
PostgreSQL + Redis + File Storage
    ↓
DeepSeek API (Análisis IA)
```

## 🛠️ Stack Tecnológico

### Frontend
- React 18 + TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Zustand (state management)

### Backend
- Node.js 20 + Express + TypeScript
- Prisma ORM
- BullMQ (background jobs)
- Sharp (image processing)

### Infraestructura
- PostgreSQL (en producción, imagen `postgres-ssl` 18 fijada por digest; 15+ en desarrollo local)
- Redis (en producción, imagen 8.2 fijada por digest; 7+ en desarrollo local)
- Docker Compose en `/home/ubuntu/stacks/promotkimi` (Railway solo como legado detenido)

## 🚀 Deployment (histórico: Railway, ya no se usa)

El despliegue anterior en **Railway** quedó **detenido como respaldo frío** el 2026-12-14 y su auto-deploy se desactivó el 2026-12-15. **No uses Railway para producción.**

El entorno actual de producción son contenedores Docker Compose en `/home/ubuntu/stacks/promotkimi`; consulta [docs/CONTENEDORES.md](docs/CONTENEDORES.md). El archivo `railway.yaml` se conserva solo como legado y el detalle del corte está en `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md`.

## 🖥️ Desarrollo Local (solo desarrollo; no es producción)

> **Esta sección es solo para desarrollo local.** La aplicación en producción corre en contenedores Docker Compose (ver [docs/CONTENEDORES.md](docs/CONTENEDORES.md)); estos pasos levantan Vite y el backend con `npm` desde el repo y no modifican producción.

### Requisitos
- Node.js 20+
- PostgreSQL 15+
- Redis 7+

### 1. Clonar y instalar

```bash
git clone <repo-url>
cd promotkimi

# Instalar dependencias del frontend
npm install

# Instalar dependencias del backend
cd backend
npm install
cd ..
```

### 2. Configurar variables de entorno

```bash
# Backend
cp backend/.env.example backend/.env
# Editar backend/.env con tus credenciales

# Frontend
cp .env.example .env
# Editar .env con la URL del backend
```

### 3. Iniciar servicios

```bash
# Terminal 1: PostgreSQL y Redis
# Asegúrate de tener PostgreSQL y Redis corriendo

# Terminal 2: Backend
cd backend
npm run dev

# Terminal 3: Frontend
npm run dev
```

### 4. Acceder

- Frontend: http://localhost:5173
- Backend API: http://localhost:3001

## 📁 Estructura del Proyecto

```
promptvault/
├── src/                    # Frontend React
│   ├── components/         # Componentes UI
│   ├── stores/            # Zustand stores
│   ├── services/          # API services
│   ├── types/             # TypeScript types
│   └── ...
├── backend/               # Backend Express
│   ├── src/
│   │   ├── controllers/   # Route handlers
│   │   ├── services/      # Business logic
│   │   ├── routes/        # API routes
│   │   ├── workers/       # BullMQ workers
│   │   └── ...
│   ├── prisma/            # Database schema
│   └── ...
├── dist/                  # Frontend build output
└── ...
```

## 📚 API Endpoints

### Prompts
- `GET /api/prompts` - Listar prompts
- `POST /api/prompts` - Crear prompt
- `GET /api/prompts/:id` - Obtener prompt
- `PUT /api/prompts/:id` - Actualizar prompt
- `DELETE /api/prompts/:id` - Eliminar prompt
- `POST /api/prompts/:id/favorite` - Toggle favorito
- `POST /api/prompts/:id/image` - Actualizar imagen

### Tags
- `GET /api/tags` - Listar tags
- `GET /api/tags/suggest?q=query` - Sugerencias de tags

## 📝 Licencia

MIT
# promotkimi
