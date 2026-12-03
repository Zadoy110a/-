# KAIRO PACHINKO — Luxury 3D Japanese Arcade

Premium realistic 3D Pachinko web game with Rapier physics, React Three Fiber, and Node.js + Express backend.

> **Entertainment-only demo credits.** No deposits, withdrawals, or real-money gambling.

## Quick Start (Local Development)

### Prerequisites
- **Node.js** ≥ 20 (Node.js ≥ 22.5 recommended for built-in `node:sqlite` local fallback without PostgreSQL)
- **npm** ≥ 10
- PostgreSQL is **optional** in dev — on Node 22+, the server automatically uses embedded `node:sqlite` when PostgreSQL is unavailable.

### 1. Install Dependencies
```bash
cd kairo-pachinko
npm install
```

### 2. Start Backend & Frontend Together
```bash
npm run dev
```
Or start each service individually:
```bash
# Terminal 1 — Backend (http://localhost:3001)
npm run dev:server

# Terminal 2 — Frontend (http://localhost:5173)
npm run dev:web
```
Open **http://localhost:5173** in your browser.

### 3. Production Build & Single-Server Node.js Hosting
```bash
npm run build
npm start
```
When built, the Express server (`apps/server/dist/index.js`) automatically serves both `/api/*` endpoints and the built frontend (`apps/web/dist/`) on port `3001` (configurable via `PORT` environment variable).

### 4. Play!
- The app auto-logs in as **Teerapong** (demo player) with 125,750 demo credits
- Click the red **เริ่มเกม** button or press **Spacebar** to launch steel balls
- Watch the balls bounce through 220+ physical pins via Rapier 3D physics
- Balls land in prize pockets (x3, x5, x10) or drain out
- All payouts are calculated **server-side** for security

## Demo Credentials

| Account | Username | Password | Role |
|---------|----------|----------|------|
| Director | `kairo_admin` | `KairoAdmin!2026` | ADMIN |
| Player 1 | `teerapong` | `KairoDemo!2026` | PLAYER |
| Player 2 | `kenji_sato` | `KairoRival!2026` | PLAYER |

## Controls

| Key / Action | Effect |
|-------------|--------|
| **Spacebar** | Launch 1 ball |
| **1-5** | Switch camera preset |
| **R** | Reset / clear balls |
| **Mouse drag** | Orbit camera |
| **Scroll** | Zoom in/out |
| **Plunger slider** | Adjust launch power (affects trajectory curve) |

## Project Structure

```
kairo-pachinko/
├── apps/
│   ├── web/           # React + TypeScript + Vite + Tailwind CSS
│   │   └── src/
│   │       ├── game/      # 3D components: Machine, Ball, PinField, PrizeSlots, Camera
│   │       ├── pages/     # GamePage, HomePage, StatsPage, HistoryPage, SettingsPage, AdminPage
│   │       ├── components/ # Header, ControlPanel, BonusOverlay, AuthModal
│   │       ├── stores/    # Zustand state: authStore, gameStore, uiStore
│   │       ├── hooks/     # usePachinkoAudio, useKeyboardControls
│   │       └── api/       # Type-safe API client
│   └── server/        # Node.js + Express REST API
│       └── src/
│           ├── routes/    # auth, game, admin
│           ├── services/  # db (dual node:sqlite / Prisma), gameService, adminService
│           ├── middleware/ # auth, rateLimit, http validation
│           └── modules/   # authHelpers (JWT, bcryptjs)
├── packages/
│   ├── shared/        # TypeScript types, validation, utilities
│   └── game-config/   # Machine layout, pin positions, physics presets
├── prisma/            # PostgreSQL schema + migrations + seed
├── docker-compose.yml # PostgreSQL + server containers
└── README.md
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, TypeScript, Vite 8 |
| Styling | Tailwind CSS 4 |
| 3D Rendering | Three.js, React Three Fiber, Drei |
| Physics | Rapier (@react-three/rapier) |
| Animation | Framer Motion |
| State | Zustand |
| Backend | Node.js, Express, Zod |
| Database | node:sqlite (dev) / PostgreSQL + Prisma (prod) |
| Deployment | Node.js / Docker Compose |

## Security Model

- **Ticket-based launch/resolve:** Client requests a launch ticket (server charges credits), then submits ball outcome (server validates pocket, computes payout)
- **Server-side payout:** Client NEVER determines credit amounts. Server calculates multiplier × ballCost × bonus
- **Anti-replay:** Each ticket can only be resolved once
- **Trajectory validation:** Server checks final ball position matches claimed pocket
- **Rate limiting:** Sliding window per-IP rate limits on auth, gameplay, and admin endpoints
- **JWT authentication:** HS256 signed tokens with timing-safe verification

## Docker Production Deployment

```bash
docker compose up -d
```

This starts PostgreSQL, the Express API server, and the nginx frontend container. Or run the unified Node.js server:

```bash
npm run build
npm start
```

## Running Tests

```bash
npm test
```

Runs the API integration test suite with Node.js `node:test` and in-memory `node:sqlite` — no external database needed.
