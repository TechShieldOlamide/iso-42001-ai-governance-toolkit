# 01. AI Governance & Policy

The foundation of ISO 42001, does the organization have real, accountable ownership of how it develops or uses AI, or is AI governance something everyone assumes someone else is handling.

## AI Policy

- [ ] A written AI policy exists, defining what the organization will and won't do with AI (acceptable use, prohibited use cases, approval requirements for new AI deployments).
- [ ] The policy is specific to how the organization actually uses AI, not a generic downloaded template. An organization fine-tuning its own models has different obligations than one using third-party AI APIs for internal productivity.
- [ ] The policy is communicated to and understood by the people actually building or deploying AI systems, not just filed with legal/compliance.
- [ ] The policy is reviewed on a defined cadence, AI capabilities and risks change fast enough that an annual review is often insufficient on its own.

**Common gap:** an AI policy exists because someone was told to write one, but it doesn't reflect what teams are actually doing with AI day to day, so it's functionally decorative.

## Roles and Accountability

- [ ] A specific person or function is accountable for the AI Management System (AIMS), not "the whole team" or "everyone."
- [ ] There's a documented escalation path for AI-related risk concerns, if an engineer or product manager has a concern about an AI system's behavior, they know who to raise it with.
- [ ] Leadership has visibility into AI governance status, not just technical teams. ISO 42001 expects top management involvement, not delegation-and-forget.
- [ ] Roles are defined for the full AI lifecycle: who approves a new AI use case, who monitors deployed systems, who's responsible when something goes wrong.

## Organizational AI Objectives

- [ ] The organization has articulated what it's actually trying to achieve and avoid with AI, beyond "use AI safely and responsibly" as an unspecific goal.
- [ ] Objectives are measurable where possible (e.g., specific bias testing thresholds, specific human review requirements for certain decision types), not purely aspirational language.
- [ ] AI objectives are connected to broader organizational risk appetite, an organization with low risk tolerance for automated decisions affecting customers should have visibly stricter AI governance than one using AI purely for internal tooling.

## Third-Party and Vendor AI

- [ ] The organization has an inventory of third-party AI tools and models in use across the business, not just internally built systems. Shadow AI (unsanctioned tool adoption) is a governance gap even when the AI itself isn't the organization's own.
- [ ] Vendor AI tools are assessed against the same governance expectations as internally built systems before approval, not assumed safe because a reputable vendor built them.

---

**Sources:** ISO/IEC 42001:2023; general AI governance best practice. Verify current requirements directly against the published standard, as interpretation and guidance continue to develop.

[← Back to main toolkit](../README.md)
