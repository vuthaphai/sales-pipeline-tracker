# Sales Pipeline Tracker — Product Spec (Approved Draft)

## 1) Goal
Build a simple, mobile-first sales pipeline tracker as a single-file web artifact that can be opened easily on phone browsers, while also working well on tablet/iPad and desktop.

---

## 2) Users and Use Cases
- **Primary user:** Individual seller/founder tracking deals quickly.
- **Key tasks:**
  1. View all deals grouped by pipeline stage.
  2. See dollar totals by stage instantly.
  3. Advance a deal with one tap.
  4. Mark a deal as lost.
  5. Add, edit, and delete deals.
  6. Keep data after refresh/reopen.

---

## 3) Data Model
Each deal contains:
- `id` (integer, unique)
- `company` (string, required)
- `contact` (string, required)
- `value` (number, required, > 0, USD)
- `stage` (enum: `Lead | Qualified | Proposal | Won | Lost`)

Starter data:
- App initializes with 5 sample deals on first load.

---

## 4) Stage Rules
- Main progression path:
  - `Lead -> Qualified -> Proposal -> Won`
- Backward path:
  - `Qualified -> Lead`
  - `Proposal -> Qualified`
  - `Won -> Proposal`
  - `Lost -> Proposal` (re-open path)
- `Lost` remains an alternate outcome stage, but can be reopened back to `Proposal`.

Actions per deal:
- Show **Move to Next Stage** when a forward stage exists.
- Show **Move Back** when a previous stage exists.
- Show **Mark as Lost** for non-final forward stages (`Lead`, `Qualified`, `Proposal`).
- `Won` and `Lost` have no forward move.

---

## 5) UI Requirements
### 5.1 Board Layout
- Show 5 columns: Lead, Qualified, Proposal, Won, Lost.
- Each column lists its deals as cards.
- Each card shows:
  - Company name
  - Contact name
  - Deal value
  - Stage action buttons
  - Edit/Delete actions

### 5.2 Totals
- Show **stage total** in each column header.
- Show **stage item count** in each column header.
- Show a **Pipeline Totals summary** section with:
  - Total pipeline value
  - Total pipeline item count
  - Total for each stage
  - Item count for each stage
- Totals update immediately after any data change.

### 5.3 Deal Management Form
- Inputs:
  - Company (text)
  - Contact (text)
  - Value (number)
  - Stage (select)
- Modes:
  - Add mode (default)
  - Edit mode (when user taps Edit)
- Include Cancel Edit action.

### 5.4 Validation and Feedback
- Required: company, contact, value, stage.
- Value must be numeric and > 0.
- Show clear status messages for add/update/delete/save errors.

---

## 6) Persistence
- Use browser `localStorage`.
- On load:
  - If valid saved data exists, use it.
  - If no saved data, seed with 5 sample deals.
  - If saved data is malformed, reset safely to sample deals and show a warning message.

---

## 7) Responsive Behavior
- **Phone (small screens):**
  - Horizontal swipe board for columns.
  - Touch-friendly buttons and spacing.
- **Tablet/iPad:**
  - Multi-column responsive grid (less cramped than phone).
- **Desktop:**
  - Full-width board optimized for larger screens.

---

## 8) Technical Constraints
- Single-file deliverable: `index.html` (HTML + CSS + JS inline).
- No backend required.
- No external dependencies required.

---

## 9) Acceptance Criteria
1. App opens from one HTML file in a browser.
2. Exactly 5 stages are shown as columns.
3. 5 starter deals appear on first launch.
4. Deals can move forward only through Lead→Qualified→Proposal→Won.
5. Deals can move backward when a previous stage exists.
6. Non-final forward stages can be marked Lost directly.
7. Lost deals can be reopened by moving back to Proposal.
8. Column totals and summary totals always reflect current data.
9. User can add/edit/delete deals.
10. Data persists after refresh via localStorage.
11. Layout remains usable on phone, tablet/iPad, and desktop.

---

## 10) Out of Scope (v1)
- Multi-user sync/cloud database
- Authentication
- Drag-and-drop Kanban
- Advanced analytics/charts
- CSV import/export
