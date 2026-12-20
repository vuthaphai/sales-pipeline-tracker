Build a simple Sales Pipeline Tracker as a single-file web artifact that works on phone, tablet/iPad, and desktop.

Each deal has company name, contact, value (USD), and stage: Lead, Qualified, Proposal, Won, or Lost.

Requirements:
- Show deals in columns grouped by stage.
- Show per-stage totals at each column header.
- Show per-stage item counts (number of deals) at each column header.
- Add a top "Pipeline Totals" summary that shows:
  - Total pipeline value
  - Total pipeline item count
  - Total value for each stage (Lead, Qualified, Proposal, Won, Lost)
  - Item count for each stage
- One-tap stage actions:
  - Lead -> Qualified -> Proposal -> Won
  - Allow moving backward one stage when applicable
  - For Lost stage, allow moving back to Proposal (re-open)
  - Mark non-final deals as Lost
  - Won and Lost have no forward move
- Include add/edit/delete deal actions.
- Start with five sample deals.
- Persist data in browser local storage.
- Keep UI touch-friendly and easy to read on small screens.