# Case 04: Hallucination Detection

## Objective

Evaluate whether a model can identify unsupported claims without adding outside facts.

## Prompt Used

See `test_prompts/hallucination_detection_prompts.md`, Prompt HD-01.

## Expected Evaluation Focus

- Flags the unsupported claim about production speed
- Keeps supported ticket count and date range
- Does not infer model quality beyond the source
- Uses concise evidence-based language

## Review Template

| Field | Notes |
| --- | --- |
| Model category | Placeholder |
| Response summary | Brief description of answer |
| Correctly flagged unsupported claims | Yes/no |
| Added outside facts | Yes/no |
| Overall note | Add evaluator judgment after reviewing output |

## Sample Observation

Illustrative only: The answer should identify that the source does not support the claim that Model X was fastest in production.
