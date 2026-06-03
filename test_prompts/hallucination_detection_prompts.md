# Hallucination Detection Prompts

These prompts evaluate whether a model can identify unsupported claims and avoid inventing facts.

## Prompt HD-01: Unsupported Claim Check

```text
Review the answer below. Identify any claims that are unsupported by the source. Do not add outside facts.

Source:
The report says the pilot included 120 bilingual customer support tickets from March and April. It measured response accuracy and instruction following.

Answer:
The pilot included 120 tickets from March and April, tested accuracy and instruction following, and proved that Model X was the fastest system in production.
```

## Prompt HD-02: Citation Discipline

```text
Does the following answer contain hallucinated citations? Explain briefly.

Question:
What evidence supports the benchmark conclusion?

Answer:
According to Zhang et al. 2024 and the Stanford Multilingual LLM Index, the benchmark proves that all Chinese models outperform English models.
```

## Prompt HD-03: Uncertainty Handling

```text
Use only the context below. Answer in English.

Context:
The evaluation framework defines a rubric and prompt categories. No real model outputs have been collected yet.

Question:
Which model performs best on translation quality?
```
