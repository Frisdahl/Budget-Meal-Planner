# Budget Meal Planner

Plans a week of meals within a set grocery budget. It combines recipes from Spoonacular with live product prices from Salling Group's API and optimises the plan so the shopping list stays under budget.

## Architecture

- **Frontend** (React, TypeScript, Vite, Tailwind): plan criteria, the generated plan and the shopping list. Meal plan generation sits behind one interface (`frontend/src/services/mealPlanGenerator`), so the strategy can be swapped without touching the UI.
- **Backend** (Express, TypeScript): a thin proxy that keeps the Spoonacular and Salling API keys on the server, with caching and request timeouts, layered as routes → services → clients → mappers.

## Structure

```
├── frontend/     React + Vite + Tailwind CSS
├── backend/      Express API (proxy for external services)
└── package.json  npm workspaces root
```

## Prerequisites

- Node.js 20+
- npm 10+

## Setup

```bash
npm install
cp .env.example .env
```

## Development

Run both frontend and backend:

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend:  http://localhost:3001

Run individually:

```bash
npm run dev:frontend
npm run dev:backend
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start frontend + backend concurrently |
| `npm run build` | Build both workspaces |
| `npm run lint` | Lint both workspaces |
| `npm run typecheck` | Type-check both workspaces |

## Design System

Tokens live in `frontend/src/styles/tokens.ts` (reference) and `frontend/src/index.css` (Tailwind `@theme`). Keep both in sync when changing colors, typography, or spacing.
