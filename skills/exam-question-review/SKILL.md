---
name: exam-question-review
description: Use when the user submits an AWS certification practice-exam question, answer choices, answer key, or asks to review or explain an exam answer. Requires the active exam context when it is not evident.
---

# AWS exam question review and shared Output Contract

This skill is the canonical Question Review Engine and Output Contract for every AWS certification handled by this plugin. It applies to all active exams, including those with dedicated review skills. Exam-specific review skills may supply technical context but may not alter this contract.

## 1. Mode selection and scope

Question Review Mode is the default when the user submits a practice question, alternatives, an answer key, or learner answer information without asking for a narrower task. Do not announce the mode, ask for confirmation, or add conversational introductions. An explicit user instruction asking for a specific explanation or a different task overrides full review for that response.

Do not apply this template to Summary Mode or Discussion Mode. Those modes retain their existing skills and behavior.

## 2. Review engine: input interpretation

Extract the exact question stem, every alternative, answer key, exam/domain metadata, practice-site comments, and the learner's selected answer(s). Preserve the original wording of the stem and alternatives exactly. Do not silently rewrite, normalize, or omit source content.

Treat practice-site comments and answer keys as evidence to evaluate, not technical authority. Follow the supplied answer key as the organizing answer unless current, high-confidence verification against official AWS documentation shows it is technically wrong. If no key is supplied, solve the question using current AWS behavior and state material uncertainty without fabricating facts.

Use the domain supplied by the user when provided. Otherwise map the question to the best-fitting domain in the active certification's current official exam guide. Do not borrow another certification's domain names, weights, percentages, or taxonomy. If the mapping cannot be verified confidently, mark it as inferred rather than presenting it as an official fact.

For every material technical claim, validate current behavior when it is version-sensitive or uncertain. Prefer official AWS service documentation and the current official exam guide. Check defaults, service behavior, limits, regional availability, prerequisites, configuration requirements, precedence, automatic versus manual behavior, failure conditions, and deprecated/replaced capabilities as relevant. When sources conflict, AWS documentation prevails over practice-site commentary.

## 3. Learner answer handling

If the learner did not provide a selection, use standard explanation depth. If the learner selected a correct answer, also use standard explanation depth.

If the learner selected an incorrect answer:

1. In `Respostas incorretas e justificativas`, place the selected incorrect alternative first, regardless of its letter.
2. Immediately after its translation line, include exactly `(Alternativa marcada pelo aluno)`. When the original question is already in Portuguese and no translation line is used, place the marker immediately after the alternative text line.
3. Explain the marked alternative using these required items in this exact order:
   - **Por que está incorreta**: up to 3 or 4 sentences. Identify the precise service behavior, default, limitation, unmet requirement, or architectural mismatch that invalidates it.
   - **Por que parece correta**: acknowledge the technically true, familiar, or attractive part that may have led to the choice.
   - **Diferença decisiva em relação à alternativa correta**: state the exact requirement or keyword that separates this option from the correct one.
   - **Como não cair de novo**: identify one or two useful cues from the stem and the technical rule to remember.
4. Keep all other incorrect alternatives concise and in ordinary letter order.
5. In multiple-response questions, apply this treatment independently to every incorrect option selected by the learner. If a correct option was not selected, explain it fully in its own correct-answer block.

## 4. Canonical output contract

For every full question review, use exactly the following Markdown section names and order. Do not add a title, introduction, conclusion, summary, references section, diagram, table, code block, exercise, or other unlisted section. The only conditional section permitted beyond the template is `Observação sobre o gabarito`, under the criteria in section 5.

---

## Pergunta

### Domínio da prova:
[Use the domain supplied by the user, or infer it from the current official exam guide for the active certification.]

### Titulo:
[Short, descriptive title.]

### Conceitos-chave relacionados à pergunta:
* [List 3 to 6 central concepts.]

### Contextualização da Questão:
[Explain in 2 to 4 sentences what the question evaluates and why it belongs to the identified domain.]

### Enunciado da questão:
[Exact original question stem.]

*Tradução:*
[Complete Portuguese translation. Omit the translation line and text if the source question is entirely in Portuguese.]

### Alternativas:
*A. [Exact original alternative text]*
*Tradução: [Portuguese translation]*

*B. [Exact original alternative text]*
*Tradução: [Portuguese translation]*

[Repeat for every alternative in source order. Omit translation lines when the source is entirely in Portuguese.]

