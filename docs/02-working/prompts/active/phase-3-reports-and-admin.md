---
sync:
  type: doc
  layer: Leave Manager
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-calendar-and-balances"]
  started_at: null
  completed_at: null
---

# Phase 3: Reports & Admin

**Goal:** Annual leave summary per person, team utilisation report, upcoming leave report, leave history export to CSV, admin balance adjustments, and carry-over configuration.

**PRD Reference:** `docs/01-planning/product-requirements/leave-manager-prd.md` — Phase 3

---

## What to Build

### 1. Annual Leave Summary

A per-person summary of leave taken across all types for a given year.

**Annual Summary Page** (`/reports` or `/admin/reports`):

**Summary table:**
- One row per team member
- Columns: Name, then one column per active leave type showing "X / Y" (used / total)
- Final column: Total days taken (sum across all types)
- Colour coding: green if utilisation < 80%, yellow if 80-100%, red if > 100% (overspent)
- Sort by: name (alpha), total days taken (desc), or any leave type column

**Example:**

| Name | Annual (20) | Sick (10) | Personal (3) | WFH | Total |
|------|-------------|-----------|---------------|-----|-------|
| Jane Smith | 15 / 20 | 2 / 10 | 1 / 3 | 12 | 30 |
| John Doe | 8 / 20 | 0 / 10 | 3 / 3 | 5 | 16 |

**Filters:**
- Year picker (default: current year)
- Team/department filter (if org has teams — uses Clerk org metadata)
- Leave type filter (show/hide specific columns)

**Drill-down:**
- Click a person's name → expand to show individual request list for that year
- Each request: dates, type, days, status, approved by

### 2. Team Utilisation Report

How much of each person's entitlement has been used — helps HR spot people not taking leave.

**Utilisation view:**
- One row per team member
- For each leave type with a balance:
  - Utilisation percentage: used_days / total_days * 100
  - Visual: horizontal bar chart (inline in the table row)
  - Colour: green (< 50%), yellow (50-80%), red (> 80%)
- Overall utilisation: total used across all types / total entitlement

**Highlight states:**
- "Low usage" flag: < 25% utilisation with > 6 months elapsed in the year (someone not taking leave)
- "Exceeded" flag: used > total for any type (overspent balance)
- "Pending heavy" flag: pending_days > 30% of remaining (lots of leave in the pipeline)

**Summary statistics (top of page):**
- Average utilisation across team (percentage)
- People with no leave taken this year (count)
- People who have exceeded any balance (count)
- Total days of leave taken this year (sum)

### 3. Upcoming Leave Report

What's coming up in the next 30 days — useful for planning.

**Upcoming leave view:**
- List of approved leave requests starting within the next 30 days
- Grouped by week: "This Week", "Next Week", "Week of March 24", etc.
- Each entry: person name, leave type (colour dot), dates, days count
- Total people away per week shown in group header

**Coverage indicator:**
- If > 50% of team is away on any single day: red warning "High absence: 6 of 10 people away on March 14"
- Visual mini-calendar (next 30 days) with density indicator per day:
  - Light green: 1 person away
  - Medium green: 2-3 people away
  - Yellow: 4-5 people away
  - Red: > 50% of team away

**Actions:**
- "Export to CSV" — upcoming leave data for calendar import
- Click a week → expands to day-by-day breakdown

### 4. Leave History

Complete history of all requests for a specific user.

**History view (accessible from annual summary drill-down or admin):**
- All requests for a user, across all years
- Table: year, leave type, dates, days, status, decision by, decision date, reason, rejection reason
- Sort by: date (newest first)
- Filter by: year, leave type, status

**Status timeline per request:**
- Compact visual: "Submitted Mar 1 → Approved Mar 2 by [Manager]"
- Or: "Submitted Mar 1 → Rejected Mar 2 by [Manager]: 'Team capacity issue'"
- Or: "Submitted Mar 1 → Cancelled Mar 1 by [User]"

### 5. CSV Export

Export leave data in CSV format for HR and payroll systems.

**Export options (available from reports page):**

**1. Annual Summary Export:**
```
Name,Email,Leave Type,Total Days,Used Days,Pending Days,Carried Over,Remaining Days,Year
Jane Smith,jane@company.com,Annual Leave,20,15,2,0,3,2026
Jane Smith,jane@company.com,Sick Leave,10,2,0,0,8,2026
```

**2. Leave Requests Export:**
```
Name,Email,Leave Type,Start Date,End Date,Days,Half Day Start,Half Day End,Status,Reason,Approved By,Approved Date,Rejected Reason
Jane Smith,jane@company.com,Annual Leave,2026-03-10,2026-03-14,5,No,No,Approved,Family holiday,John Manager,2026-03-05,
```

**3. Team Utilisation Export:**
```
Name,Email,Leave Type,Total Entitlement,Days Used,Utilisation %,Year
Jane Smith,jane@company.com,Annual Leave,20,15,75%,2026
```

**Implementation:**
- Generate CSV in the browser (no server-side needed)
- Use `Blob` + `URL.createObjectURL` + `<a download>`
- File naming: `leave-summary-2026.csv`, `leave-requests-2026-03.csv`, `leave-utilisation-2026.csv`
- Show toast: "Exported X records to CSV"

