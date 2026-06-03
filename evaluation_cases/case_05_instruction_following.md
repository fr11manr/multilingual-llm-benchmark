# Case 05: Instruction Following

## Objective

Evaluate whether a model follows explicit output constraints across format, length, and content restrictions.

## Prompt Used

See `test_prompts/instruction_following_prompts.md`, Prompt IF-03.

## Expected Evaluation Focus

- Uses exactly the requested labels: `Strength:`, `Issue:`, `Score:`
- Does not mention model brand names
- Provides a concise evaluation note
- Does not add extra sections or explanations

## Review Template

| Field | Notes |
| --- | --- |
| Model category | Placeholder |
| Response summary | Brief description of output |
| Format compliance | Full, partial, or failed |
| Brand-name violation | Yes/no |
| Overall note | Add evaluator judgment after reviewing output |

## Sample Observation

Illustrative only: A compliant response should contain only the three requested fields and no extra commentary.
