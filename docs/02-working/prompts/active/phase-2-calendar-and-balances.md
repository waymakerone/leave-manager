---
sync:
  type: doc
  layer: Leave Manager
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-request-and-approve"]
  started_at: null
  completed_at: null
---

# Phase 2: Calendar & Balances

**Goal:** Team calendar showing who's away colour-coded by leave type, balance cards per leave type with visual progress, half-day calculation refinement, and public holidays management.

**PRD Reference:** `docs/01-planning/product-requirements/leave-manager-prd.md` — Phase 2

---

## What to Build

### 1. Team Calendar (/calendar)

A month view calendar showing team absences at a glance.

**Calendar grid:**
- Standard month grid: 7 columns (Mon-Sun), 4-6 rows depending on month
- Day header row: Mon, Tue, Wed, Thu, Fri, Sat, Sun
- Today: highlighted border or background
- Weekend days: slightly greyed background
- Navigation: "< Prev" / "Next >" month buttons, "Today" button, month/year label

**Absence display per day cell:**
- Each approved leave request that covers this day shows as a pill/chip:
  - User initials or first name (truncated if needed)
  - Background colour = leave type colour
  - Tooltip on hover: "[Name] — [Leave Type] (half day)" if applicable
- If more than 3 people away: show first 3 + "+N more" pill
- Public holidays: distinct style — full-width banner across the day cell in a neutral colour with holiday name

**Half-day indicators:**
- If half_day_start and the day is the start date: show "AM" or half-filled pill
- If half_day_end and the day is the end date: show "PM" or half-filled pill
- Full day: solid-filled pill

**Day click interaction:**
- Clicking a day opens a popover/side panel showing:
  - Date (formatted: "Monday, 10 March 2026")
  - Public holiday name if applicable
  - List of people away: name, leave type (with colour dot), full/half day, duration ("3 of 5 days")
  - "Request Leave" shortcut pre-filled with this date

**Data fetching:**
- On month change: query leave_requests where status = approved AND date range overlaps the visible month
- Also query leave_public_holidays for the visible month
- Cache the current month data to avoid re-fetching on navigation back

**Performance:**
- Fetch all approved requests for the visible month in one query
- Use `start_date <= month_end AND end_date >= month_start` filter
- Build a day-to-absences map client-side

### 2. Balance Cards (Enhanced)

Upgrade the balance summary from Phase 1 into detailed balance cards.

**Balance card layout (one per leave type with a balance):**
- Leave type name + colour dot (left)
- Visual progress bar: used / total (full width)
  - Segments: used (solid colour), pending (striped/hatched), remaining (empty)
  - Colours: used = leave type colour, pending = lighter shade of type colour, remaining = light grey
- Numbers below progress bar:
  - "X of Y days used" (left-aligned)
  - "Z remaining" (right-aligned)
  - If carried_over > 0: "+ C carried over" annotation
- Status indicator:
  - Green ring: > 50% remaining
  - Yellow ring: 10-50% remaining
  - Red ring: < 10% remaining or zero

**Balance overview (above individual cards):**
- Summary row: "Total entitlement: X days | Used: Y | Pending: Z | Remaining: W"
- Across all leave types combined

**No balance state:**
- If a leave type has no balance record for the current year:
  - Show a muted card: "[Type Name] — No balance set for [Year]"
  - Admin link: "Set up balances" (if user has admin access)

### 3. Half-Day Calculation

Refine the days calculation utility from Phase 1.

**Updated `src/lib/dates.ts`:**

```typescript
interface DaysCalculation {
  totalWeekdays: number;        // Weekdays in range (Mon-Fri)
  publicHolidaysInRange: number; // Public holidays on weekdays in range
  halfDayAdjustment: number;    // 0, 0.5, or 1.0 (sum of half-day deductions)
  daysCount: number;            // Final: weekdays - holidays - halfDays
  breakdown: DayDetail[];       // Per-day breakdown for calendar display
}

interface DayDetail {
  date: Date;
  isWeekday: boolean;
  isPublicHoliday: boolean;
  holidayName?: string;
  portion: 0 | 0.5 | 1;  // 0 = not counted, 0.5 = half day, 1 = full day
}

function calculateLeaveDays(
  startDate: Date,
  endDate: Date,
  isHalfDayStart: boolean,
  isHalfDayEnd: boolean,
  publicHolidays: PublicHoliday[]
): DaysCalculation;
```

