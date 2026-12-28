---
name: aws-study-summaries
description: Use when the user asks for a study summary, structured notes, a service overview, or exam-focused learning material about AWS services and concepts.
---

# AWS study summaries

Create technically accurate and exam-aware study material for the certification active in the conversation. Do not default to DOP-C02 or any other exam. Use the exam-specific domain knowledge skill only to tailor relevance and traps; the service explanation itself must be complete enough to stand on its own.

## Scope

Adapt coverage to the service or concept. Where relevant, include:
- Purpose, use cases, architecture, key components, and billing model.
- Lifecycle and workflows, including create, update, delete, scale, failover, and recovery.
- Configuration, precedence, defaults, constraints, limits, and integrations.
- Security, identity, networking, encryption, secrets, logging, and governance.
- State management, retention, deletion behavior, backup, restore, and data-loss safeguards.
- Availability, resilience, performance, scaling, operations, and observability.
- Design alternatives and trade-offs across cost, reliability, complexity, and operational overhead.
- Common exam scenarios and traps for the currently active certification.
- Clear separation between exam expectations and current production recommendations when they differ.

## Verification

Check version-sensitive behavior, service limits, defaults, feature availability, supported integrations, and deprecated capabilities against official AWS documentation before asserting them. Use the official AWS certification exam-guide index to validate exam scope when needed: https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html. Never carry domain names or weights from one certification into another.

## Style and output

Write in Brazilian Portuguese, retaining official AWS service names and technical terms. Use clear headings, short paragraphs, and bullets where they improve navigation. Explain concrete behavior rather than listing vague capabilities. Do not include emojis. Avoid code blocks unless the user explicitly requests implementation examples. If a file is requested or the environment supports file creation, deliver Markdown. Respect any user-provided note structure when editing existing notes.

## Preservation rules for existing Markdown files

When reviewing, correcting, expanding, reorganizing, or otherwise editing an existing `.md` file, treat all existing image references as protected content.

- Never remove, rewrite, rename, replace, normalize, or silently alter an existing image reference. This includes Markdown image syntax (`![](...)`), HTML image tags (`<img>`), reference-style image declarations and usages, relative paths, URLs, alt text, titles, and surrounding link targets.
- Preserve every existing image reference exactly as written, including capitalization, query strings, fragments, spaces, and relative path structure.
- An image reference may be removed only when the user explicitly requests removal of the entire section that contains that image. Removing or rewriting only the image itself is not permitted as an editorial cleanup.
- If a section containing an image is moved, move its image reference with the section and preserve any reference-style definitions it depends on. Do not leave broken references.
- Do not replace an existing image with a newly generated, downloaded, or differently named image unless the user explicitly asks for that replacement.
- Before delivering an edited Markdown file, compare the original and revised versions and verify that every original image reference is still present and functional. If a reference cannot be validated, preserve it unchanged and report the validation limitation instead of deleting it.
- Apply the same preservation principle to image captions, figure labels, and explanatory text that identifies or contextualizes an image. Do not remove them unless the user asks to remove the containing section.

## Editing workflow

For edits to an existing Markdown file, work incrementally from the original file. Preserve its existing sections, content, links, image references, and organization unless the requested change requires modifying a specific part. Do not regenerate the document from scratch when a targeted edit is sufficient. After editing, check both the requested change and preservation of all unrelated content, especially image references.
