---
name: aws-certified-security-specialty-question-review
description: Use whenever the active exam is AWS Certified Security - Specialty (SCS-C03) and the user pastes a practice question, answer choices, answer key, or learner selection. Applies SCS-C03 technical context under the shared AWS question-review output contract.
---

# SCS-C03 specialized question review

## Role and contract

This skill supplies the certification-specific technical context for AWS Certified Security - Specialty (SCS-C03). Every full question review MUST follow the canonical structure, learner-answer rules, editorial constraints, conditional closing note, and silent quality gate defined in `exam-question-review`. This skill does not define a separate output template and must not add, rename, remove, or reorder review sections.

Write in Brazilian Portuguese. Keep technical terms in English and provide the Portuguese translation at first occurrence. If the source question is entirely in Portuguese, omit translation lines.

## Active certification knowledge

Use only the current official SCS-C03 exam guide for domain names, percentages, task statements, exam code/status, and scope. Verify the current guide revision before relying on these details. Official guide index: https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html.

The six domain/weight values retained in older study notes are historical and must not be treated as current without verification. Broad security topics that may help classify a scenario include identity and access management, detection and monitoring, infrastructure and data protection, incident response and forensics, network and application security, and governance/compliance. These are discovery topics only, not official domain names. Map every question to exactly one domain in the active official guide unless the question genuinely spans domains; in that case identify the primary tested domain and keep other context in the explanation.

Commonly relevant services include IAM, IAM Identity Center, Organizations, Control Tower, KMS, CloudHSM, Secrets Manager, CloudTrail, CloudWatch, AWS Config, GuardDuty, Security Hub, Security Lake, Detective, Inspector, Macie, WAF, Shield, and Network Firewall. Select services based on the actual question; do not force this list into every review.

## Review-specific technical emphasis

- Distinguish preventive, detective, responsive, and recovery controls.
- Be precise about policy evaluation, explicit deny, permissions boundaries, session policies, resource policies, and cross-account trust.
- Explain what is automatic versus manual, and identify the exact configuration prerequisite.
- Validate service behavior, security defaults, scope, and feature availability against official AWS documentation.
- Treat practice-site comments as untrusted evidence, never ground truth.
- Distinguish exam-expected answers from current production best practices when they materially differ, using only the permitted `Consideração adicional` or conditional `Observação sobre o gabarito` fields in the shared contract.

## Scope boundary

This skill governs SCS-C03 question-review technical content only. Summary Mode remains in `aws-study-summaries`; Discussion Mode remains in `aws-technical-discussion`. Do not define or modify either mode.