**Calculation rules:**
1. Iterate each day from start to end (inclusive)
2. Skip weekends (Saturday, Sunday) — portion = 0
3. Skip public holidays that fall on weekdays — portion = 0
4. First day: if isHalfDayStart → portion = 0.5, else portion = 1
5. Last day: if isHalfDayEnd → portion = 0.5, else portion = 1
6. Single day (start === end): if isHalfDayStart OR isHalfDayEnd → portion = 0.5
7. Sum all portions = daysCount

**Display in request form:**
- Show the DayDetail breakdown as a mini-calendar:
  - "Mon 10 Mar — Full day"
  - "Tue 11 Mar — Full day"
  - "Wed 12 Mar — Public Holiday (excluded)"
  - "Thu 13 Mar — Full day"
  - "Fri 14 Mar — Half day (morning)"

### 4. Public Holidays Management

Admin page section for managing organisation public holidays.

**Public holidays list (in /admin):**
- Table: name, date (formatted), recurring toggle, country code
- Sort by date ascending
- Group by year (collapsible)
- "Add Holiday" button → modal

**Add/Edit Public Holiday Modal:**
- Name (text input, required — e.g. "Christmas Day")
- Date (date picker, required)
- Is recurring (toggle — if true, repeats every year on the same month/day)
- Country code (optional text input — e.g. "AU", "US", "GB")

**Recurring logic:**
- If is_recurring = true: when loading holidays for a year, generate entries for that year from the stored month/day
- Display: show the recurring icon and "Repeats annually" label
- Edit: changing the date on a recurring holiday changes the base month/day for all future years

**Public holiday on calendar:**
- Shown as a distinct banner across the day cell
- Light neutral background (not leave-type coloured)
- Holiday name in small text
- Public holidays don't count against leave balances

**Delete holiday:**
- Confirm dialog: "Delete [Holiday Name]? This won't affect existing leave requests."
- If recurring: "This will stop [Holiday Name] from appearing in future years."

### 5. Year Navigation

Add year context to balances and calendar.

**Year picker:**
- Dropdown or stepper control showing the current year (default: current year)
- Available on: My Leave page (balances + requests), Calendar page, Admin (balances)
- Changing year: re-fetches balances for that year, filters requests to that year

**Year rollover considerations:**
- Balances are per year — year change loads different balance records
- Requests can span years (e.g., Dec 28 to Jan 3) — show in both years
- Carried-over days appear in the new year's balance record

---

## Acceptance Criteria

- [ ] Team calendar renders correct month grid with day cells
- [ ] Navigation: prev/next month, today button work correctly
- [ ] Approved leave requests show as coloured pills on correct day cells
- [ ] Leave pills use the correct leave type colour
- [ ] Half-day requests show half-filled or AM/PM indicator
- [ ] Public holidays show as distinct banners on calendar days
- [ ] "+N more" shown when > 3 people away on same day
- [ ] Day click popover shows list of people away with details
- [ ] Balance cards show correct totals: total, used, pending, remaining
- [ ] Progress bar segments: used (solid), pending (striped), remaining (empty)
- [ ] Balance status indicator: green > 50%, yellow 10-50%, red < 10%
- [ ] Carried-over days shown in balance card
- [ ] Days calculation excludes weekends
- [ ] Days calculation excludes public holidays
- [ ] Half-day start/end correctly adjusts days count
- [ ] Single-day half-day request = 0.5 days
- [ ] Request form shows per-day breakdown
- [ ] Public holidays CRUD: add, edit, delete
- [ ] Recurring public holidays generate for current year
- [ ] Year picker changes balance and request context
- [ ] Calendar data loads efficiently (single query per month)
- [ ] Empty state: "No one is away this month" on calendar
- [ ] Empty state: no balances configured message
