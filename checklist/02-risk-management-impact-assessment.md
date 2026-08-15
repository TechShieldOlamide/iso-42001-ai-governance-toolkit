# 02. AI Risk Management & Impact Assessment

Generic IT risk management frameworks don't fully capture what's distinct about AI risk: model behavior can be unpredictable, can drift over time, and can produce harm that's diffuse (bias affecting a population) rather than a single clear security incident.

## AI-Specific Risk Identification

- [ ] Risk assessments for AI systems go beyond standard security/privacy risk (unauthorized access, data breach) to cover AI-specific risks: hallucination/incorrect output, bias and discriminatory outcomes, model drift, adversarial manipulation (prompt injection, data poisoning), and overreliance by users on AI output.
- [ ] Risk identification considers the specific use case, a customer-facing chatbot and an internal document summarization tool carry very different risk profiles even if built on the same underlying model.
- [ ] High-risk AI use cases (those affecting employment, credit, healthcare, legal outcomes, or other consequential decisions about individuals) are identified and flagged for elevated scrutiny, not treated the same as low-stakes internal tooling.

**Common gap:** treating "AI risk" as a subset of generic cybersecurity risk, missing the risks that are specific to how models actually fail (confidently wrong output, subtle bias, drift over time).

## Impact Assessment

- [ ] Before deploying a consequential AI system, an assessment is conducted covering who could be affected and how, not just whether the system is technically secure.
- [ ] Impact assessments consider disparate impact across different groups, not just aggregate accuracy or performance metrics. A model can have high overall accuracy while performing significantly worse for a specific subgroup.
- [ ] Assessments are revisited when the system, its training data, or its use case changes materially, not conducted once at launch and never again.

## Risk Treatment

- [ ] Identified AI risks have documented treatment plans: mitigate (add human review, adjust the model, restrict scope), accept (with documented justification), transfer, or avoid (don't deploy this use case).
- [ ] Mitigation isn't purely technical, human oversight, user disclosure ("this response was AI-generated"), and clear escalation paths for disputed AI decisions are all legitimate risk treatments alongside model improvements.
- [ ] Residual risk after treatment is explicitly documented and owned by someone, not left implicit.

## Ongoing Monitoring

- [ ] Deployed AI systems are monitored for performance degradation, drift, or emerging bias over time, not assessed once and assumed static.
- [ ] There's a defined process for what happens when monitoring reveals a problem: who's notified, what the remediation timeline looks like, whether the system is taken offline pending investigation.
- [ ] Monitoring includes a feedback channel for the people actually affected by AI decisions (customers, employees) to flag concerns, not just internal technical metrics.

---

**Sources:** ISO/IEC 42001:2023; general AI risk management practice.

[← Back to main toolkit](../README.md)
