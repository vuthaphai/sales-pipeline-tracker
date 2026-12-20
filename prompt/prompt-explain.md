# Prompt Explanation

## Original Prompt
This is my intent:

> Build me a simple sales pipeline tracker as an artifact that I can open on my phone. Each deal has a company name, a contact, a value in dollars and a stage: Lead, Qualified, Proposal, Won or Lost. Show the deals in columns by stage, let me move a deal to the next stage with one tap, and show the total value of each stage at the top. Also show the number of deals in each stage (item count), both in each stage column header and in the top pipeline summary. Start it with five example deals so I can see how it works, and make it easy to use on a small screen.

Do not start development yet. First, please write a detailed Spec and get my OK.

--next--
OK that’s approved. Don’t start the build yet. First, please write a detailed Plan with success criteria.
--next--
OK – please start the build

---

## 1) `prompt-po.md` vs original prompt

### Original prompt
- Short, natural-language request
- Good for quickly telling the app idea
- Leaves some behavior open to interpretation (ambiguous), for example:
  - Is `Lost` a final stage?
  - Should add/edit/delete be included?
  - Should data persist after refresh?
  - Should it support only phone, or also tablet/desktop?

### `prompt-po.md`
- More structured and implementation-ready
- Uses explicit requirement bullets
- Defines clear stage flow and final states:
  - `Lead -> Qualified -> Proposal -> Won`
  - Non-final deals can be marked `Lost`
  - `Won` and `Lost` are final stages
- Explicitly includes:
  - Top **Pipeline Totals** summary
  - Add/Edit/Delete actions
  - Local storage persistence
  - Responsive behavior (phone/tablet/desktop)

### Why `prompt-po.md` is better for building
- Reduces ambiguity and misinterpretation
- Makes implementation and validation straightforward
- Produces more consistent output across different coding agents/models

---

## 2) What prompting technique is used in `prompt-po.md`?

It uses a **structured specification prompt** technique (PRD-lite), also called:
- **Spec-driven prompting**
- **Constraint-based prompting**

Instead of only describing the idea, it converts intent into:
- Explicit requirements
- Rules/flows
- Data constraints
- UX/responsiveness constraints

### Benefit of this technique
- Higher reliability for code generation
- Fewer back-and-forth corrections
- Easier handoff to developers/agents and easier testing

---

## 3) Business context for the stage options

These options match a **human-driven B2B sales process** where deals don’t move perfectly forward.

Typical businesses that use this:
- **Software/SaaS sales** (selling subscriptions to companies)
- **Agencies/consulting firms** (service contracts)
- **IT vendors/equipment suppliers**
- **Commercial real estate brokers**
- **Wholesale/distribution account sales**

Why these options are realistic:
- **Move Forward**: normal progression as confidence increases.
- **Back**: real deals often regress (budget cut, new decision maker, missing requirement).
- **Mark as Lost**: customer says no, delays indefinitely, or chooses competitor.
- **Edit/Delete**: update bad data or remove duplicate/test deals.

So this is a practical “small CRM-style pipeline” flow for businesses with relationship-based sales cycles, not one-click e-commerce.