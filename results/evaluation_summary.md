# Evaluation Summary

## Status

This file provides a template for summarizing real benchmark runs. No verified model performance claims are made in this repository.

## Summary Template

| Section | Content To Add After Evaluation |
| --- | --- |
| Evaluation date | Date and time of model runs |
| Models tested | Exact model names and versions |
| Prompt set | Prompt IDs used |
| Settings | Temperature, system prompt, tool access, context limits |
| Main strengths | Repeated positive patterns |
| Main weaknesses | Repeated error patterns |
| Caveats | Sampling limits, prompt sensitivity, evaluator uncertainty |

## Example Narrative Format

Illustrative only:

> Across the sampled prompts, the strongest responses were those that stayed close to the provided context, preserved bilingual tone, and explicitly marked uncertainty. The most common issues were minor format drift in constrained prompts and occasional overstatement in hallucination-checking tasks.

## Error Categories To Track

| Error category | Description |
| --- | --- |
| Unsupported claim | Adds information not present in the prompt or source |
| Literal translation | Translates idioms or domain phrases too literally |
| Constraint miss | Violates requested format, length, language, or structure |
| Reasoning gap | Skips a necessary step or uses invalid logic |
| Context loss | Omits important source details in long-context tasks |

## Responsible Interpretation

Small prompt sets can reveal useful behavior patterns, but they should not be treated as statistically representative. Any public comparison should include more prompts, multiple runs, exact model identifiers, and human review notes.
