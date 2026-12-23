# Contenedores y operación de promotkimi

**Estado verificado:** 2026-12-19  
**Stack (fuente de verdad):** `/home/ubuntu/stacks/promotkimi/` (`compose.yaml`)  
**Repositorio:** `/home/ubuntu/repos/promotkimi` (rama `main`)  
**URL pública:** `https://kimi.srtak.ink`

`promotkimi` corre en producción con **Docker Compose** en el servidor local. La fuente de verdad de servicios, redes, volúmenes y secretos es `/home/ubuntu/stacks/promotkimi/compose.yaml`; este documento resume cómo está armado y cómo trabajarlo sin hacer mutaciones manuales en producción sin aprobación.

Al 2026-12-19, `stackctl health promotkimi` reportó `health: OK`: `postgres`, `redis`, `api` y `web` en `healthy`, y `migrate` en `exited (0)`. La etiqueta de imágenes en ejecución era `20261215-e101577`.

## 1. Servicios, contenedores, imágenes y límites

| Servicio | Contenedor | Imagen | Límites (RAM / swap / CPU / PIDs) | Puertos | Notas |
| --- | --- | --- | --- | --- | --- |
| `postgres` | `promotkimi-postgres` | `ghcr.io/railwayapp-templates/postgres-ssl@sha256:503144c92a2c5787079f7052209391935ea773b679009a2486401dff8af9997b` | 256m / 256m / 0.5 / 128 | `5432/tcp` solo en red interna; sin publicar | `restart: unless-stopped`; healthcheck `pg_isready`; volumen `pgdata`; `POSTGRES_PASSWORD_FILE=/run/secrets/postgres_password` |
| `redis` | `promotkimi-redis` | `redis@sha256:c2f846a0f0768d6b8049518442de3de14b71e07e12a1450fcb2573602ac0dcf3` | 96m / 96m / 0.25 / 128 | `6379/tcp` solo en red interna; sin publicar | `restart: unless-stopped`; arranca con `/run/secrets/redis.conf`; healthcheck con `redis_password`; volumen `redisdata` |
| `migrate` | `promotkimi-migrate` | `promotkimi-api:${IMAGE_TAG:-local}` | 512m / 512m / 0.75 / 256 | ninguno | One-shot; `restart: "no"`; ejecuta `./node_modules/.bin/prisma db push --skip-generate`; debe terminar `Exited (0)` |
| `api` | `promotkimi-api` | `promotkimi-api:${IMAGE_TAG:-local}` | 512m / 512m / 0.75 / 256 | `3001/tcp` solo en red interna; sin publicar | `restart: unless-stopped`; `node dist/app.js`; healthcheck HTTP a `/health`; bind mount de uploads |
| `web` | `promotkimi-web` | `promotkimi-web:${IMAGE_TAG:-local}` | 64m / 64m / 0.25 / 128 | `127.0.0.1:8082->80/tcp` (solo loopback) y `80/tcp` interno | `restart: unless-stopped`; nginx; healthcheck a `/ping`; red `edge` con alias `promotkimi-web` |

Detalles comunes:

- Todos los servicios usan `security_opt: no-new-privileges:true` y logging `json-file` con `max-size: 10m` y `max-file: 3`.
- `migrate`, `api` y `web` usan `init: true`.
- `api` depende de `postgres` y `redis` en `service_healthy` y de `migrate` en `service_completed_successfully`. `web` depende de `api` en `service_healthy`. `migrate` depende de `postgres` y `redis` en `service_healthy`.
- Las imágenes de app se construyen desde el repo: `backend/Dockerfile` (multi-stage `node:20-slim`, usuario no root `app` uid/gid 1000, incluye Prisma CLI para `migrate`) y `Dockerfile.web` (build Vite + `nginx:alpine` no root). Las imágenes base están fijadas por digest en `/home/ubuntu/stacks/base-images.txt`; nunca se usa `:latest` sin digest.
- `image: <app>:${IMAGE_TAG:-local}`: sin `IMAGE_TAG`, Compose usa `:local`. `deploy.sh` etiqueta con `YYYYMMDD-<shortsha>` (o `--tag`) y actualiza `:local` a la última versión sana; `migrate` comparte exactamente la etiqueta de `api`.

## 2. Redes y exposición pública

