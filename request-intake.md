# Request Intake Model

Every request must include a business owner, due date, impact statement, and affected systems.

No owner means no request. Strange how accountability improves when names exist.

---

## Standard request fields

- **Request type**
- **Business owner**
- **Technical owner**
- **Requested launch date**
- **Business objective**
- **Primary KPI / success metric**
- **Systems affected**
- **Regions affected**
- **Privacy implications**
- **Dependencies**
- **Rollback plan**

---

## Intake routing rules

| Request type | Template | Queue |
|---|---|---|
| New event or schema change | `templates/event-request-template.md` | Martech / Tracking |
| New reusable audience | `templates/audience-request-template.md` | Martech / Audiences |
| Experiment design | `templates/experiment-intake-template.md` | Martech / Experimentation |
| Exception or waiver | `templates/exception-request-template.md` | Martech / Governance |

---

## Definition of Ready

A request is ready for work only if:
- Business owner is named
- Goal is stated
- Affected systems are listed
- Required fields are complete
- Compliance implications are declared
- Due date is realistic
- Existing contracts were reviewed first

---

## Escalate to a meeting only if:
- Request crosses 3 or more teams
- Privacy/legal interpretation is disputed
- Two valid owners disagree on the contract
- A launch blocker cannot be resolved async inside the stated SLE
