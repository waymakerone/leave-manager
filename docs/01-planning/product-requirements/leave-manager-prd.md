# Leave Manager — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03
**Last Updated:** 2026-03-03

## Problem Statement

Every organisation tracks leave. The workflow is universal: an employee requests time off, their manager approves or rejects it, and the team needs to see who's away so they can plan around absences. Yet most SMBs are stuck between two bad options: pay $3-5/user/month for Timetastic, Leave Dates, or BambooHR's leave module and deal with yet another login and data silo — or use a shared spreadsheet and pray nobody forgets to update it.

The core workflow is simple: employee picks a leave type, selects dates (with half-day support), writes a reason, and submits. The manager gets a notification, checks the team calendar for clashes, approves or rejects. The balance updates automatically. At end of year, HR sees a summary of who took what, carry-over calculations, and utilisation rates.

This blueprint builds a leave manager as a WaymakerOS app. Leave data lives in Commander Tables (the same database that holds tasks, contacts, and deals). The team absence calendar integrates with Commander Calendar. The app is the view and logic layer — Commander is the data layer. The result is a leave manager that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **Simple leave requests** — Employee picks type, dates, reason, and submits in under 30 seconds
2. **One-click approvals** — Manager sees pending requests, approves or rejects with optional reason
3. **Team calendar** — Month view showing who's away, colour-coded by leave type, at a glance
4. **Automatic balance tracking** — Total, used, pending, remaining — updated in real time as requests move through the workflow
5. **Annual summary** — Per person and per team reporting for HR, with CSV export

## Non-Goals

- This is NOT a payroll system — no salary calculations, tax deductions, or pay runs
- This is NOT a time tracking tool — no clock in/out, timesheets, or billable hours
- This is NOT a rostering/scheduling system — no shift management or coverage planning
- This is NOT an HRIS — no employee profiles, performance reviews, or onboarding workflows
- This does NOT handle TOIL (time off in lieu) calculations — manual balance adjustment covers this

## Data Model

### Core Objects

**Leave Type** — A category of leave available in the organisation.
- Core fields: name, colour (hex for calendar display), requires_approval (boolean, most do), max_days_per_request (nullable — unlimited if null), is_paid (boolean), is_active
- Seeds: Annual Leave, Sick Leave, Personal Leave, Compassionate Leave, Unpaid Leave, Work From Home, Other

**Leave Balance** — Tracks entitlement and usage per user, per leave type, per year.
- Core fields: user_id (Clerk), leave_type_id, year (integer, e.g. 2026), total_days (numeric, e.g. 20.0), used_days (numeric), pending_days (numeric), carried_over (numeric, from previous year)
- Calculated: remaining_days = total_days + carried_over - used_days - pending_days

**Leave Request** — A single leave request from an employee.
- Core fields: user_id, leave_type_id, start_date, end_date, days_count (numeric — handles half days), is_half_day_start (boolean), is_half_day_end (boolean), reason (text)
- Status: pending → approved | rejected | cancelled
- Approval: approved_by (nullable Clerk user ID), approved_at (nullable), rejected_reason (nullable)
- Metadata: notes

**Public Holiday** — An organisation-wide non-working day that doesn't deduct from balances.
- Core fields: name, date, is_recurring (boolean — repeats every year), country_code (nullable — for multi-country orgs)

### Tables Schema (Commander Tables)