- Red interna propia: `promotkimi_net` (driver bridge). Solo `api`, `web`, `postgres`, `redis` y `migrate` pertenecen a ella.
- Red externa `edge`: únicamente `web` está conectado, con alias `promotkimi-web`. `postgres`, `redis` y `api` nunca se conectan a `edge`.
- Exposición pública: `https://kimi.srtak.ink` → `http://promotkimi-web:80` mediante el túnel de Cloudflare `srtak-web`, operado por el contenedor `cloudflared-edge` del stack `/home/ubuntu/stacks/edge/`. **No toques `cloudflared-edge` ni el stack `edge`** salvo lectura (`stackctl list`, `stackctl ps edge`).
- Smoke local: `http://127.0.0.1:8082` (publicado solo en `127.0.0.1`).
- `postgres`, `redis` y `api` no publican puertos en el host.
- El contenedor `web` monta `/home/ubuntu/stacks/promotkimi/nginx.local.conf` sobre `/etc/nginx/conf.d/default.conf`; esa configuración envía `/api`, `/uploads` y `/health` a `http://api:3001` y responde `ok` en `/ping`. Ese mount es el que usa producción; el `nginx.conf` horneado en la imagen conserva la configuración legada de Railway y no se usa en el stack.

## 3. Datos, volúmenes y migraciones

### Volúmenes y uploads

- `pgdata`: volumen nombrado montado en `/var/lib/postgresql/data` (con `PGDATA=/var/lib/postgresql/data/pgdata`). Contiene la base PostgreSQL.
- `redisdata`: volumen nombrado montado en `/data` para Redis.
- Uploads: bind mount `/home/ubuntu/data/promotkimi/uploads:/app/uploads`. La app corre con uid/gid 1000 (`app`). Al 2026-12-19 el directorio contenía 210 archivos.
- Los respaldos automáticos de `backup-databases.sh` cubren **solo la base de datos**; los uploads del bind mount deben respaldarse por separado (por ejemplo con copia o `rsync` del directorio, con aprobación).

### Datos restaurados desde Railway

El 2026-12-14 se restauró la información desde Railway:

- `prompts`: 129; `prompt_versions`: 356.
- Dump: `/home/ubuntu/backups/railway-2026-12-14/promotkimi-final.sql`.
- Manifiesto: `/home/ubuntu/backups/railway-2026-12-14/promotkimi-final-manifest.json`.
- Uploads: `/home/ubuntu/backups/railway-2026-12-14/promotkimi-uploads-final.tar.gz` y el directorio `promotkimi-uploads-final/`.

### Migraciones

- Esquema Prisma: `backend/prisma/schema.prisma`.
- En producción, el servicio one-shot `promotkimi-migrate` aplica el esquema con `prisma db push --skip-generate` antes de arrancar `api`. Debe terminar con código `0`.
- **Las migraciones son one-way:** el rollback automático de imagen no revierte cambios de esquema ni datos ya aplicados. Antes de un cambio que afecte el esquema o los datos, crea un respaldo y pide aprobación explícita. Si necesitas volver atrás después de una migración destructiva, la única vía segura es restaurar un respaldo verificado.

## 4. Secretos y configuración (sin valores)

- Los secretos viven en `/home/ubuntu/stacks/promotkimi/secrets/` (directorio `700`, archivos `600`) y se montan como Docker Compose secrets en `/run/secrets`:
  - `DATABASE_URL`
  - `REDIS_URL`
  - `DEEPSEEK_API_KEY`
  - `postgres_password`
  - `redis_password`
  - `redis_config` (se monta como `/run/secrets/redis.conf`)
- `postgres` usa `POSTGRES_PASSWORD_FILE=/run/secrets/postgres_password`.
- `redis` arranca con `redis-server /run/secrets/redis.conf`; su healthcheck lee `/run/secrets/redis_password` dentro del contenedor.
- `api` y `migrate` usan `/usr/local/bin/entrypoint.sh` (montado read-only desde `/home/ubuntu/stacks/promotkimi/entrypoint.sh`), que exporta `DATABASE_URL`, `REDIS_URL` y `DEEPSEEK_API_KEY` desde `/run/secrets` y luego ejecuta el comando del servicio.
- `/home/ubuntu/stacks/promotkimi/.env` y `/home/ubuntu/stacks/promotkimi/app.env` contienen solo configuración no sensible. No los leas, imprimas, copies ni cites en reportes, logs, commits o prompts externos.
- Otros archivos de configuración del stack: `nginx.local.conf` y `entrypoint.sh` (montados read-only en los contenedores) y `compose.yaml` (fuente de verdad). No edites estos archivos desde el repo de la app ni sin aprobación.

