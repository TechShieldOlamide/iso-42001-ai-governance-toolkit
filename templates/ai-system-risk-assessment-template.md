# AI System Risk Assessment Template

Use this for a specific AI system, before deployment and periodically afterward. Copy and fill in for the actual system, an unfilled template is not a risk assessment.

---

## 1. System Overview

**System name:** [ ]
**Owner:** [ ]
**Date of assessment:** [ ]
**Purpose of the system:** [ ] (What does it do, and what decision or output does it produce?)
**Underlying model:** [ ] (Internally built, fine-tuned third-party model, or unmodified third-party API)

## 2. Use Case Classification

- [ ] Does this system make or materially influence decisions about individuals (employment, credit, healthcare, legal, access to services)? If yes, this is a high-risk/consequential use case requiring elevated scrutiny.
- [ ] Who are the affected parties? (Customers, employees, the public, internal staff only)
- [ ] What's the scale of use? (Number of people affected, frequency of decisions made)

## 3. Risk Identification

| Risk Category | Applicable? | Description |
|---|---|---|
| Incorrect/hallucinated output | | |
| Bias / disparate impact across groups | | |
| Data privacy exposure | | |
| Model drift over time | | |
| Adversarial manipulation (prompt injection, data poisoning) | | |
| User overreliance on AI output | | |
| Lack of explainability for affected individuals | | |

## 4. Likelihood and Impact

For each applicable risk identified above:

| Risk | Likelihood (Low/Med/High) | Impact (Low/Med/High) | Overall Risk Level |
|---|---|---|---|
| | | | |

## 5. Existing Controls

| Risk | Current Control | Effective? |
|---|---|---|
| | | |

## 6. Treatment Plan

| Risk | Treatment (Mitigate/Accept/Transfer/Avoid) | Action | Owner | Target Date |
|---|---|---|---|---|
| | | | | |

## 7. Human Oversight Requirements

**Is human review required before this system's output takes effect?** [ ]
**If yes, describe the review process:** [ ]
**Escalation path if the AI output is disputed:** [ ]

## 8. Monitoring Plan

**What will be monitored post-deployment?** [ ]
**Monitoring frequency:** [ ]
**Trigger for re-assessment:** [ ] (e.g., significant data change, observed performance issue, expanded use case)

## 9. Sign-off

**Assessed by:** [ ]
**Approved by:** [ ]
**Next review date:** [ ]

---

[← Back to main toolkit](../README.md)
