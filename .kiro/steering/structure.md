# Project Structure

## Root

```
spirit-of-kiro/
├── client/           # Vue 3 game client (SPA)
├── server/           # Bun WebSocket game server
├── item-images/      # Bun HTTP server for AI image generation
├── docker/           # Local Docker data (DynamoDB persistence volume)
├── docs/             # Architecture and developer documentation
├── scripts/          # Dev and deployment shell scripts
├── docker-compose.yml
├── dev.env           # Environment variables for local Docker stack
└── launch.ts         # Root dev launcher (bun launch.ts)
```

## Client (`client/src/`)

```
src/
├── main.ts                  # App entry point
├── App.vue                  # Root component
├── assets/                  # Static images and CSS (base.css, main.css)
├── components/              # Vue UI components (game objects, dialogs, HUD)
├── composables/             # Reusable Vue composables (e.g. useEscapeKeyHandler)
├── router/                  # Vue Router config
├── stores/
│   └── game.ts              # Single Pinia store — wires all systems together
├── systems/                 # Game logic systems (instantiated in the store)
│   ├── socket-system.ts     # WebSocket connection, event bus, message dispatch
│   ├── physics-system.ts    # Physics, collision, movement
│   ├── game-object-system.ts# Tracks all rendered game objects
│   ├── item-system.ts       # Item state, synced from server events
│   ├── inventory-system.ts  # Inventory state per player
│   ├── persona-system.ts    # Player persona/character data
│   ├── preloader-system.ts  # Asset preloading progress
│   └── focus-system.ts      # UI focus stack for dialogs/interactions
├── utils/                   # Helpers (physics math, item helpers, world init)
└── views/                   # Route-level views (Home, Game, SignIn, SignUp)
```

### Client Conventions

- All Vue components use the Composition API with `<script setup lang="ts">`.
- Game logic lives in `systems/`, not in components. Components read reactive state from the Pinia store and call store actions.
- The store (`stores/game.ts`) is the single integration point — it instantiates all systems and exposes their methods as store actions.
- The `SocketSystem` doubles as an event bus: use `addEventListener(eventType, cb)` / `removeEventListener(eventType, listenerId)` to subscribe. Wildcard patterns (e.g. `inventory-items:*`) are supported.
- Always clean up event listeners on component unmount using the returned `listenerId`.
- The `@` path alias resolves to `client/src/`.

## Server (`server/`)

```
server/
├── server.ts          # Entry point — Bun WebSocket server on port 8080
├── types.ts           # All WebSocket message type interfaces
├── config.ts          # Centralised config (DynamoDB, S3, Cognito, Redis, etc.)
├── handlers/          # One file per message type handler
│   └── __tests__/     # Bun integration tests for handlers
├── llm/               # Bedrock prompt functions and model invocation
│   ├── model.ts       # invoke() and invokeStream() wrappers
│   ├── prompts.ts     # generateItems, appraiseItem, useSkillStream
│   └── word-lists.ts  # Random inspiration words for item generation
├── state/             # DynamoDB data access (item-store, inventory-store, etc.)
├── mocks/             # JSON mock data for tests
├── utils/             # Shared utilities (message formatting, etc.)
└── iac/               # CloudFormation / DynamoDB table definitions
```

### Server Conventions

- Each WebSocket message type maps to exactly one handler in `handlers/`. The handler filename matches the message type (e.g. `pull-item.ts` handles `pull-item`).
- Handler signature: `export default async function handle<Action>(state: ConnectionState, data: <Action>Message): Promise<{ type: string; body?: any }>`.
- Always check `state.userId` at the top of a handler and return `{ type: 'error', body: 'Authentication required' }` if not authenticated.
- All configuration is accessed via named exports from `config.ts` — never read `process.env` directly in handlers.
- LLM responses are parsed from YAML (item generation / appraisal) or streamed XML tags (skill use). Use `js-yaml` for parsing; do not attempt JSON parsing of LLM output.
- LLM prompts use `cachePoint` directives to enable Bedrock prompt caching on the system prompt.
- Server tests use Bun's test runner (`bun:test`) and run as integration tests against a live local stack (`WS_URL` env var).

## Item Images (`item-images/`)

```
item-images/
├── server.ts      # HTTP server entry point
├── config.ts      # Service config
├── handlers/      # HTTP route handlers
├── lib/           # Image generation and vector matching logic
├── state/         # S3 / MemoryDB state management
└── iac/           # Infrastructure as code
```

## Documentation (`docs/`)

Key reference docs for understanding the system:

- `architecture.md` — full system architecture with Mermaid diagrams
- `server-messages.md` — all WebSocket message types and payloads
- `client-events.md` — all client-side event types and payloads
- `local-setup.md` — step-by-step local dev setup
- `guiding-principles.md` — product and engineering philosophy
- `CHALLENGE.md` — known bugs and unfinished features (good starting points for contribution)
- `ROADMAP.md` — planned features
