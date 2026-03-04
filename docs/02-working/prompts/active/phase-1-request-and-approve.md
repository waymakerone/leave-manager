---
sync:
  type: doc
  layer: Leave Manager
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Request & Approve

**Goal:** App scaffold with auth, data schema, leave type management with seeded defaults, leave request form with date range and half-day support, my requests list, and manager approval queue with approve/reject.

**PRD Reference:** `docs/01-planning/product-requirements/leave-manager-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/calendar`, `/approvals`, `/admin`, `/dashboard`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/types.ts` — TypeScript interfaces for LeaveType, LeaveBalance, LeaveRequest, PublicHoliday
- `src/lib/dates.ts` — Days calculation utility (weekdays, half-days, public holidays)
- `src/index.css` — Tailwind base + design tokens

**Auth pattern:**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'leave_requests', filters: {} } }),
})
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**leave_types** — Seed with defaults:

| name | colour | requires_approval | max_days_per_request | is_paid |
|------|--------|-------------------|---------------------|---------|
| Annual Leave | #3B82F6 | true | null | true |
| Sick Leave | #EF4444 | true | null | true |
| Personal Leave | #8B5CF6 | true | 3 | true |
| Compassionate Leave | #EC4899 | true | 5 | true |
| Unpaid Leave | #6B7280 | false | null | false |
| Work From Home | #F59E0B | true | null | true |
| Other | #9CA3AF | true | null | false |

**leave_balances** — See PRD for full schema. Created in Phase 1, populated when admin sets up users.

**leave_requests** — See PRD for full schema. Core workflow table.

**leave_public_holidays** — See PRD. Created in Phase 1, managed in Phase 2.

### 3. API Layer

Create a service module for each entity:

```
src/services/
├── leaveTypes.ts      — list, get, create, update, toggleActive
├── leaveBalances.ts   — list, getForUser, create, update
├── leaveRequests.ts   — list, get, create, update, cancel, approve, reject
└── publicHolidays.ts  — list, get, create, update, delete
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

**Approval actions in leaveRequests.ts:**
```typescript
// Approve a request
async function approveRequest(requestId: string, approvedBy: string): Promise<void> {
  // 1. Update leave_requests: status → approved, approved_by, approved_at
  // 2. Update leave_balances: pending_days -= days_count, used_days += days_count
}

// Reject a request
async function rejectRequest(requestId: string, rejectedReason: string): Promise<void> {
  // 1. Update leave_requests: status → rejected, rejected_reason
  // 2. Update leave_balances: pending_days -= days_count
}

// Cancel a request (by requester)
async function cancelRequest(requestId: string): Promise<void> {
  // 1. Update leave_requests: status → cancelled
  // 2. Update leave_balances: pending_days -= days_count (if was pending)
  //    OR used_days -= days_count (if was approved)
}
```

### 4. Days Calculation Utility

**File:** `src/lib/dates.ts`

```typescript
interface DaysCalculation {
  totalWeekdays: number;
  publicHolidaysInRange: number;
  halfDayAdjustment: number;
  daysCount: number;
}

function calculateLeaveDays(
  startDate: Date,
  endDate: Date,
  isHalfDayStart: boolean,
  isHalfDayEnd: boolean,
  publicHolidays: Date[]
): DaysCalculation {
  // 1. Count weekdays (Mon-Fri) between start and end inclusive
  // 2. Subtract public holidays that fall on weekdays in the range
  // 3. If isHalfDayStart: subtract 0.5
  // 4. If isHalfDayEnd: subtract 0.5
  // 5. Return the calculation breakdown
}
```

**Edge cases:**
- Single day request: start === end, can be half-day (0.5) or full day (1.0)
- Weekend dates: if start or end is a weekend, warn the user
- Public holiday overlap: if the entire range is public holidays, days_count = 0

### 5. My Leave (/)

The home page. Balance summary and my requests list.

**Balance summary (top of page):**
- One card per leave type where the user has a balance
- Each card shows: leave type name (with colour dot), total days, used, pending, remaining
- Remaining = total + carried_over - used - pending
- Progress bar: used / total (green if remaining > 30%, yellow if 10-30%, red if < 10%)
- If no balances set up: "No leave balances configured. Ask your admin to set up your entitlements."

**My requests list:**
- Table columns: Leave Type (with colour dot), Dates (start - end), Days, Reason, Status (badge), Submitted
- Status badges: pending = yellow, approved = blue, rejected = red, cancelled = grey
- Filters: status dropdown (All, Pending, Approved, Rejected, Cancelled), year picker
- Sort by: date submitted (newest first)
- Click row → view request detail (inline expand or modal)

**Actions:**
- "Request Leave" button (prominent, top right) → opens request modal
- Cancel button on pending requests (with confirmation)

**Empty state:** "No leave requests yet. Click 'Request Leave' to submit your first request."

### 6. Request Leave (Modal)

A modal form for submitting a leave request.

