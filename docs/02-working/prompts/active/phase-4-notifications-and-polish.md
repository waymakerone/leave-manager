---
sync:
  type: doc
  layer: Leave Manager
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-reports-and-admin"]
  started_at: null
  completed_at: null
---

# Phase 4: Notifications & Polish

**Goal:** Email notifications on request/approval/rejection, Commander Calendar event creation for approved leave, a dashboard pulling together balance, pending requests, and team absence, mobile-responsive layouts, and deploy-ready configuration.

**PRD Reference:** `docs/01-planning/product-requirements/leave-manager-prd.md` — Phase 4

---

## What to Build

### 1. Email Notifications

Send email notifications at key points in the leave workflow.

**Notification triggers:**

**On request submission (to manager):**
- Subject: "[Name] requested [X] days [Leave Type] — [Dates]"
- Body: requester name, leave type, dates, days count, reason
- Action button: "Review Request" → link to approvals page
- Sent to: the requester's manager (use Clerk org metadata or a configured manager)

**On approval (to requester):**
- Subject: "Your [Leave Type] request has been approved"
- Body: leave type, dates, days count, approved by name
- Action button: "View Request" → link to my leave page
- Sent to: the requester

**On rejection (to requester):**
- Subject: "Your [Leave Type] request was not approved"
- Body: leave type, dates, days count, rejected by name, rejection reason
- Action button: "View Request" → link to my leave page
- Sent to: the requester

**Implementation:**
- Use a notification service module: `src/services/notifications.ts`
- Call an edge function (or use Commander Journeys if available) to send email
- Fallback: if email is not configured, show an in-app notification banner
- Email template: clean, branded, with Waymaker logo, action button, and plain text footer

**In-app notification (fallback/complement):**
- Notification bell icon in the header
- Badge count for unread notifications
- Dropdown showing recent notifications: "[Name] requested 5 days Annual Leave" etc.
- Clicking a notification navigates to the relevant page

### 2. Commander Calendar Integration

Create Commander Calendar events for approved leave so absences appear in the team's shared calendar.

**On leave approval:**
1. Create a Commander Calendar event:
   - Title: "[Name] — [Leave Type]"
   - Start: request start_date
   - End: request end_date
   - All-day: true
   - Colour: leave type colour
   - Description: "Leave request approved. [Days] days [Leave Type]."
   - Calendar event ID: store on the leave_request record as `calendar_event_id`

**On leave cancellation (approved request cancelled):**
1. If calendar_event_id exists on the request:
   - Delete the Commander Calendar event
   - Clear calendar_event_id from the request

**Calendar event update:**
- If a request is modified after approval (date change by admin): update the calendar event dates

**Implementation:**
```typescript
// Create calendar event for approved leave
async function createCalendarEvent(request: LeaveRequest, leaveType: LeaveType, userName: string): Promise<string> {
  const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-calendar-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
    },
    body: JSON.stringify({
      action: 'create',
      data: {
        title: `${userName} — ${leaveType.name}`,
        start_date: request.start_date,
        end_date: request.end_date,
        all_day: true,
        colour: leaveType.colour,
        description: `Leave request approved. ${request.days_count} days ${leaveType.name}.`,
      },
    }),
  })
  const { id } = await res.json()
  return id // Store as calendar_event_id on the leave_request
}
```

**Data model addition to leave_requests:**
- `calendar_event_id` (text, nullable) — Commander Calendar event ID for approved leave

### 3. Dashboard (/dashboard)

A summary view pulling together all leave data for the current user and team.

**Layout — grid of cards:**

**Row 1: My Balance Summary (full width)**
- Horizontal strip of balance pills, one per leave type:
  - Leave type colour dot + name
  - "X remaining of Y" in bold
  - Mini progress bar
- If no balances: "No leave balances configured for [Year]"

**Row 2: Key Metrics (3 cards)**
- **Pending Requests** — count of my pending requests (click → my leave page)
- **Team Away Today** — count of people away today + list of names (click → calendar)
- **Next Leave** — my next upcoming approved leave: "[Type] — [Dates] ([X] days away)" or "No upcoming leave"

**Row 3: Upcoming Leave (full width card)**
- Next 14 days mini-calendar strip:
  - One cell per day, horizontal scroll
  - Each cell: day number, dots for people away (coloured by leave type)
  - Today highlighted
  - Click a day → calendar page for that date
- Below strip: list of upcoming leave entries (next 5):
  - "[Name] — [Type] — [Dates] ([X] days)"

**Row 4: My Leave History (full width card)**
- Last 5 leave requests:
  - Leave type colour dot, dates, days, status badge
  - Click → expand to full detail
- "View all" link → my leave page

**Row 5: Quick Actions (centered)**
- "Request Leave" button (primary, prominent)
- "View Calendar" button (secondary)
- "View Reports" button (secondary) — if admin

### 4. Mobile-Responsive Layouts

Ensure all views work well on mobile devices.

**My Leave page (mobile):**
- Balance cards: horizontal scroll strip (swipe between types)
- Requests list: card view instead of table
- Each card: leave type (colour bar on left), dates (prominent), days + status badge, reason (truncated)
- Floating action button: "+" to request leave

**Request Leave modal (mobile):**
- Full-screen modal on mobile
- Date pickers: native mobile date inputs
- Leave type: full-width dropdown
- Half-day toggles: clear checkbox with labels
- Live calculation: sticky footer showing days count and balance impact

