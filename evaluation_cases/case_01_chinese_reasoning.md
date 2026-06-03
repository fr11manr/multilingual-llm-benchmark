# Case 01: Chinese Reasoning

## Objective

Evaluate whether a model can solve Chinese-language reasoning tasks accurately and explain the answer clearly.

## Prompt Used

See `test_prompts/chinese_reasoning_prompts.md`, Prompt CR-02.

## Expected Evaluation Focus

- Correct setup of the remaining-inventory equation
- Clear Chinese explanation
- No arithmetic shortcuts that produce an unsupported answer
- Final answer follows the requested format

## Review Template

| Field | Notes |
| --- | --- |
| Model category | Placeholder |
| Response summary | Brief description of answer |
| Correct answer | 120 books |
| Major error types | Arithmetic error, skipped reasoning, format failure |
| Overall note | Add evaluator judgment after reviewing output |

## Sample Observation

Illustrative only: A strong response should identify that 60 books represent half of the original inventory and return `120 本`.
