Build a simple **Sales Pipeline Tracker** as a single-file web artifact (`index.html`) that I can open on phone, tablet/iPad, and desktop.

## Core data model
Each deal has:
- `company` (string)
- `contact` (string)
- `value` in USD (number)
- `stage` (one of: `Lead`, `Qualified`, `Proposal`, `Won`, `Lost`)

## Required UI and behavior
- Show the pipeline as **columns by stage**.
- Show the **total deal value per stage** at each column header.
- Show the **number of deals per stage (item count)** at each column header.
- Start with **5 example deals** so the UI is populated on first load.
- One-tap stage actions:
  - Main flow: `Lead -> Qualified -> Proposal -> Won`
  - Allow moving backward one stage when applicable
  - For `Lost`, allow moving back to `Proposal` (re-open)
  - Non-final deals can be marked directly as `Lost`
  - `Won` and `Lost` have no forward move
- Add deal management:
  - Add a new deal
  - Edit an existing deal
  - Delete a deal

## Pipeline totals summary
- Add a top **Pipeline Totals** summary section.
- Show:
  - Total pipeline value
  - Total pipeline item count
  - Total value for each stage
  - Item count for each stage

## Persistence
- Save all deals in browser local storage.
- Reload from local storage on refresh.
- If saved data is invalid, reset safely to starter sample deals.

## Responsive layout
- **Phone:** horizontal swipe-friendly board.
- **Tablet/iPad:** responsive multi-column layout without cramped UI.
- **Desktop:** full board view optimized for wider screens.

## UX goals
- Keep controls finger-friendly and readable on small screens.
- Keep interactions simple, fast, and easy to understand.