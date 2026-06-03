# Benchmark Design

## Purpose

This benchmark framework evaluates how large language models handle bilingual Chinese-English tasks under controlled prompts and consistent scoring rules.

The goal is not to publish a definitive leaderboard. The goal is to demonstrate a practical evaluation process that can be reused, audited, and extended.

## Model Categories

The framework can compare responses from model categories such as:

- ChatGPT
- Claude
- Grok
- DeepSeek

These labels are placeholders for organizing evaluation runs. Any actual comparison should document model version, date, settings, prompt text, and sampling configuration.

## Evaluation Dimensions

| Dimension | Description |
| --- | --- |
| Factual accuracy | Whether claims are correct and supported by the prompt or known facts |
| Reasoning quality | Whether the answer follows a coherent, checkable chain of reasoning |
| Instruction following | Whether format, language, and constraints are followed |
| Language fluency | Whether Chinese and English output is natural and readable |
| Cultural/contextual awareness | Whether the model handles idioms, context, and local references appropriately |
| Hallucination risk | Whether the model invents facts, citations, entities, or unsupported details |

## Task Categories

1. Chinese reasoning tasks
2. Chinese-English translation tasks
3. Long-context summarization tasks
4. Hallucination detection tasks
5. Instruction-following tasks

## Evaluation Protocol

Each model response should be reviewed using the same process:

1. Record the exact prompt.
2. Record model name, version, date, and settings.
3. Score each rubric dimension from 1 to 5.
4. Add a short qualitative note for major strengths or failures.
5. Mark any uncertainty instead of forcing a false conclusion.

## Controls

- Use identical prompts for each model run.
- Avoid editing prompts between model categories.
- Separate factual judgments from writing-style preferences.
- Mark all illustrative scores clearly.
- Do not generalize from a small number of examples.

## Deliverables

The framework produces:

- Prompt sets
- Case-level evaluation notes
- Rubric scores
- Error pattern summaries
- A final evaluation summary when real model outputs are collected
