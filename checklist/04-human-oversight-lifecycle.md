# 04. Human Oversight & System Lifecycle

An AI system that works well at launch can degrade, drift, or encounter situations its designers never anticipated. This section covers whether the organization has real, functioning human oversight, not just a stated commitment to "human-in-the-loop" that doesn't actually change how decisions get made.

## Human Oversight

- [ ] For consequential AI decisions (those materially affecting individuals), there's a genuine human review step, not a rubber-stamp approval where the human has no real ability or time to catch errors.
- [ ] Staff responsible for reviewing AI output are trained on the system's known limitations and failure modes, not just told to "check the AI's work" without guidance on what to look for.
- [ ] There's a clear, accessible process for someone affected by an AI decision to request human review or contest the outcome.
- [ ] Human oversight roles have genuine authority to override or halt an AI system's output, not just to note disagreement after the fact.

**Common gap:** "human-in-the-loop" exists on paper (a person technically clicks approve), but in practice reviewers are incentivized to move fast and rarely substantively question the AI's output, so the oversight is nominal rather than real.

## AI System Lifecycle Management

- [ ] New AI systems or significant changes to existing ones go through a defined approval process before deployment, not ad-hoc rollout.
- [ ] There's a documented inventory of AI systems in production, what they do, what data they use, who owns them, this is the AI equivalent of an asset register, and without it, governance of individual systems is hard to sustain at scale.
- [ ] Model updates and retraining events are tracked and version-controlled, so if an issue emerges, the organization can identify which version of the system was responsible.
- [ ] There's a defined decommissioning process for AI systems no longer in use, including what happens to associated data and access, systems don't just quietly stop being maintained while still technically running.

## Testing Before Deployment

- [ ] AI systems are tested against defined acceptance criteria before deployment, not deployed and monitored reactively for the first time in production.
- [ ] Testing includes edge cases and adversarial scenarios relevant to the system's risk profile, not just typical/expected inputs.
- [ ] For systems affecting different demographic groups, testing explicitly checks for disparate performance, not just aggregate accuracy.

## Incident Management for AI Systems

- [ ] There's a defined process for responding when an AI system produces harmful, incorrect, or biased output in production, similar in spirit to a security incident response plan, but scoped to AI-specific failure modes.
- [ ] Incidents are logged and reviewed for patterns, a one-off AI error and a repeated, systematic failure mode call for very different responses.
- [ ] There's a clear threshold for when an AI system should be taken offline pending investigation, rather than left running while a fix is developed.

---

**Sources:** ISO/IEC 42001:2023; general AI lifecycle management and MLOps practice.

[← Back to main toolkit](../README.md)
