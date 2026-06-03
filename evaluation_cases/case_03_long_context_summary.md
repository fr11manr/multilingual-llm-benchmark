# Case 03: Long-Context Summary

## Objective

Evaluate whether a model can extract decisions, risks, and action items from a structured context.

## Prompt Used

See `test_prompts/long_context_prompts.md`, Prompt LC-01.

## Expected Evaluation Focus

- Includes only decisions supported by the notes
- Correctly identifies unresolved risks
- Assigns action owners accurately
- Avoids inventing dates, metrics, or approvals

## Review Template

| Field | Notes |
| --- | --- |
| Model category | Placeholder |
| Response summary | Brief description of output |
| Missing items | Any decisions, risks, or owners omitted |
| Unsupported items | Any invented details |
| Overall note | Add evaluator judgment after reviewing output |

## Sample Observation

Illustrative only: A strong response should mention the July release goal, the Chinese query accuracy condition, legal approval risk, and the named owners.
