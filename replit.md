# Workspace

## Overview

Gamified Habit Tracker — a personal habit tracking app with XP, levels, streaks, categories, time tracking, and progress charts.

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
- **Frontend**: React + Vite + Tailwind CSS + Recharts

## App Features

- Today view with habits grouped by category, XP earn system, streak tracking
- Habit management with custom colors, icons, goals (e.g. 3x per week), reminder times, notes, time duration
- Category management with custom colors and icons (like Google Keep)
- Stats page: weekly bar chart, 90-day activity heatmap, streaks leaderboard, category breakdown, level/XP progress
- Time tracking per habit log
- Gamification: XP, levels, streaks, satisfying check-off animations

## Database Tables

- `categories` — habit grouping with color/icon
- `habits` — habit definitions with goals, reminders, XP, time duration
- `habit_logs` — completion records with duration and notes

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
