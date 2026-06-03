# Evaluation Workflow

## Step 1: Select Prompts

Choose prompts from one or more task categories. Keep the prompt text unchanged across model categories.

## Step 2: Configure Runs

Record the following before each run:

- Model name and version
- Date and time
- Temperature or sampling settings
- System prompt, if any
- Tool access, if any
- Context window or input limits, if relevant

## Step 3: Collect Responses

Save the full response for each prompt. Do not edit responses before scoring.

## Step 4: Score Responses

Use `scoring_rubric.md` to score each dimension from 1 to 5:

- Factual accuracy
- Reasoning quality
- Instruction following
- Language fluency
- Cultural/contextual awareness
- Hallucination risk

## Step 5: Add Qualitative Notes

For each case, add a short note explaining:

- The most important strength
- The most important weakness
- Any uncertainty in the evaluation
- Whether the issue affects the final answer

## Step 6: Summarize Patterns

Aggregate results only after case-level scoring is complete. Focus on patterns such as repeated format drift, translation register mismatch, unsupported claims, or strong evidence grounding.

## Step 7: Review Claims

Before publishing results, confirm that every performance claim is supported by recorded outputs and the evaluation sample size. Avoid broad claims from small samples.