```
leave_types
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── name (text, required)
├── colour (text, required — hex code for calendar display)
├── requires_approval (boolean, default true)
├── max_days_per_request (numeric, nullable — null = unlimited)
├── is_paid (boolean, default true)
├── is_active (boolean, default true)
├── created_at (timestamptz)
└── updated_at (timestamptz)

leave_balances
├── id (uuid, PK)
├── organization_id (text)
├── user_id (text, Clerk user ID)
├── leave_type_id (uuid, FK → leave_types)
├── year (integer, required — e.g. 2026)
├── total_days (numeric, default 0 — annual entitlement)
├── used_days (numeric, default 0 — approved and taken)
├── pending_days (numeric, default 0 — awaiting approval)
├── carried_over (numeric, default 0 — from previous year)
├── created_at (timestamptz)
└── updated_at (timestamptz)

leave_requests
├── id (uuid, PK)
├── organization_id (text)
├── user_id (text, Clerk user ID)
├── leave_type_id (uuid, FK → leave_types)
├── start_date (date, required)
├── end_date (date, required)
├── days_count (numeric, required — e.g. 1.0, 0.5, 5.0)
├── is_half_day_start (boolean, default false)
├── is_half_day_end (boolean, default false)
├── reason (text, nullable)
├── status (text: pending, approved, rejected, cancelled)
├── approved_by (text, nullable, Clerk user ID)
├── approved_at (timestamptz, nullable)
├── rejected_reason (text, nullable)
├── notes (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

leave_public_holidays
├── id (uuid, PK)
├── organization_id (text)
├── name (text, required)
├── date (date, required)
├── is_recurring (boolean, default false)
├── country_code (text, nullable — ISO 3166-1 alpha-2)
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

### Default Leave Type Seeds

| Name | Colour | Requires Approval | Is Paid |
|------|--------|-------------------|---------|
| Annual Leave | #3B82F6 | true | true |
| Sick Leave | #EF4444 | true | true |
| Personal Leave | #8B5CF6 | true | true |
| Compassionate Leave | #EC4899 | true | true |
| Unpaid Leave | #6B7280 | false | false |
| Work From Home | #F59E0B | true | true |
| Other | #9CA3AF | true | false |

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All leave data | Tables | `commander-table-operations` → CRUD on leave_types, leave_balances, leave_requests, leave_public_holidays |
| Team absence view | Calendar | Create Commander Calendar events for approved leave (colour-coded by leave type) |
| Leave metrics | Metrics | Dashboard queries: balance summaries, utilisation rates, upcoming leave counts |

## Proposed Solution

### Overview

An internal (EX) app deployed to Waymaker Host that provides complete leave management: leave request form, approval workflow, team calendar, balance tracking, and annual reporting. All data lives in Commander Tables. Team absences shown in Commander Calendar. The app is the view layer and the leave logic. Commander is the data layer.

### Key Views

1. **My Leave** (`/`) — Home page. Balance cards showing each leave type (total/used/pending/remaining). My requests list with status filters. Quick-request button.

2. **Request Leave** (modal) — Leave type picker, date range with calendar picker, half-day toggles for start and end, reason textarea. Shows days calculation live as dates change. Warns if insufficient balance.

3. **Team Calendar** (`/calendar`) — Month view grid. Each day cell shows avatars/initials of people away. Colour-coded by leave type. Public holidays highlighted. Click a day to see who's away. Navigation: prev/next month, today button.

4. **Approvals** (`/approvals`) — Manager view. Pending requests with requester name, type, dates, days, reason. One-click approve. Reject with reason. History tab for recent decisions.

5. **Admin** (`/admin`) — Leave type management (add, edit, toggle active). Balance management (view/adjust per user per year). Public holidays (add, edit, delete, recurring toggle). Carry-over configuration.

6. **Dashboard** (`/dashboard`) — My balance summary, pending requests count, team away today, upcoming leave (next 30 days), annual utilisation chart.

### User Flow

1. Employee opens Leave Manager from Host
2. Clicks "Request Leave" → selects "Annual Leave"
3. Picks dates: March 10-14, full days
4. Adds reason: "Family holiday"
5. Sees: "5 days — Balance: 20 total, 3 used, 5 pending = 12 remaining after this request"
6. Submits request → status: pending, balance pending_days += 5
7. Manager sees notification, opens Approvals page
8. Checks team calendar — no clashes that week
9. Clicks "Approve" → status: approved, balance: pending_days -= 5, used_days += 5
10. Employee sees approved status, Commander Calendar shows them as away March 10-14

### Days Calculation Logic

```
Given: start_date, end_date, is_half_day_start, is_half_day_end, public_holidays[]

