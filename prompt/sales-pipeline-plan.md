# Sales Pipeline Tracker — Implementation Plan (Pre-Build)

Status: Planning only. No development starts until explicit approval.

## 1) Plan Objective
Deliver a simple, reliable, single-file web app (`index.html`) for tracking sales deals by pipeline stage, optimized for phone first and responsive on tablet/iPad and desktop.

---

## 2) Implementation Phases

### Phase 1 — App Shell and Data Foundations
Tasks:
1. Create single-page structure (`header`, controls section, totals summary section, pipeline board section).
2. Define stage constants (`Lead`, `Qualified`, `Proposal`, `Won`, `Lost`) and progression map.
3. Define in-memory deal model and starter dataset (5 example deals).
4. Add utility helpers for:
   - Currency formatting (USD)
   - Stage total calculation
   - Pipeline total calculation

Success criteria:
- App renders without errors.
- Exactly 5 stages are defined and available.
- Starter dataset contains 5 valid deals with required fields.

---

### Phase 2 — Pipeline Board Rendering
Tasks:
1. Render 5 columns by stage.
2. Render deal cards inside each stage column.
3. Show stage totals in each column header.
4. Show “No deals” state for empty columns.

Success criteria:
- Each deal appears in the correct column.
- Stage totals equal the sum of card values in that column.
- Empty columns show an explicit empty-state label.

---

### Phase 3 — Stage Transition Actions
Tasks:
1. Add one-tap “Move to next stage” for `Lead`, `Qualified`, `Proposal`.
2. Add one-tap “Mark as Lost” for non-final stages.
3. Enforce terminal behavior for `Won` and `Lost`.
4. Re-render totals and board immediately after action.

Success criteria:
- Allowed transitions follow: `Lead -> Qualified -> Proposal -> Won`.
- Non-final deals can be set to `Lost`.
- `Won` and `Lost` cannot progress further.
- UI updates instantly with correct totals.

---

### Phase 4 — Deal CRUD (Add/Edit/Delete)
Tasks:
1. Add deal form with fields: company, contact, value, stage.
2. Implement add flow with validation.
3. Implement edit flow (load selected deal into form, update, cancel edit).
4. Implement delete flow.
5. Add clear status messaging for outcomes/errors.

Success criteria:
- Add creates a visible new deal with valid values.
- Edit updates only the selected deal.
- Delete removes only the selected deal.
- Validation blocks invalid submissions and shows clear feedback.

---

### Phase 5 — Pipeline Totals Summary
Tasks:
1. Add top “Pipeline Totals” summary strip/cards.
2. Show:
   - Total pipeline value
   - Total value per stage
3. Keep summary synced with every mutation.

Success criteria:
- Summary totals always match board data.
- Totals refresh after add/edit/delete/move/lost actions.

---

### Phase 6 — Persistence (localStorage)
Tasks:
1. Save deals after every successful mutation.
2. Load from localStorage on startup.
3. Seed starter data only when no saved data exists.
4. Validate loaded payload; recover safely on malformed data.

Success criteria:
- Deals persist across refresh/reopen.
- First launch seeds starter deals once.
- Malformed persisted data is recovered safely (reset + warning).

---

### Phase 7 — Responsive UX and Accessibility
Tasks:
1. Phone-first layout with swipeable board.
2. Tablet/iPad responsive multi-column layout.
3. Desktop full-width readable board.
4. Ensure touch target sizes, spacing, and readable typography.
5. Add lightweight semantic/ARIA labels where applicable.

Success criteria:
- Phone usage is comfortable without zooming.
- Tablet/desktop layouts avoid cramped content.
- Core actions are discoverable and usable by touch.

---

### Phase 8 — Final Verification and Packaging
Tasks:
1. Run manual checklist against acceptance criteria.
2. Confirm no console errors on core interactions.
3. Create final deliverable artifact (`index.html`).
4. Optionally package a ZIP for easy sharing/deploy.

Success criteria:
- All acceptance criteria pass.
- Deliverable opens directly in browser.
- No critical errors during normal usage flows.

---

## 3) Cross-Phase Quality Controls
1. Keep scope strictly within approved spec.
2. Do not introduce backend or external dependencies.
3. Prefer clear, maintainable vanilla HTML/CSS/JS.
4. Update status/error messages explicitly (no silent failures).

---

## 4) Master Success Criteria (Release Gate)
Build is considered complete only when all are true:
1. Single-file app opens and runs in browser.
2. Five stage columns are present and correct.
3. Five starter deals appear on first launch.
4. Stage transitions enforce the approved rules.
5. Stage totals and top pipeline totals are always accurate.
6. Add/Edit/Delete all function correctly with validation.
7. Data persists across refresh via localStorage.
8. App is usable on phone, tablet/iPad, and desktop.
9. No blocking UI or JS errors in core workflows.

---

## 5) Out of Scope (v1)
- Multi-user collaboration
- Authentication
- Cloud sync/backend database
- Drag-and-drop
- Analytics dashboards/charts
- CSV import/export
