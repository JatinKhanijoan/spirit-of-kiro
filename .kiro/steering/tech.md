# Tech Stack

## Runtimes & Languages

- **Bun** — runtime for the server and item-images service (also used for scripts and tooling at the root)
- **TypeScript** — used throughout all three packages
- **Node/Vite** — client build tooling runs via Node but the dev server is Vite

## Services (3 packages)

| Package | Location | Description |
|---|---|---|
| Client | `client/` | Vue 3 SPA — the game UI |
| Server | `server/` | Bun WebSocket server — game logic + AI |
| Item Images | `item-images/` | Bun HTTP server — image generation + vector matching |

## Client (`client/`)

- **Vue 3** (Composition API, `<script setup>` style)
- **Pinia** — global state store (`src/stores/game.ts`)
- **Vue Router 4** — page routing
- **Vite 6** — dev server and build
- **Vitest** — unit tests (`vitest.config.ts`)
- **ESLint + Prettier** — linting and formatting (`.prettierrc.json`, `eslint.config.ts`)
- `@` alias maps to `client/src/`
- WebSocket URL is configured via `VITE_WS_URL` environment variable

## Server (`server/`)

- **Bun** native WebSocket server (port 8080)
- **AWS SDK v3** — DynamoDB, S3, Cognito, Bedrock Runtime
- **ws** — WebSocket types
- **js-yaml** — parse LLM YAML responses
- **redis** (`^5`) — Redis/MemoryDB client
- **sharp** — image processing
- Config is read from `/shared/.env` (Docker) with fallback to `process.env`

## Item Images (`item-images/`)

- **Bun** HTTP server
- **AWS SDK v3** — Bedrock Runtime, S3
- **redis** — MemoryDB vector database client
- **sharp** — image processing

## AWS Services

- **Amazon Bedrock** — Claude Sonnet 4.6 with Nova Pro fallback (text); Nova Canvas (images); Titan Text Embeddings v2 (vectors)
- **DynamoDB** — game state (Items, Inventory, Location, Users, Usernames, Persona tables)
- **S3 + CloudFront** — item image storage and distribution
- **Amazon Cognito** — user authentication
- **MemoryDB** — Redis-compatible vector database for image similarity matching

## Infrastructure

- **Docker Compose** — local development stack (`docker-compose.yml`)
- **Podman** — recommended container runtime (interchangeable with Docker)
- `amazon/amazon-ecs-local-container-endpoints` — vends AWS credentials locally via `169.254.170.2`
- `amazon/dynamodb-local` — local DynamoDB on port 8001 (mapped from 8000)
- CloudFormation / shell scripts in `scripts/` and `*/iac/` for AWS resource deployment

---

## Common Commands

### Local development (Docker/Podman)

```sh
# Build and start the full stack with hot-reload
podman compose build && podman compose up --watch --remove-orphans --timeout 0 --force-recreate

# Bootstrap DynamoDB tables (first run only, or after table schema changes)
podman exec server mkdir -p /app/server/iac && \
podman cp scripts/bootstrap-local-dynamodb.js server:/app/ && \
podman cp server/iac/dynamodb.yml server:/app/server/iac/ && \
podman exec server bun run /app/bootstrap-local-dynamodb.js

# Deploy Cognito resources to AWS (required before first run)
./scripts/deploy-cognito.sh game-auth
```

### Without containers (direct Bun)

```sh
# Install dependencies (run in root, client/, and server/)
bun install

# Run client dev server
cd client && bun run dev

# Run server with hot-reload
cd server && bun --watch server.ts

# Bootstrap local DynamoDB
bun ./scripts/bootstrap-local-dynamodb.js
```

### Client scripts (`client/`)

```sh
bun run dev          # Vite dev server
bun run build        # Type-check + production build
bun run type-check   # vue-tsc type checking only
bun run lint         # ESLint with auto-fix
bun run format       # Prettier formatting
bun run test:unit    # Vitest unit tests (watch mode)
```

### Server scripts (`server/`)

```sh
bun test             # Run all tests (Bun test runner, outputs JUnit XML)
bun run start        # Start server
```

### Check dependencies

```sh
./scripts/check-dependencies.sh
```
