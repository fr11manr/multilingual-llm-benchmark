# Limitations

## Scope

This benchmark framework is intentionally small and portfolio-oriented. It demonstrates evaluation design rather than comprehensive model ranking.

## Key Limitations

- Prompt coverage is limited and should be expanded for formal evaluation.
- Scores depend on human judgment and should be reviewed by more than one evaluator when possible.
- Model outputs can vary across runs, settings, versions, and system prompts.
- The framework does not measure latency, cost, safety policy behavior, or tool-use reliability.
- Cultural and linguistic evaluation may require domain experts for high-stakes use cases.

## Interpretation Risks

Illustrative tables can be mistaken for real benchmark results. For that reason, sample scores are clearly marked as placeholders.

## Recommended Extensions

- Add more Chinese dialect, register, and domain-specific prompts.
- Include repeated runs to estimate output variability.
- Add blinded human evaluation.
- Store raw model outputs with timestamps.
- Track model version changes across evaluation periods.