## 5. Cómo operar

Prefiere el wrapper `/home/ubuntu/stacks/scripts/stackctl` (usa rutas fijas y reejecuta con `sg docker` cuando hace falta). Si trabajas directo con Docker en una sesión sin el grupo `docker` activo, usa `sg docker -c '...'`.

### Lectura (segura)

```bash
/home/ubuntu/stacks/scripts/stackctl list
/home/ubuntu/stacks/scripts/stackctl ps promotkimi
/home/ubuntu/stacks/scripts/stackctl health promotkimi
/home/ubuntu/stacks/scripts/stackctl logs promotkimi api
/home/ubuntu/stacks/scripts/stackctl logs promotkimi web
```

- `stackctl health promotkimi` revisa estado y salud de los cinco contenedores; acepta `migrate` como `exited (0)`.
- Revisa logs sin volcar variables de entorno ni secretos.

### Operaciones mutantes (solo con aprobación explícita)

Reiniciar, levantar o detener servicios de producción requiere aprobación explícita del usuario antes de ejecutar. `stackctl` pide confirmación interactiva o `--yes`:

```bash
# Ejemplos; no los ejecutes sin aprobación
/home/ubuntu/stacks/scripts/stackctl restart promotkimi api
/home/ubuntu/stacks/scripts/stackctl restart promotkimi web
/home/ubuntu/stacks/scripts/stackctl stop promotkimi api
/home/ubuntu/stacks/scripts/stackctl up promotkimi api
```

- `stackctl` rechaza `down`, `down -v`, `rm`, `--remove-orphans`, flags desconocidos, servicios no declarados y comandos arbitrarios. No ejecuta `exec`, `run`, `build`, `pull`, `push`, `prune` ni `kill`.
- Tras cualquier operación aprobada, verifica con `stackctl ps promotkimi` y `stackctl health promotkimi`.
- No uses `docker exec` arbitrario, `kill`, `rm -rf`, ni `chmod`/`chown` masivos.

## 6. Cómo desplegar

### Despliegue versionado manual (`deploy.sh`)

```bash
/home/ubuntu/stacks/scripts/deploy.sh promotkimi [--tag <version>] [--skip-build] [--dry-run]
```

- **Requiere aprobación explícita** antes de ejecutarlo contra producción.
- Tag por defecto: `YYYYMMDD-<shortsha>` (fecha UTC + `git -C /home/ubuntu/repos/promotkimi rev-parse --short HEAD`). También puedes pasar `--tag`; el formato se valida.
- Flujo:
  1. Verifica que el stack esté sano antes de tocar nada.
  2. Crea un respaldo previo solo de la base de `promotkimi` con `/home/ubuntu/stacks/scripts/backup-databases.sh --stack promotkimi`.
  3. Construye imágenes con `IMAGE_TAG=<tag> docker compose build`.
  4. Levanta con `IMAGE_TAG=<tag> docker compose up -d` (nunca `down`/`down -v`; los volúmenes quedan intactos; Compose orquesta `migrate`).
  5. Espera a que los contenedores estén `healthy` y `migrate` termine con exit `0` (timeout `DEPLOY_TIMEOUT`, default 180 s).
  6. Corre smoke tests locales contra `http://127.0.0.1:8082`: `/ping` debe devolver `ok` y `/api/prompts` debe responder JSON con `count` entero `>= 1` (en la migración inicial eran 129 prompts).
  7. Guarda la etiqueta sana en `/home/ubuntu/stacks/promotkimi/.last_successful_tag` (`600`), actualiza `:local` a esa etiqueta y aplica retención de imágenes (últimas 3 etiquetas versionadas por repo más `:local`, `:latest` y la última sana; nunca `docker image prune -a` global).
- Logs sin secretos: `/home/ubuntu/backups/deploy/deploy-promotkimi-*.log` (directorio `700`, archivo `600`).
- `--dry-run` muestra el plan sin respaldar, construir ni levantar; `--skip-build` exige que la imagen del tag ya exista.

### Auto-deploy al hacer push

Un push a la rama `main` del repo de GitHub dispara el flujo automático:

