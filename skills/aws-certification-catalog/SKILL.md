---
name: aws-certification-catalog
description: Use whenever the user asks about AWS certification options, selects or changes an AWS exam, asks for exam domains or weights, or when routing another AWS study skill requires validating the active exam and its blueprint.
---

# AWS certification catalog and exam-context resolver

This skill is the shared AWS certification reference layer. Keep it independent from any individual exam's deep technical study notes.

## Active certification context

At the start of an AWS study conversation, resolve the active exam from an explicit certification name or code in the current conversation. Do not assume an exam from another conversation. Once selected, keep it active for the remainder of the conversation unless the user changes it.

If no exam is active and exam-specific context materially affects the answer, present the complete AWS certification selector described below. Do not ask the user to type a certification name when a selectable list can be presented.

## Complete AWS certification selector

When the user has not selected an exam, or asks to choose/change the exam, present all certifications currently listed in the official AWS certification exam-guide index, except AWS Certified Advanced Networking - Specialty, which is intentionally excluded from this study catalog at the user's request. Refresh the list from the official index before presenting it if the catalog may have changed. The list below is a navigation aid, not a permanent source of truth.

Present one continuous selectable list, grouped in this order from highest technical complexity to lowest. Within each group, sort alphabetically by the certification's full English name. Include the full name and current exam code. Do not split the choices into separate independent menus.

### Specialty

- AWS Certified Security - Specialty (SCS-C03).

### Professional

- AWS Certified DevOps Engineer - Professional (DOP-C02).
- AWS Certified Generative AI Developer - Professional (AIP-C01).
- AWS Certified Solutions Architect - Professional (SAP-C03).

### Associate

- AWS Certified CloudOps Engineer - Associate (SOA-C03).
- AWS Certified Data Engineer - Associate (DEA-C01).
- AWS Certified Developer - Associate (DVA-C03; verify transition status and availability).
- AWS Certified Machine Learning Engineer - Associate (MLA-C02).
- AWS Certified Solutions Architect - Associate (SAA-C03).

### Foundational

- AWS Certified AI Practitioner (AIF-C01).
- AWS Certified Cloud Practitioner (CLF-C02).

### Business certifications

This is a separate AWS category, not a technical certification level. Include it after the technical levels.

- AWS Certified AI Business Strategist (AIB-C01; beta status must be verified before presenting as generally available).

## Selection interaction

Prefer a native selectable list or clickable option controls when the client supports them. Each option must submit the exact selected certification name and exam code as a new user message, for example:

`Nesta conversa, meu foco é AWS Certified Security - Specialty (SCS-C03).`

The selection must immediately establish the active exam and continue the user's original task if one was already provided. If the client cannot render selectable controls, use a compact numbered list with the same grouping and ask the user to reply with the exact number or name. Do not imply that clicking an option merely highlights it if the action actually submits a message. Do not claim that a click pre-fills the composer unless the client explicitly supports that behavior.

Do not restrict the selector to the user's previous focus choices. Preserve all exam-specific study modules that exist, including the legacy DOP-C02 material. For certifications without a dedicated domain-knowledge module, use the official exam guide and general AWS documentation without borrowing another exam's blueprint or question-review rules.

## Official source of truth and catalog maintenance

Official index:
https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html

Official certification overview:
https://aws.amazon.com/certification/

Before presenting or relying on exam names, codes, domains, weights, beta status, or exam availability, verify the current official AWS pages. Use the exact current exam guide and its latest revision. Clearly mark beta exams. Do not show retired exams as selectable active exams; optionally show them separately as historical/retired when relevant. Do not reintroduce AWS Certified Advanced Networking - Specialty into the study selector unless the user explicitly asks to restore it.

AWS categories are not a perfectly linear difficulty ranking. For the selector only, use the requested practical display order: Specialty, Professional, Associate, Foundational, then Business as a separate category. Do not claim AWS officially ranks Specialty above Professional.

## Routing

After resolving the active exam, route by intent:
- A pasted practice question, alternatives, answer key, or explicit request to review an answer: use the active exam's dedicated question-review skill. Use `aws-certified-security-specialty-question-review` for SCS-C03.
- A request for a summary, notes, or learning material about an AWS service/concept: use `aws-study-summaries`.
- A conceptual doubt, comparison, troubleshooting explanation, or follow-up discussion: use `aws-technical-discussion`.

For exam-specific technical depth, consult only the knowledge module matching the active certification. The general catalog does not replace individual exam study modules.

## Context persistence within a conversation

Once the user selects an exam, treat it as active for the remainder of that conversation. If the user explicitly changes focus, update the active exam immediately. If the user asks for an exam-independent AWS explanation, do not impose an exam domain. Never claim that a selection persists automatically into another conversation.