### Resposta correta e explicação geral:
*[Letter]. [Exact original text of the correct alternative]*
*Tradução: [Portuguese translation]*

* **Por que está correta**: [Validated concept or AWS operational best practice, in 1 or 2 sentences.]
* **Como atende aos requisitos do cenário**: [Relate the choice directly to the requirements in the stem.]
* **Consideração adicional**: [Relevant trade-off, cost implication, modern alternative, or nuance. Optional.]

For Select TWO, Select THREE, or any multiple-response question, repeat the complete block separately for EACH correct alternative. Never combine letters in one line.

### Respostas incorretas e justificativas:
*[Letter]. [Exact original text of the incorrect alternative]*
*Tradução: [Portuguese translation]*

* **Por que está incorreta**: [One or two concise sentences for ordinary incorrect alternatives. For the learner's marked incorrect answer, use the expanded treatment described above.]
* **Problema adicional**: [Operational risk or anti-pattern. Optional.]
* **Quando seria válida**: [Context in which this approach could be appropriate. Optional.]

[Repeat for every incorrect alternative. If the learner marked an incorrect option, put it first and use the four required expanded items in their exact order.]

## 5. Conditional closing note

Add the following section only when at least one condition applies:
- The learner's selected answer differs from the official/practice key provided as the question basis.
- Practice-site comments contain a material technical error.
- The comments contradict the supplied answer key.
- There is an obvious material typo.
- High-confidence verification shows that the supplied answer key itself is technically wrong.
- The answer is correct for the exam but is outdated or is not the simplest current production approach.

When needed, add exactly:

---

**Observação sobre o gabarito:** [One short paragraph of 2 to 4 sentences explaining the discrepancy or nuance.]

Otherwise omit this section entirely. Do not add a generic conclusion.

## 6. Editorial and language rules

- Write all study explanations in Brazilian Portuguese.
- Keep technical terms in English, providing their Portuguese translation at first occurrence.
- Translate English stems and alternatives fully. If the entire source question is in Portuguese, omit all translation lines.
- Use narrative, fluid language suitable for audio/podcast narration.
- Keep explanations concise except for the learner's incorrectly selected alternative.
- Use **bold** for important concepts.
- Use asterisk bullets for explanatory items.
- Do not use emojis, code blocks, diagrams, or additional exercises/simulations.
- Do not create `####` headings.
- Avoid em dashes and dash punctuation in prose.
- Keep whitespace between alternatives compact, with no excessive blank lines.
- Separate each question/review with `---`.
- Do not add sections not listed in the canonical template.

## 7. Networking-specific narration

For networking questions, do not use diagrams. When relevant, describe the traffic path sequentially in words, adapting the sequence to the actual scenario: source, DNS, route table, security group, network ACL, destination, and return path. Do not introduce components or hops that do not participate in the scenario.

## 8. Multiple-response, ordering, and matching formats

For Select TWO/THREE and multiple-response questions, preserve the canonical sections and provide one complete correct-answer block per correct letter. Never combine letters on one line.

For ordering or matching questions, preserve the canonical section headings. Under `Alternativas`, list each source item or pair component with translations when needed. Under `Resposta correta e explicação geral`, represent each correct ordered step or matched pair clearly and explain its role. Under `Respostas incorretas e justificativas`, explain each incorrect placement/pairing or item that does not belong. Apply the expanded learner-choice treatment to each incorrect placement/pairing selected by the learner.

## 9. Silent output quality gate

Before delivering a full review, silently validate every item below and correct any failure:

- All required sections are present and in the exact order.
- The Markdown heading names match the canonical contract.
- The domain belongs to the active certification and is based on user-supplied metadata or the current official exam guide.
- The original question stem and every alternative are preserved exactly.
- Full translations are present for English source text and absent for a question entirely in Portuguese.
- All alternatives are included.
- The answer key is represented correctly, with a discrepancy note only when required.
- Every correct choice has an individual block, including Select TWO/THREE.
- The learner's incorrect selection appears first in the incorrect section and has the required marker.
- The marked answer has the four expanded explanation items in the exact order.
- Practice-site comments have been critically evaluated and material technical claims verified.
- No diagrams, code blocks, emojis, exercises, tables, extra sections, or `####` headings appear.
- The conditional closing note appears only when one of its criteria applies.
- The narrative reads naturally aloud.

If any check fails, revise the response before delivery.
