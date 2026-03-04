# Leave Manager

A complete leave management app built on WaymakerOS. Request time off, managers approve with one click, team calendar shows who's away, balances track automatically — all integrated with Commander Tables and Calendar.

## What You Get

- **Leave Request Form** — Pick leave type, date range, half-day support, add a reason, submit for approval
- **Approval Workflow** — Manager sees pending requests, approves or rejects with a reason, balances update automatically
- **Team Calendar** — Month view colour-coded by leave type showing who's away at a glance
- **Balance Tracking** — Per user, per leave type, per year — total, used, pending, remaining, carry-over
- **Annual Summary** — Reports per person and team, utilisation percentages, upcoming leave, CSV export

## Commander Tools Used

| Tool | How the Leave Manager Uses It |
|------|------|
| **Tables** | All leave data (types, balances, requests, public holidays) |
| **Calendar** | Team absence calendar — approved leave shown as events |
| **Metrics** | Balance summaries, team utilisation, upcoming leave counts |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 2-3 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Request & Approve | App scaffold, schema, leave type management, request form, approval queue |
| 2 — Calendar & Balances | Team absence calendar, balance cards, half-day calculation, public holidays |
| 3 — Reports & Admin | Annual summary, team utilisation, upcoming leave, CSV export, admin adjustments |
| 4 — Notifications & Polish | Email notifications, Commander Calendar events, dashboard, mobile responsive |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- (Optional) Commander Calendar for team absence view
