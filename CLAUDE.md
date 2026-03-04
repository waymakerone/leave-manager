# Leave Manager

Request time off, manager approves, team calendar shows who's away — powered by Commander Tables and Calendar.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Calendar | Commander Calendar (team absence view) |
| Hosting | Waymaker Host (EX app) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Request & Approve | `docs/02-working/prompts/active/phase-1-request-and-approve.md` | todo |
| 2 — Calendar & Balances | `docs/02-working/prompts/active/phase-2-calendar-and-balances.md` | todo |
| 3 — Reports & Admin | `docs/02-working/prompts/active/phase-3-reports-and-admin.md` | todo |
| 4 — Notifications & Polish | `docs/02-working/prompts/active/phase-4-notifications-and-polish.md` | todo |

## Data Model (Quick Reference)

```
leave_types ──< leave_balances (per user, per year)
     │
     └──< leave_requests ──> approved_by (Clerk user)
                │
           leave_public_holidays (org-wide)
```

- **Leave Type** defines categories of leave (Annual, Sick, Personal, etc.) with colour and approval rules
- **Leave Balance** tracks entitlement and usage per user, per leave type, per year
- **Leave Request** is the core record — one row per request with date range, status, and approval trail
- **Public Holiday** defines org-wide non-working days that don't deduct from balances

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All leave data | Tables | `commander-table-operations` → CRUD |
| Team absence calendar | Calendar | Commander Calendar events for approved leave |
| Leave metrics | Metrics | Dashboard queries (balances, utilisation, upcoming) |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Leave balances are the source of truth — every approved request updates used_days, every pending request updates pending_days
- Cancelled requests restore days to the balance
- Half-day support: 0.5 day increments for start and end dates
- Design tokens: Emerald `#059669` primary, Blue `#3B82F6` approved, Red `#DC2626` rejected, Yellow `#D97706` pending
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/leave-manager-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Calendar API | Commander Calendar → create events for approved leave |
| Leave types | Seeded on first load: Annual, Sick, Personal, Compassionate, Unpaid, WFH, Other |
