FROM node:20-slim@sha256:2cf067cfed83d5ea958367df9f966191a942351a2df77d6f0193e162b5febfc0 AS builder

WORKDIR /app

# Install OpenSSL for Prisma
RUN apt-get update && apt-get install -y --no-install-recommends openssl && rm -rf /var/lib/apt/lists/*

# Install all dependencies (including dev for build and prisma generate)
COPY package*.json ./
RUN npm ci

# Copy prisma schema and generate client
COPY prisma ./prisma/
RUN npx prisma generate

# Copy app and build TypeScript
COPY . .
RUN npm run build

# Production stage
FROM node:20-slim@sha256:2cf067cfed83d5ea958367df9f966191a942351a2df77d6f0193e162b5febfc0

WORKDIR /app

# Install OpenSSL for Prisma
RUN apt-get update && apt-get install -y --no-install-recommends openssl && rm -rf /var/lib/apt/lists/*

# Use a non-root application user (uid/gid 1000 to match the uploads bind mount)
RUN groupmod -n app node \
    && usermod -l app -d /home/app -m node \
    && mkdir -p /home/app /app/uploads \
    && chown app:app /home/app /app /app/uploads

# Copy built files, prisma schema, and full node_modules from builder
# node_modules includes prisma CLI (devDependency) needed by the migrate job
COPY --from=builder --chown=app:app /app/dist ./dist
COPY --from=builder --chown=app:app /app/prisma ./prisma
COPY --from=builder --chown=app:app /app/node_modules ./node_modules
COPY --from=builder --chown=app:app /app/package.json ./package.json

USER app

EXPOSE 3001

CMD ["node", "dist/app.js"]