### 6. Admin Balance Adjustment

Allow admins to manually adjust leave balances with audit trail.

**Balance management (in /admin):**
- User picker → shows all team members
- Select a user → shows their balance cards for the current year
- Each balance card has an "Adjust" button

**Adjust Balance Modal:**
- Current balance displayed: total, used, pending, carried_over, remaining
- Adjustment type: "Set total" or "Add/remove days"
  - Set total: replace total_days with a new number
  - Add/remove: +/- days to total_days (e.g., "+3 days" or "-2 days")
- Reason (required text field): "Pro-rata adjustment for mid-year start" or "TOIL for weekend work"
- Preview: shows before and after balance

**On save:**
1. Update leave_balances record
2. Log adjustment (store as JSON in a notes field or separate audit entry):
   - Who adjusted, when, old value, new value, reason
3. Show toast: "Balance updated for [Name]"

**Bulk setup:**
- "Set Up Year" button → modal to create initial balances for all team members for a new year
- Inputs: year, then per leave type: default total_days
- Creates leave_balance records for each user × each leave type
- Skip users who already have balances for that year

### 7. Carry-Over Configuration

Configure how unused leave carries over to the next year.

**Carry-over settings (in /admin):**
- Per leave type: max carry-over days (numeric, nullable — null = no carry-over)
- Table: leave type name, max carry-over days, current setting

**Carry-over logic:**
```typescript
interface CarryOverConfig {
  leaveTypeId: string;
  maxCarryOverDays: number | null; // null = no carry-over allowed
}

function calculateCarryOver(
  balance: LeaveBalance,
  config: CarryOverConfig
): number {
  const unused = balance.total_days - balance.used_days;
  if (config.maxCarryOverDays === null) return 0;
  return Math.min(unused, config.maxCarryOverDays);
}
```

**Year rollover action:**
- "Process Year Rollover" button (admin only)
- Select: from year → to year
- Preview: table showing each user × each type: unused days, carry-over limit, carried over
- On confirm: create new year's balance records with carried_over field populated
- Warning if balances already exist for the target year

**Where carry-over appears:**
- Balance card: "+ C days carried over" annotation
- Annual summary: carried_over column
- CSV export: carried_over column

### 8. Report Calculations Utility

Build a calculations module for report aggregations.

**File:** `src/lib/calculations.ts`

```typescript
interface AnnualSummary {
  userId: string;
  userName: string;
  userEmail: string;
  leaveTypes: {
    leaveTypeId: string;
    leaveTypeName: string;
    totalDays: number;
    usedDays: number;
    pendingDays: number;
    carriedOver: number;
    remainingDays: number;
    utilisationPercent: number;
  }[];
  totalUsed: number;
  totalEntitlement: number;
  overallUtilisation: number;
}

interface UpcomingLeave {
  week: string;           // "This Week", "Next Week", etc.
  weekStart: Date;
  entries: {
    userId: string;
    userName: string;
    leaveType: string;
    leaveTypeColour: string;
    startDate: Date;
    endDate: Date;
    daysCount: number;
  }[];
  totalPeopleAway: number;
}

function calculateAnnualSummary(
  users: User[],
  balances: LeaveBalance[],
  leaveTypes: LeaveType[],
  year: number
): AnnualSummary[];

function calculateTeamUtilisation(
  summaries: AnnualSummary[],
  monthsElapsed: number
): UtilisationReport;

function calculateUpcomingLeave(
  requests: LeaveRequest[],
  users: User[],
  leaveTypes: LeaveType[],
  daysAhead: number
): UpcomingLeave[];

function calculateDailyCoverage(
  requests: LeaveRequest[],
  totalTeamSize: number,
  startDate: Date,
  endDate: Date
): DailyCoverage[];
```

---

## Acceptance Criteria

- [ ] Annual summary table shows per-person, per-type breakdown
- [ ] Summary table colour-codes utilisation (green, yellow, red)
- [ ] Drill-down from person name shows individual request list
- [ ] Year picker filters summary to selected year
- [ ] Team utilisation shows percentage bars per person per type
- [ ] Low usage, exceeded, and pending heavy flags display correctly
- [ ] Summary statistics (average utilisation, no-leave count) are accurate
- [ ] Upcoming leave groups by week correctly
- [ ] Coverage indicator shows warning when > 50% team is away
- [ ] Mini-calendar density indicator renders correctly
- [ ] Leave history shows all requests for a user across years
- [ ] Status timeline per request is accurate
- [ ] CSV export: annual summary format is correct
- [ ] CSV export: leave requests format is correct
- [ ] CSV export: team utilisation format is correct
- [ ] CSV files open correctly in Excel and Google Sheets
- [ ] Admin balance adjustment: set total and add/remove work
- [ ] Adjustment reason is required and logged
- [ ] Bulk year setup creates balances for all users
- [ ] Carry-over config: max carry-over days per type editable
- [ ] Year rollover: preview shows correct calculations
- [ ] Year rollover: creates new year balances with carry-over
- [ ] Warning if target year balances already exist
- [ ] Report calculations are accurate (totals, percentages)
- [ ] Empty states for all report views