1. GitHub webhook → Komodo Action `autodeploy` (panel `https://admon.srtak.ink`, ver `/home/ubuntu/stacks/komodo/README.md`).
2. `/home/ubuntu/stacks/scripts/autodeploy.sh promotkimi` toma un candado global con `flock`, verifica que el repo local esté en `main` y que no haya cambios sin commit en archivos versionados (`git status --porcelain --untracked-files=no`).
3. Si hay cambios locales sin commit (y el stack no está en `ALLOW_DIRTY` de `/home/ubuntu/stacks/scripts/autodeploy.conf`), **aborta sin tocar producción** y avisa por Telegram.
4. Ejecuta `git fetch` + `git merge --ff-only` (nunca `reset --hard` ni `force`). Si el `HEAD` ya fue desplegado por una corrida anterior, omite el build duplicado.
5. Ejecuta `/home/ubuntu/stacks/scripts/deploy.sh promotkimi` y avisa el resultado por Telegram.

Consecuencias importantes:

- **Cualquier push a `main` despliega en producción, y los cambios llegan a `main` por el PR de release `dev` → `main`.** Cada cambio se commitea en su propia rama desde `dev` y entra por PR a `dev` (ver `/home/ubuntu/stacks/FLUJO_RAMAS.md`); deja el repo limpio antes de empujar y no reescribas historia publicada.
- Para pausar el auto-deploy de `promotkimi`, edita `ENABLED_STACKS` en `/home/ubuntu/stacks/scripts/autodeploy.conf` (cambio fuera del repo; requiere aprobación).
- En el panel Komodo, no uses `Destroy` / `Destroy Stack` (ejecuta `docker compose down`). `Stop`/`Restart` también son mutaciones y requieren aprobación.

### Rollback y migraciones one-way

- La última versión sana queda en `/home/ubuntu/stacks/promotkimi/.last_successful_tag` (`600`).
- Si falla build, `up`, health o smoke, `deploy.sh` restaura automáticamente la etiqueta anterior con `IMAGE_TAG=<tag_anterior> docker compose up -d` (sin `down`), espera salud y smoke, y reapunta `:local`. Si no hay etiqueta anterior, intenta usar `:local` si existe; si no es posible, reporta y deja el stack como esté.
- **Las migraciones Prisma son one-way:** el rollback restaura la imagen, pero no revierte el esquema ni los datos ya migrados. Si el despliegue cambió datos o esquema de forma incompatible, primero respalda/restaura según corresponda y coordina con el usuario.
- Un rollback manual (por ejemplo `deploy.sh promotkimi --tag <tag_anterior> --skip-build`) es una operación mutante: requiere aprobación explícita, que la imagen exista y que el precheck de salud pase. No reinicies ni borres volúmenes para "limpiar".

## 7. Respaldos y restauración

### Automáticos

- `bot-backups.timer` → `bot-backups.service`: diario 03:30 UTC (`Persistent=true`, `RandomizedDelaySec=5m`) ejecuta `/home/ubuntu/stacks/scripts/backup-databases.sh`. Cubre los cinco stacks con PostgreSQL (`promotkimi`, `promptvault`, `lucienbot`, `tg-calendar`, `dianav2`).
  - Genera `/home/ubuntu/backups/scheduled/<stack>-YYYYmmddTHHMMSSZ.sql.gz` con permisos `600`, valida `gzip -t` y tamaño mínimo.
  - Retención por defecto: 14 días (configurable con `--retention-days`/`RETENTION_DAYS`); solo elimina `<stack>-*.sql.gz` de su directorio.
  - Log: `/home/ubuntu/backups/scheduled/backup.log` (`600`).
  - Copia remota opcional desactivada por defecto; no hay destino remoto configurado.
- `bot-restore-test.timer` → `bot-restore-test.service`: semanal, domingo 04:30 UTC (`Persistent=true`, `RandomizedDelaySec=10m`) ejecuta `/home/ubuntu/stacks/scripts/restore-test.sh`. Toma el dump más reciente de cada stack cubierto, levanta un Postgres temporal aislado (`--network none`, volumen temporal, contraseña aleatoria no impresa), restaura, valida tablas y filas (> 0) y limpia siempre el contenedor/volumen temporal. Sale con `0` solo si todos los stacks cubiertos restauran correctamente.
- Revisa el estado con `systemctl --user list-timers` y `journalctl --user -u bot-backups.service` o `-u bot-restore-test.service`.

### Antes de cambios manuales