**Fields:**
- Leave type (dropdown — active leave types with colour dots)
- Start date (date picker, required, defaults to next weekday)
- End date (date picker, required, defaults to start date)
- Half-day start toggle (checkbox: "Start as half day (afternoon only)")
- Half-day end toggle (checkbox: "End as half day (morning only)")
- Reason (textarea, optional for some types, required context)
- Notes (textarea, optional — internal notes)

**Live calculation panel (updates as fields change):**
- "X working days" — calculated from dates, excluding weekends and public holidays
- Balance impact: "Annual Leave: 20 total - 3 used - 2 pending - 5 this request = 10 remaining"
- Warning if insufficient balance: red banner "Insufficient balance: you have 2 days remaining but this request is for 5 days"
- Warning if max_days_per_request exceeded: "Personal Leave is limited to 3 days per request"

**Date validation:**
- End date must be >= start date
- Start date should not be in the past (warning, not blocking — backdated requests happen)
- If single day: start and end are the same, both half-day toggles available
- If start and end are same day: only one half-day toggle active ("Half day" without start/end distinction)

**On submit:**
1. Calculate days_count from dates + half-day toggles + public holidays
2. Validate balance (warn if insufficient, but allow submit — manager decides)
3. Create leave_requests record with status = `pending`
4. Update leave_balances: pending_days += days_count
5. Close modal, refresh requests list
6. Show toast: "Leave request submitted for approval"

### 7. Manager Approval Queue (/approvals)

A page for managers to review and act on pending leave requests.

**Pending tab (default):**
- List of all pending requests across the team
- Each row: requester name + avatar, leave type (colour dot), dates, days count, reason, submitted date
- Actions per row: "Approve" button (green), "Reject" button (red)

**Approve action:**
1. Click "Approve" → confirm dialog: "Approve 5 days Annual Leave for [Name]?"
2. On confirm: update request status → approved, set approved_by and approved_at
3. Update balance: pending_days -= days_count, used_days += days_count
4. Show toast: "Leave approved for [Name]"

**Reject action:**
1. Click "Reject" → modal with required reason textarea
2. On submit: update request status → rejected, set rejected_reason
3. Update balance: pending_days -= days_count
4. Show toast: "Leave request rejected"

**History tab:**
- Recently approved/rejected requests (last 30 days)
- Same columns plus: decision (approved/rejected badge), decided by, decided date
- If rejected: show rejection reason on hover or expand

**Empty state (pending tab):** "No pending requests. Your team is all caught up."
**Empty state (history tab):** "No recent leave decisions."

### 8. Leave Type Management (/admin)

Admin page for managing leave types.

**Leave types list:**
- Table: name (with colour dot), requires approval, max days/request, is paid, active toggle
- "Add Type" button → modal

**Add/Edit Leave Type Modal:**
- Name (text input, required)
- Colour (colour picker — hex input with preview swatch)
- Requires approval (toggle, default true)
- Max days per request (number input, optional — leave blank for unlimited)
- Is paid (toggle, default true)
- Is active (toggle, default true)

**Toggle active:**
- Inactive types hidden from request form dropdown
- Existing requests with inactive types still visible
- Toggle with confirmation: "Deactivate [Type Name]? It won't be available for new requests."

### 9. Design Tokens

Use a clean, functional design:
- Font: `Geist` (load from Google Fonts)
- Primary: `#059669` (emerald) — primary buttons, links, active states
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, table rows
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Blue: `#3B82F6` — approved status, Annual Leave default
- Red: `#DC2626` — rejected status, Sick Leave
- Yellow: `#D97706` — pending status, warning states
- Green: `#059669` — primary actions, sufficient balance
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid

**Status badge colours:**
- Pending: `bg-yellow-100 text-yellow-800`
- Approved: `bg-blue-100 text-blue-800`
- Rejected: `bg-red-100 text-red-800`
- Cancelled: `bg-gray-100 text-gray-800`

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required)
- [ ] Default leave types seeded on first load (7 types)
- [ ] Leave type list shows all types with correct colours
- [ ] Add/edit leave type works with colour picker
- [ ] Toggle leave type active/inactive works
- [ ] Leave request form shows active leave types
- [ ] Date range picker works with start/end dates
- [ ] Half-day toggles work for start and end dates
- [ ] Days calculation is correct: weekdays only, excludes public holidays, handles half-days
- [ ] Live calculation panel updates as dates change
- [ ] Balance validation warns when insufficient (but allows submit)
- [ ] Max days per request validation warns when exceeded
- [ ] Submit creates request with status = pending
- [ ] Submit updates leave_balances pending_days
- [ ] My requests list shows all requests with status badges
- [ ] Filter by status works
- [ ] Cancel request works (pending only) with balance restoration
- [ ] Approval queue shows pending requests from the team
- [ ] Approve sets status to approved, updates balance (pending → used)
- [ ] Reject requires reason, sets status to rejected, restores pending days
- [ ] Approval history shows recent decisions
- [ ] Empty states for all views
- [ ] Responsive: table scrolls horizontally on mobile
