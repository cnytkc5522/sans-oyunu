# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Board Game — "Şans Oyunu" (`artifacts/board-game`)
Expo/React Native mobile app (Expo SDK 54, expo-router v6).

**Features implemented:**
- 40-square perimeter board (11×11 grid)
- 4 player colors, single shared pawn
- Local multiplayer (2-4 players, same device)
- Online multiplayer via room codes (2-4 players, separate devices)
- Question categories: Blue (Tarih & Coğrafya, 40Q), Yellow (Bilim & Doğa, 40Q), Red (Matematik & Felsefe, 40Q)
- Green squares: True/False format (32 D/Y questions), 10s timer
- 20 chance cards with 11 unique effects
- Win condition: 30 points
- Animations: pawn spring movement, question modal slide+shake, chance modal bounce+wobble+glow

**Key files:**
- `utils/trivia.ts` — question bank (40+ per category, 32 T/F for green)
- `constants/gameConfig.ts` — board layout, square config, 20 chance cards
- `context/GameContext.tsx` — local game state management
- `context/OnlineGameContext.tsx` — online game state (polls API every 2s)
- `components/Board.tsx` — 11×11 grid board (accepts override props for online)
- `components/QuestionModal.tsx` — animated question modal (T/F + multiple choice)
- `components/ChanceModal.tsx` — animated chance card reveal
- `app/online.tsx` — online lobby (create/join room)
- `app/online-lobby.tsx` — waiting room with live player list
- `app/online-game.tsx` — online game screen

### API Server (`artifacts/api-server`)
Express 5 API server on port 8080, served at `/api` path.

**Endpoints:**
- `GET /api/healthz` — health check
- `POST /api/rooms` — create room → `{ code, playerIndex }`
- `GET /api/rooms/:code` — poll room state
- `POST /api/rooms/:code/join` — join room
- `POST /api/rooms/:code/start` — host starts game
- `POST /api/rooms/:code/roll` — roll dice (current player)
- `POST /api/rooms/:code/answer` — submit answer result (trust-based)
- `POST /api/rooms/:code/timeout` — report timeout
- `POST /api/rooms/:code/chance` — apply chance card
- `POST /api/rooms/:code/continue` — advance to next turn

Rooms stored in memory, cleaned up after 3 hours of inactivity.
