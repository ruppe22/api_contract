# Governance

## 1) Versioning Policy

The Team API uses semantic-like versioning:

- **Major**: breaking change to a consumer-facing contract
- **Minor**: additive or materially clarifying change
- **Patch**: typo, process clarification, or non-breaking metadata update

### Notice periods
- Major: 30 calendar days
- Minor: 7 calendar days
- Patch: immediate

---

## 2) Breaking Change Rules

A breaking change includes:
- Renaming a required field
- Removing a supported field or audience
- Changing eligibility logic materially
- Changing a supported destination
- Tightening a validation rule in a way that blocks current consumers

Any breaking change must include:
- reason
- impact assessment
- migration steps
- deprecation date
- owner

---

## 3) Exception Policy

Exceptions are allowed only when:
- documented business value exceeds control cost
- risk is understood
- a named approver signs off
- an expiration date is set

No permanent “temporary exceptions.” That scam is older than enterprise software.

---

## 4) Approval Matrix

| Change type | Approver |
|---|---|
| New standard event | Tracking Lead |
| New canonical audience | Audience PM + Analytics Lead |
| Consent model change | Privacy Lead + Legal |
| Experimentation standard change | Product + Analytics |
| UTM taxonomy change | Campaign Ops Manager |

---

## 5) Deprecation Policy

Every deprecated item must include:
- last supported date
- replacement path
- migration owner
- impact scope
- notification date

Deprecated assets stay visible in the catalog until retired.
