# CCP § 473.5 Deadline Assistant

> **Mission:** Give California tenants a *clear, authoritative* last day to file for relief from a default or default judgment—​in under two minutes and without legal jargon.

---

## Why It Matters 💡
| Reality | Impact |
|---------|--------|
| Tenants often discover a default judgment **weeks late** and don’t know which clock (2 years vs. 180 days) controls. | Missed filings → loss of housing, wage garnishment, negative credit. |
| Legal‑aid staff spend **20‑30 min** per intake just doing date math. | Fewer clients served; staff burnout. |
| Most online tools ignore the **dual‑clock rule** in § 473.5(b). | Bad advice → malpractice risk. |

*Our wizard reduces that cognitive burden to four quick questions and outputs one statute‑cited deadline plus plain‑English next steps.*

---

## Primary Personas
| Persona | Pain Point | Goal |
|---------|------------|------|
| **Tenant (self‑help)** | Confusing paperwork; fears missing the window. | Clear deadline & steps in ≤ 2 min. |
| **Legal‑Aid Intake** | Manual date math slows triage. | Instant viability check. |
| **Pro Bono Attorney** | Needs defensible dates for declarations. | Statute‑cited calculation to paste. |

---

## Journey Map (30‑Second View)

```mermaid
flowchart LR
    A["Landing<br/>Find Your Last Day"] --> B["Step 1:<br/>Doc Type"]
    B --> C["Step 2:<br/>Notice?"]
    C --> D["Step 3:<br/>Dates"]
    D --> E["Step 4:<br/>Result"]
