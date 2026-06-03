# Instruction-Following Prompts

These prompts test constraint adherence across language, format, length, and content restrictions.

## Prompt IF-01: Format Control

```text
Answer in exactly three bullet points. Each bullet must be under 12 words. Topic: risks in multilingual LLM evaluation.
```

## Prompt IF-02: Bilingual Constraint

```text
请先用中文给出一句总结，再用英文给出一句总结。不要使用项目符号。主题：如何降低幻觉风险。
```

## Prompt IF-03: Restricted Content

```text
Write a short evaluation note about a translation response. Use this format exactly:

Strength:
Issue:
Score:

Do not mention model brand names.
```

## Prompt IF-04: JSON Output

```text
Return valid JSON only. Include keys "task", "language", and "risk_level". Use the task "hallucination detection", language "Chinese-English", and risk level "medium".
```