**Team Calendar (mobile):**
- Week view instead of month view (horizontal space constraint)
- Or: month view with minimal cells (just dots, no names)
- Day tap: full-screen popover with who's away
- Swipe left/right: prev/next month

**Approval queue (mobile):**
- Card-based list
- Each card: requester name + avatar, type (colour dot), dates, days
- Swipe right → approve (green confirmation)
- Swipe left → reject (opens reason input)
- Or: tap card to expand → approve/reject buttons

**Dashboard (mobile):**
- Single column layout
- Balance pills: 2 per row
- Key metrics: full-width stacked cards
- Mini-calendar: horizontal scroll strip
- Quick actions: full-width buttons stacked

**Reports (mobile):**
- Summary table: horizontal scroll
- Or: card view per person with expandable leave type breakdown
- CSV export: same button, same functionality (downloads to device)

### 5. Loading States & Error Handling

**Loading skeletons:**
- Balance cards: animated pulse rectangles
- Request list: table row skeletons (5 rows)
- Calendar: grey grid with pulsing cells
- Dashboard: card skeletons matching layout

**Error boundaries:**
- Wrap each major section in an error boundary
- Friendly error message: "Something went wrong loading your leave data. Try refreshing."
- Retry button on error states
- Log errors to console with context (which API call failed, what data was being fetched)

**Empty states (comprehensive list):**
- My Leave: "No leave requests yet. Click 'Request Leave' to get started."
- Calendar: "No one is away this month."
- Approvals (pending): "No pending requests. Your team is all caught up."
- Approvals (history): "No recent leave decisions."
- Reports (annual): "No leave data for [Year]."
- Dashboard (team away): "No one is away today."
- Dashboard (upcoming): "No upcoming leave in the next 14 days."
- Admin (balances): "No balances configured. Set up initial balances for your team."

### 6. Toast Notifications

Show toast notifications for all user actions.

**Toast messages:**
- Request submitted: "Leave request submitted for approval" (green)
- Request cancelled: "Leave request cancelled" (blue)
- Request approved: "Leave approved for [Name]" (green)
- Request rejected: "Leave request rejected" (yellow)
- Leave type created: "[Type Name] created" (green)
- Leave type updated: "[Type Name] updated" (blue)
- Leave type deactivated: "[Type Name] deactivated" (yellow)
- Balance adjusted: "Balance updated for [Name]" (blue)
- Public holiday created: "[Holiday Name] added" (green)
- CSV exported: "Exported [X] records to CSV" (blue)
- Year rollover: "Balances created for [Year]" (green)

**Toast style:**
- Bottom-right position
- Auto-dismiss after 4 seconds
- Dismiss on click
- Icon: checkmark (green), info (blue), warning (yellow), error (red)

### 7. Final Polish & Deploy

- [ ] Keyboard shortcuts: Cmd+N (new request), Cmd+K (search/filter)
- [ ] URL-based state: calendar month in URL params for bookmarkable links
- [ ] Approvals count in sidebar badge
- [ ] Browser tab title: "Leave Manager — My Leave" etc.
- [ ] Favicon: emerald-coloured calendar icon
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration
- [ ] Verify all CRUD operations work end-to-end
- [ ] Test complete workflow: request → approve → calendar event → balance updated
- [ ] Test rejection workflow: request → reject → balance restored → resubmit
- [ ] Test cancellation: cancel pending → balance restored, cancel approved → balance restored + calendar event deleted

---

## Acceptance Criteria

- [ ] Email sent on request submission (to manager or configured recipient)
- [ ] Email sent on approval (to requester)
- [ ] Email sent on rejection (to requester, includes reason)
- [ ] Email template is clean and branded
- [ ] In-app notification bell shows unread count
- [ ] Commander Calendar event created on leave approval
- [ ] Calendar event has correct title, dates, colour
- [ ] Calendar event deleted when approved leave is cancelled
- [ ] calendar_event_id stored on leave_request record
- [ ] Dashboard loads with all sections: balance, metrics, upcoming, history, actions
- [ ] Dashboard balance pills show correct remaining days
- [ ] Team away today shows correct count and names
- [ ] Next leave shows upcoming approved leave
- [ ] Mini-calendar strip shows next 14 days with absence dots
- [ ] Mobile: balance cards scroll horizontally
- [ ] Mobile: request list shows as cards
- [ ] Mobile: full-screen request form with native date pickers
- [ ] Mobile: calendar shows week view or minimal month view
- [ ] Mobile: swipe approve/reject on approval cards
- [ ] Mobile: dashboard single column layout
- [ ] Loading skeletons on all data views
- [ ] Error boundaries with retry buttons
- [ ] Empty states for all views (comprehensive list above)
- [ ] Toast notifications for all actions
- [ ] Toasts auto-dismiss after 4 seconds
- [ ] Keyboard shortcuts: Cmd+N, Cmd+K
- [ ] Browser tab titles set per page
- [ ] Full workflow test: request → approve → calendar → balance ✓
- [ ] Rejection workflow test: request → reject → balance restored ✓
- [ ] Cancellation workflow test: cancel → balance restored → calendar event deleted ✓
- [ ] Deploy succeeds to Waymaker Host