1. Count weekdays between start_date and end_date (inclusive)
2. Subtract public holidays that fall on weekdays in the range
3. If is_half_day_start: subtract 0.5
4. If is_half_day_end: subtract 0.5
5. Result = days_count
```

Example: Monday March 10 to Friday March 14, no holidays, full days = 5.0
Example: Monday March 10 (half day) to Wednesday March 12 (full day) = 2.5

## Scope

### Phase 1 (MVP) — Request & Approve

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: leave_types, leave_balances, leave_requests, leave_public_holidays
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Seed default leave types
- [ ] Leave request form: type picker, date range, half-day toggles, reason
- [ ] Days calculation with live preview
- [ ] Balance validation: warn if insufficient balance
- [ ] My requests list with status filters (all, pending, approved, rejected, cancelled)
- [ ] Manager approval queue: pending requests with approve/reject
- [ ] Reject with reason (required text field)
- [ ] Cancel request (by requester, if still pending)
- [ ] Leave type management page: list, add, edit, toggle active

### Phase 2 — Calendar & Balances

- [ ] Team calendar: month view with avatars for people away
- [ ] Colour-coded by leave type
- [ ] Public holidays highlighted on calendar
- [ ] Day detail popover: click a day to see who's away and leave type
- [ ] Balance cards: per leave type showing total, used, pending, remaining
- [ ] Balance bar chart: visual of allocation vs usage
- [ ] Half-day calculation: weekday counting minus public holidays minus half-days
- [ ] Public holidays management: add, edit, delete, recurring toggle, country code
- [ ] Calendar navigation: prev/next month, today button, year picker

### Phase 3 — Reports & Admin

- [ ] Annual leave summary: per person, all leave types, total days taken
- [ ] Team utilisation report: percentage of entitlement used per person
- [ ] Upcoming leave report: next 30 days, who's away and when
- [ ] Leave history: all requests for a user with status timeline
- [ ] CSV export: annual summary, team utilisation, or raw request data
- [ ] Admin balance adjustment: increase/decrease a user's balance with reason
- [ ] Carry-over configuration: set max carry-over days per leave type
- [ ] Carry-over calculation: auto-calculate carried_over at year rollover

### Phase 4 — Notifications & Polish

- [ ] Email notification on request submission (to manager)
- [ ] Email notification on approval (to requester)
- [ ] Email notification on rejection (to requester, with reason)
- [ ] Commander Calendar event creation for approved leave
- [ ] Calendar event deletion when leave is cancelled
- [ ] Dashboard: my balance, pending count, team away today, upcoming leave chart
- [ ] Mobile-responsive layouts: card views on mobile, full-screen request form
- [ ] Loading skeletons for all data views
- [ ] Toast notifications for all actions
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- Payroll integration (salary deductions for unpaid leave)
- Time tracking or timesheets
- Shift rostering or coverage planning
- TOIL (time off in lieu) automatic calculation — manual balance adjustment covers this
- Multi-timezone support (assumes org operates in one timezone)
- Leave delegation (auto-forward responsibilities while away)
- Doctor's note or certificate upload for sick leave
- Accrual-based entitlements (pro-rata for part-year employees) — manual balance adjustment covers this

## Success Criteria

| Metric | Target |
|--------|--------|
| Leave request submission | < 30 seconds from click to submit |
| Manager approval | < 10 seconds to approve a request |
| Team calendar load | < 2 seconds to render month view with absences |
| Balance accuracy | 100% — balances always reflect actual request statuses |
| Build time (with AI) | < 3 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- (Optional) Commander Calendar for team absence events
- (Optional) Commander Metrics for dashboard queries

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Balance calculation errors | Medium | High | Validate on every status change; recalculate on page load |
| Half-day edge cases | Medium | Medium | Thorough days_count calculation with unit tests |
| Public holiday overlap | Low | Low | Exclude public holidays from days_count calculation |
| Large organisations (100+ users) | Low | Medium | Paginate team calendar; lazy-load user data |

## Open Questions

- [x] Internal (EX) or external (CX)? **EX — team members only**
- [x] Multi-country public holidays? **country_code field allows filtering, but no auto-import**
- [x] Accrual-based entitlements? **Out of scope — manual balance setup per user per year**
- [ ] Leave delegation/handover? **Out of scope — future feature**