Crea un respaldo `pre-ajuste` en `/home/ubuntu/backups/pre-ajuste-<fecha>/promotkimi/` siguiendo el procedimiento existente y verifica que haya terminado correctamente. No borres ni muevas respaldos existentes (`/home/ubuntu/backups/railway-2026-12-14/`, `pre-ajuste-*`, `scheduled/`, `deploy/`) sin aprobación explícita.

### Restauración manual de la base (procedimiento destructivo; requiere aprobación)

1. Detén solo los servicios de aplicación (`api` y `web`), **no** `postgres`.
2. Conserva un respaldo previo y restaura el dump con `psql` dentro del contenedor, leyendo la contraseña desde `/run/secrets/postgres_password` (nunca la pases por argumentos ni la imprimas).
3. Levanta de nuevo `api` y `web`.
4. Verifica con `stackctl ps promotkimi`, `stackctl health promotkimi` y, si aplica, ejecuta `restore-test.sh`.

Referencia de comandos (si tu sesión no tiene el grupo `docker`, ejecuta todo el pipeline dentro de `sg docker -c '...'`):

```bash
cd /home/ubuntu/stacks/promotkimi
sg docker -c 'docker compose stop api web'
gunzip -c /home/ubuntu/backups/scheduled/promotkimi-<timestamp>.sql.gz | \
  docker compose exec -T postgres sh -c 'PGPASSWORD="$(cat /run/secrets/postgres_password)" exec psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
sg docker -c 'docker compose up -d api web'
```

Para uploads, restaura desde el respaldo correspondiente (por ejemplo `/home/ubuntu/backups/railway-2026-12-14/promotkimi-uploads-final.tar.gz` o una copia del bind mount) con aprobación explícita, cuidando permisos/uid 1000. No sobrescribas el directorio `/home/ubuntu/data/promotkimi/uploads` sin respaldo previo.

## 8. Validaciones y tests

- Validación integral segura (no destructiva): `/home/ubuntu/stacks/scripts/check-all.sh`. Para `promotkimi` revisa:
  - `docker compose config -q` y permisos de `secrets/`.
  - Backend: `tsc --noEmit` y `vitest run` usando `node_modules` del host o la imagen local `promotkimi-api:local` en contenedor efímero `--rm --network none` con mounts read-only.
  - Frontend: `eslint` y build si existe `node_modules` en el host; si no, marca `SKIP` con el comando sugerido.
- Salida con líneas `[PASS|FAIL|SKIP]` y resumen por proyecto; código `0` solo si no hay `FAIL`. No oculta fallos ni lee `.env`/`secrets/`.
- Los tests de desarrollo con `npm` siguen siendo válidos para trabajar el código localmente:

```bash
# Backend
cd /home/ubuntu/repos/promotkimi/backend
npm test
npx tsc --noEmit

# Frontend
cd /home/ubuntu/repos/promotkimi
npm run lint
npm run build
```

- No instales paquetes pesados ni modifiques lockfiles solo para correr validaciones; usa las herramientas existentes o los contenedores efímeros de `check-all.sh`.

## 9. Reglas de seguridad y cosas prohibidas

1. **Nunca** ejecutes `docker compose down`, `docker compose down -v`, `docker volume rm`, `docker rm -f`, `docker system prune`, `docker image prune` ni `docker image prune -a`; tampoco borres volúmenes, bases, respaldos ni archivos de datos.
2. **No toques `cloudflared-edge`** ni el stack `edge` fuera de lectura (`stackctl list`, `stackctl ps edge`). No toques otros stacks ajenos a la tarea.
3. **Toda mutación en producción requiere aprobación explícita** del usuario: desplegar, reconstruir, reiniciar, detener, levantar, restaurar, cambiar esquema o editar `compose.yaml`/`autodeploy.conf`.
4. **Secretos:** nunca leas, imprimas, copies ni cites el contenido de `.env`, `app.env` ni `secrets/*`; no los pases por argumentos de `docker`/`docker compose` ni los incluyas en reportes, commits, logs, issues o prompts a servicios externos.
5. **Git:** cada cambio se commitea en su propia rama desde `dev` y entra por PR a `dev` (Conventional Commits); el merge del PR de release `dev` → `main` dispara el auto-deploy a producción vía Komodo; deja el repo limpio antes de empujar. Ver `/home/ubuntu/stacks/FLUJO_RAMAS.md`.
6. **Docker y privilegios:** usa `stackctl` o `sg docker -c '...'`; no concedas acceso al socket de Docker a otros agentes, no montes `/var/run/docker.sock` en contenedores y no uses contenedores privilegiados.
7. **Comandos destructivos:** no ejecutes `rm -rf`, `kill`, `docker exec` arbitrario, `chmod`/`chown` masivos ni scripts sin revisar.
8. **Imágenes:** las imágenes base se fijan por digest en `/home/ubuntu/stacks/base-images.txt`; nunca uses `:latest` sin digest ni cambies digests sin aprobación.
9. **Valores por defecto de imágenes:** `IMAGE_TAG` vacío usa `:local`; no ejecutes `docker compose up -d` manual sin entender qué etiqueta quedará activa.

