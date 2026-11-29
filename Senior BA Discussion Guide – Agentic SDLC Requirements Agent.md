# Senior BA Discussion Guide – Agentic SDLC Requirements Agent

## Context

- **Domain:** Payments
- **Goal:** Understand how requirements really flow today, where BAs lose time, and where a requirements agent could genuinely help.
- **Approach:** Ask for real examples rather than opinions. Treat my current assumptions as hypotheses to test, not facts.

## Assumptions to Test

- Requirements move through a relay (PO → solution lead / BA → dev and QA), and context is lost at each handoff.
- Teams use different tools (Jira, GitHub, Excel) and different working styles.
- Most change in payments is non-optional (scheme, regulatory, security, end-of-life) rather than new features.
- The biggest delays sit before coding: elicitation, impact analysis and TISO / BISO approvals.

## Questions

### 1. How requirements actually flow (must cover)

- What is the official process, and what really happens?
- Who starts a change, and in what form (one-liner, email, call, ticket)?
- Where does context get lost between roles?

### 2. Grounding and feasibility

- When you check how the current system behaves, where do you lose the most time?
- What do you trust as the source of truth: code, API schemas, Confluence, people?
- How often is a requirement rejected late because of a constraint nobody checked?

### 3. Agile in banking

- What parts of agile work well here, and where do teams resist it?
- Does every team work and track requirements differently?
- What kinds of change are most common in payments: scheme or regulatory changes, or new features?

### 4. Governance and security gates

- How do TISO, BISO and compliance reviews work today?
- Where is approval evidence kept (email, ServiceNow, spreadsheets)?
- Which steps are the slowest or the most manual?

### 5. Where an agent could help (must cover)

- Walk me through your last tricky change. Where did you get stuck or have to wait?
- Which parts of your week feel repetitive?
- What would you need to see before you'd trust an agent-drafted BRD?

## Design Principles to Validate

- Build primarily for BAs, POs and compliance officers, not to compete with coding agents.
- Keep teams on their existing tools; centralise only the approval gates.
- The agent prepares and routes reviews; humans approve under their own identity.
- Every requirement links back to its source (email, thread, meeting).

## Notes

*To be filled in during the meeting.*
