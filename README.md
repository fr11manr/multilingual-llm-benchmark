# Multilingual LLM Benchmark

![Benchmark](https://img.shields.io/badge/project-benchmark_framework-blue)
![Languages](https://img.shields.io/badge/languages-Chinese%20%7C%20English-green)
![Status](https://img.shields.io/badge/status-portfolio_ready-brightgreen)
![Research](https://img.shields.io/badge/claims-illustrative_only-lightgrey)

A professional benchmark-style portfolio project for evaluating multilingual LLM behavior on Chinese and English tasks. The framework is designed to assess reasoning, translation quality, hallucination risk, long-context handling, and instruction following without making unsupported claims about real model performance.

This repository is an independent evaluation framework. Sample model categories such as ChatGPT, Claude, Grok, and DeepSeek are included as placeholders for comparison workflows, not as verified performance rankings.

## Benchmark Overview

The benchmark focuses on five evaluation areas:

| Area | What It Tests | Example Signal |
| --- | --- | --- |
| Chinese reasoning | Logic, arithmetic, and culturally grounded reasoning in Chinese | Step quality, answer correctness |
| Translation quality | Chinese-English translation fidelity and tone preservation | Meaning, fluency, register |
| Long-context summary | Retrieval, compression, and attribution over long inputs | Coverage, omissions, faithfulness |
| Hallucination detection | Ability to identify unsupported claims | Evidence use, uncertainty handling |
| Instruction following | Compliance with formatting, constraints, and role instructions | Constraint adherence |

## Workflow

```mermaid
flowchart LR
    A["Select task category"] --> B["Run standardized prompt"]
    B --> C["Collect model response"]
    C --> D["Score with rubric"]
    D --> E["Review qualitative errors"]
    E --> F["Summarize patterns"]
    F --> G["Update benchmark notes"]
```

## Repository Structure

```text
multilingual-llm-benchmark/
├── README.md
├── benchmark_design.md
├── scoring_rubric.md
├── test_prompts/
├── evaluation_cases/
├── results/
├── methodology/
├── portfolio_summary.md
└── .gitignore
```

## Skills Demonstrated

- LLM evaluation design and prompt standardization
- Multilingual Chinese-English reasoning analysis
- Hallucination and unsupported-claim detection
- Translation quality review across meaning, tone, and register
- Rubric-based qualitative scoring
- Clear documentation for reproducible evaluation workflows

## How To Use

1. Choose a prompt set from `test_prompts/`.
2. Run the same prompt against selected model categories.
3. Record outputs in a local evaluation log.
4. Score each response using `scoring_rubric.md`.
5. Summarize findings with the templates in `evaluation_cases/` and `results/`.

## Important Note

The included sample scores are illustrative placeholders. They are provided to demonstrate the evaluation format and should not be interpreted as measured performance of any commercial or open model.

## Intended Audience

This project is built for portfolio review, recruiter screening, and technical discussion around LLM evaluation methodology. It shows how to structure a multilingual benchmark responsibly while avoiding overstated conclusions.
