# Frontend Architecture Proposal — Pre-Read

**Purpose of this session:** Evaluate the proposed architecture against the current production application on a defined set of architectural criteria. Implementation-level details, style preferences, and code-review-level feedback are valuable but out of scope for this session — we'll capture those separately for a dedicated code review pass once the architectural direction is agreed.

---

## Why we're revisiting the architecture

The current application was built to support two products sharing a codebase, under platform norms and team conventions that made sense at the time. One of those products has since moved to its own repo, but the shared build and shared patterns remain. This review isn't about relitigating those original decisions — it's about whether the current architecture fits what we need to build and maintain going forward.

---

## Evaluation Criteria

| # | Concern | Current Architecture | Proposed Architecture |
|---|---|---|---|
| 1 | **Separation of concerns** | Business logic embedded directly in components; some "shell" components approach 1,000 lines | UI components handle only UI; business logic lives in a service layer; data flow is unidirectional |
| 2 | **State management** | Custom events + HTML attributes, with an early, partial adoption of signals (no effect cleanup on disconnect, no computed signals) | Preact signals throughout, with lifecycle-managed effects handled at the base component level |
| 3 | **Style isolation** | 900+ uses of `!important`; style leakage in and out of the host page | Shadow DOM by default; design-system-agnostic theming via CSS custom properties (tokens) and `::part` for deeper consumer overrides |
| 4 | **Data manipulation** | Handled via ad hoc mapper functions, callable from anywhere including components | Replaced by computed signals; no data mutation in components |
| 5 | **Service/transport boundary** | No enforced boundary between UI and data access | Transport layer enforced via team rules/tooling; bypassing it requires deliberate action and passes through code review |
| 6 | **Forms & accessibility** | Inconsistent handling | `FormComponent` leverages `ElementInternals` / `formAssociated` where appropriate; accessibility is a stated non-negotiable in the team rules |
| 7 | **Component structure** | God-class "shell" components, tightly coupled, difficult to extend without wide-reaching changes | Atomic components, pure functions where possible |
| 8 | **Testability & coverage** | Low-to-mid 60% coverage; architecture makes isolated testing difficult | Low-to-mid 90% coverage in the current POC, largely a consequence of atomic, decoupled design |
| 9 | **Bundle size** | 2,101kb (includes legacy code for a product now maintained in a separate repo) | 36kb gzipped in current POC (not yet feature-complete; even accounting for growth, the gap is an order of magnitude) |
| 10 | **Scalability of change** | Tight coupling makes extending the app high-risk — small changes have wide, hard-to-predict blast radius | Enforced boundaries and atomic structure mean changes are localized and low-risk |
| 11 | **Team fit & tooling** | Patterns reflect a non-frontend-native origin, inconsistently applied | Built with the org's current AI-assisted workflows, skills, and rules in mind, making consistent adoption easier regardless of individual background |

---

## A note on scope for today

If a discussion point doesn't map to one of the rows above, we'll note it and carry it into the follow-up code review rather than working through it today. This isn't about dismissing the input — it's about making sure we leave this session with a clear answer on the architectural direction, which is what's needed to move the proposal forward.

## What I'm looking for from this session

Are there any architectural blockers to moving forward with this direction — separate from implementation details we've parked for the code review?
