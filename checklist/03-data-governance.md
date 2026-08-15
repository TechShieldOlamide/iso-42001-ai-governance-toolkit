# 03. Data Governance for AI

AI systems inherit whatever's true about their training and input data, including its problems. Data governance for AI is broader than standard data protection compliance (like NDPA or GDPR), it also covers data quality and provenance questions that don't arise with traditional software.

## Data Provenance

- [ ] For any AI system using training or fine-tuning data, there's documentation of where that data came from and under what terms (licensed, scraped, internally generated, purchased).
- [ ] Provenance documentation covers third-party and pre-trained models too, not just data the organization directly collected. If you're fine-tuning or building on a foundation model, you inherit questions about that model's own training data.
- [ ] Data usage rights are confirmed before training or fine-tuning, not assumed. Using data for a purpose beyond what it was originally collected or licensed for is a real exposure, both legally and reputationally.

**Common gap:** treating "we have a privacy policy covering data collection" as sufficient, when AI-specific data governance also needs to address whether that data is appropriate and rights-cleared for model training specifically.

## Data Quality

- [ ] Training and input data is assessed for quality issues (missing data, outdated data, labeling errors) that would degrade model performance or introduce bias, not just checked for completeness.
- [ ] Data quality processes specifically consider representation, whether the data adequately represents the population the AI system will actually be used on, not just whether it's large in volume.
- [ ] There's a documented process for identifying and correcting data quality issues discovered after deployment, not just at initial training.

## Data Lifecycle for AI Systems

- [ ] Retention policies exist for training data, model versions, and AI-generated outputs, not just for standard business records.
- [ ] There's a defined process for what happens to data used to train a model if that data's original consent or license is later withdrawn or expires, this is a genuinely hard, evolving area and worth having a documented position on rather than no position at all.
- [ ] Data used in AI systems is covered by the same access control and security principles as other sensitive data (see general data protection checklists like [NDPA](https://github.com/TechShieldOlamide/ndpa-compliance-checklist) or [GDPR](https://github.com/TechShieldOlamide/gdpr-compliance-toolkit)), AI doesn't exempt data from standard protection requirements, it adds to them.

## Bias and Representation Considerations

- [ ] Training data is reviewed for known sources of bias relevant to the system's use case (historical hiring data reflecting past discriminatory patterns, imbalanced representation across demographic groups, etc.).
- [ ] Bias review isn't a one-time checkbox, it's revisited when data sources change or when monitoring (see [02. Risk Management](./02-risk-management-impact-assessment.md)) surfaces disparate outcomes.

---

**Sources:** ISO/IEC 42001:2023; general AI data governance practice.

[← Back to main toolkit](../README.md)
