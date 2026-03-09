# Service Catalog
## MarTech Platform Team

This catalog describes the supported capabilities the MarTech Platform Team exposes to partner teams.

---

## 1) Event Tracking Contract Service

**Purpose**  
Standardize product and marketing event collection so downstream reporting, attribution, experimentation, and lifecycle workflows do not collapse under schema drift.

**Supports**
- New event definitions
- Property changes
- Event deprecation
- Validation rules
- Tracking plan QA

**Does not support**
- Retroactive backfills without approved business case
- Free-form naming exceptions
- Production instrumentation with no owner

**Primary artifacts**
- Tracking plan
- Event schema contract
- Validation rule set
- QA checklist
- Change log

**Consumer path**
1. Use `templates/event-request-template.md`
2. Submit in work queue
3. Implement against contract
4. Clear QA validation
5. Launch

**Owner**
- Tracking Lead

**SLE**
- Response: 1 business day
- Standard fulfillment: 3 business days

---

## 2) Audience Definition Service

**Purpose**  
Publish canonical, reusable audience definitions with explicit logic, refresh cadence, and allowed destinations.

**Supports**
- New audience requests
- Reusable segment definitions
- Refresh cadence changes
- Activation mapping

**Does not support**
- One-off spreadsheet audiences as standard operating model
- Undefined “high intent” or “engaged user” requests
- Unowned or unreviewed audience logic

**Primary artifacts**
- Audience contract
- Eligibility rules
- Refresh SLA
- Activation mapping
- Steward owner

**Owner**
- Audience Product Manager

**SLE**
- Response: 1 business day
- Standard fulfillment: 5 business days

---

## 3) Consent and Identity Service

**Purpose**  
Provide approved patterns for consent capture, propagation, suppression, and identifier use.

**Supports**
- Consent signal implementation
- Regional compliance mapping
- Identity stitching rules
- Access approval patterns

**Does not support**
- Workarounds that bypass consent checks
- Hidden identifiers
- New collection points without review

**Primary artifacts**
- Consent contract
- Allowed identifier matrix
- Regional decision matrix
- Access control rules
- Audit log requirements

**Owner**
- Privacy Platform Lead

**SLE**
- Response: same business day for compliance-impacting items
- Fulfillment: risk-based

---

## 4) Experimentation Enablement

**Purpose**  
Standardize experiment setup, hypothesis quality, exposure logging, and readout mechanics.

**Supports**
- A/B test design review
- Success metric review
- Exposure event standards
- Flag governance

**Does not support**
- “Ship it and we’ll figure out measurement later”
- Untagged launches
- Permanent flags disguised as experiments

**Primary artifacts**
- Experiment intake
- Success metric schema
- Flag ownership record
- Rollout checklist
- Readout template

**Owner**
- Experimentation PM

**SLE**
- Response: 2 business days
- Standard fulfillment: 5 business days

---

## 5) Campaign Governance Service

**Purpose**  
Standardize campaign identifiers, metadata, and routing to reduce attribution cleanup and reporting disputes.

**Supports**
- UTM governance
- Channel taxonomy
- Landing page metadata standards
- Creative metadata requirements

**Does not support**
- Nonstandard UTMs without exception approval
- Last-minute naming changes after launch
- Manual data cleanup as a default fix

**Primary artifacts**
- UTM standard
- Campaign metadata rules
- Channel taxonomy
- Validation checklist

**Owner**
- Campaign Operations Manager

**SLE**
- Response: 1 business day
- Standard fulfillment: 2 business days
