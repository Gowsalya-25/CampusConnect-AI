# CampusConnect AI

An AI-powered student ecosystem platform that unifies networking, project collaboration, job/internship discovery, mentorship, hackathons, skill exchange, events, and AI career guidance into one campus-wide application for students, alumni, and faculty.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied via /api)
- `pnpm --filter @workspace/campus-connect run dev` — run the React frontend (port 19048, proxied via /)
- `pnpm --filter @workspace/scripts run seed` — seed the database with demo data
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — session secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Wouter + TanStack Query + Tailwind CSS + shadcn/ui + Framer Motion + Recharts
- API: Express 5 + Zod validation
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec → React Query hooks + Zod schemas)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI contract (source of truth for all endpoints)
- `lib/db/src/schema/` — Drizzle schema files (users, posts, projects, events, jobs, mentors, skills, hackathons, lostfound, notifications)
- `lib/api-client-react/src/generated/` — Generated React Query hooks
- `lib/api-zod/src/generated/api.ts` — Generated Zod schemas (used in Express routes)
- `artifacts/api-server/src/routes/` — Express route handlers (one file per domain)
- `artifacts/campus-connect/src/pages/` — React pages (15 pages)
- `artifacts/campus-connect/src/components/` — Shared UI components + sidebar layout
- `scripts/src/seed.ts` — Database seed script

## Architecture decisions

- Contract-first: All API changes start in `openapi.yaml`, then `pnpm codegen` regenerates hooks + Zod schemas
- Demo user: DEMO_USER_ID=1 hardcoded in all routes (auth not yet implemented)
- AI routes: Use OpenAI-compatible API via env vars; graceful fallback to static responses if unavailable
- Dark mode primary with deep navy background and violet primary (#7c3aed range)
- All DB timestamps serialized to ISO strings before sending to client

## Product

- **Dashboard** — Platform stats, placement readiness radar chart, personal stats, upcoming events, recent activity
- **Feed** — Community posts (post/announcement/poll/discussion), likes, comments, trending
- **Projects** — Open-source collaboration hub with tech stack, roles needed, join requests
- **Events** — Workshop/seminar/hackathon/cultural events with registration
- **Jobs** — Internship & full-time portal with save, apply, featured jobs sidebar
- **Mentors** — Book sessions with alumni/faculty mentors, register as mentor
- **Hackathons** — Discover and register for hackathons with prize pool, themes, team size
- **Skills** — Peer skill exchange (offer/request skills by category)
- **Lost & Found** — Campus item reporting and tracking
- **AI Assistant** — Chat with career AI, profile analysis, skill gap tool
- **People** — Discover users by role/skill, AI-matched connections
- **Profile** — Full profile with skills, projects, stats, links

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- When adding new Lucide icons, always add them to the import line explicitly — tree-shaking means unused icons are not bundled
- After any OpenAPI spec change, run `pnpm --filter @workspace/api-spec run codegen` before editing route files
- `pnpm run typecheck` and `pnpm --filter @workspace/db run push` must be run from workspace root
- Do NOT restart the `campus-connect` workflow during DESIGN subagent work — wait for it to finish
- DB push creates tables; seeding populates them with demo data for user 1 (demo user)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
