# CCP § 473.5 Deadline Assistant

> **Mission:** Give tenants facing eviction a *clear, authoritative* last‑day‑to‑file date for a motion to set aside a default/default‑judgment—​in under two minutes and with zero legal jargon.

---

## Why This Matters 💡
| Current reality | Impact |
|-----------------|--------|
| Tenants often learn about a default judgment **weeks late** and cannot tell which of two statutory deadlines applies. | Missed filings → loss of housing, wage garnishment, and negative credit hits. |
| Legal‑aid staff spend **20‑30 min** per intake just calculating dates. | Reduced capacity ✕ fewer clients served. |
| Online “deadline calculators” rarely handle the **dual‑clock rule** (2 years *vs.* 180 days after written notice). | Wrong advice → malpractice risk. |

Our wizard collapses that cognitive burden into **four lightweight questions** and outputs a single, statute‑backed deadline plus plain‑English next steps.

---

## Primary Personas

| Persona | Pain Point | Desired Outcome |
|---------|------------|-----------------|
| **Tenant (self‑help)** | Confused by court paperwork; fears missing the last day to act. | A clear filing deadline & instructions in ≤ 2 minutes. |
| **Legal‑Aid Intake Worker** | Manual date math slows triage; heavy caseload. | Quick, trustworthy deadline to decide if the case is still viable. |
| **Pro Bono Attorney** | Needs defensible dates for a motion packet. | Statute‑cited calculation they can drop into a declaration. |

---

## User Journey at a Glance

```mermaid
graph TD
    A[Landing<br/>“Find Your Last Day”] --> B[Step 1:<br/>Identify court document]
    B --> C[Step 2:<br/>Did you get a written Notice of Entry?]
    C --> D[Step 3:<br/>Enter relevant date(s)]
    D --> E[Step 4:<br/>Results screen with deadline,<br/>statutory citation, next steps,<br/>copy‑to‑clipboard summary]