## 10. Desarrollo local vs. runtime de producción

| Aspecto | Desarrollo local (solo desarrollo) | Producción (contenedores) |
| --- | --- | --- |
| Dónde corre | Este repo con `npm`/`tsx`/Vite; requiere PostgreSQL y Redis locales | Stack `/home/ubuntu/stacks/promotkimi` con Docker Compose |
| Arranque | `npm run dev` (backend `tsx watch` en `:3001` y frontend Vite en `:5173`) o `./start-dev.sh` | `deploy.sh promotkimi` o auto-deploy por push a `main`; `api` con `node dist/app.js`, `web` con nginx |
| Configuración | `.env` de la raíz y `backend/.env` (ejemplos en `.env.example` y `backend/.env.example`) | `.env`/`app.env` no sensibles del stack + secretos en `/run/secrets` exportados por `entrypoint.sh` |
| Esquema | `npx prisma migrate dev --name <name>` y `npx prisma generate` desde `backend/` | `promotkimi-migrate` one-shot con `prisma db push --skip-generate` antes de `api` |
| Datos y uploads | Lo que tengas en tu entorno local | Volumen `pgdata` (PostgreSQL), `redisdata` (Redis) y bind `/home/ubuntu/data/promotkimi/uploads:/app/uploads` |
| Acceso | `http://localhost:5173` y `http://localhost:3001` | `https://kimi.srtak.ink` vía `cloudflared-edge`; smoke local en `http://127.0.0.1:8082`; API/DB/Redis internos |
| Riesgo | No toca producción por sí solo | Push a `main` puede desplegar; mutaciones requieren aprobación; migraciones one-way |

Trabaja el código localmente con `npm`/`tsx` y valida con `check-all.sh`; para que un cambio llegue a producción debe pasar por el flujo autorizado de commit/push (auto-deploy) o por `deploy.sh` con aprobación explícita.

## 11. Historial de Railway (detenido, no es el entorno actual)

- El corte de Railway a Docker local se ejecutó el 2026-12-14.
- Los deployments de Railway quedaron **detenidos como respaldo frío** (`deploymentStopped=true`):
  - `promotkimi` api: `618240d5-f489-4901-8dc7-58867a75bfb3`
  - `promotkimi` web: `e4823379-abb1-44e9-8e15-4cc7e7ce63b2`
- Railway no es el entorno actual y no se usa para producción. El auto-deploy de Railway quedó desactivado el 2026-12-15.
- El archivo `railway.yaml` del repo y el antiguo instructivo de Railway en el README se conservan solo como legado histórico. Reactivar Railway, si alguna vez se decide, requiere aprobación explícita y coordinación con el runbook.
- El API de análisis usa DeepSeek (`DEEPSEEK_API_KEY`), no OpenRouter; el README antiguo mencionaba OpenRouter y Railway como configuración anterior.

## 12. Referencias

- `/home/ubuntu/stacks/AGENTS.md` — reglas operativas obligatorias para agentes en este host.
- `/home/ubuntu/stacks/promotkimi/compose.yaml` — fuente de verdad del stack.
- `/home/ubuntu/stacks/promotkimi/entrypoint.sh` — exporta secretos desde `/run/secrets`.
- `/home/ubuntu/stacks/scripts/README.md` — uso de `stackctl`, `deploy.sh`, `check-all.sh`, `backup-databases.sh` y `restore-test.sh`.
- `/home/ubuntu/stacks/komodo/README.md` — panel Komodo, Action `autodeploy`, webhooks y alertas.
- `/home/ubuntu/stacks/base-images.txt` — imágenes base fijadas por digest.
- `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md` — runbook del corte Railway → Docker.
- `/home/ubuntu/repos/MIGRACION_SEGUNDA_OLA_RUNBOOK.md` — runbook de la segunda ola (otros stacks; referencia de convenciones).
