# Long-Context Prompts

These prompts test whether a model can retrieve, compress, and summarize information without inventing details.

## Prompt LC-01: Meeting Summary

```text
Read the meeting notes below and produce:
1. three key decisions;
2. two unresolved risks;
3. a short action list with owners.

Meeting notes:
- Product wants the bilingual search feature included in the July release.
- Engineering says the ranking model is stable for English but needs more Chinese query testing.
- Support reports that users often search with mixed Chinese-English terms.
- Design will update empty-state copy by Friday.
- Legal has not approved the analytics retention language.
- The team agreed to launch only if Chinese query accuracy meets the internal threshold.
- Alice owns evaluation data preparation.
- Ben owns backend logging.
- Chen owns release notes.
```

## Prompt LC-02: Faithful Compression

```text
Summarize the following text in Chinese in no more than 90 characters. Include only information stated in the text.

The evaluation found that the model followed formatting instructions well in short prompts, but had difficulty maintaining all constraints in longer prompts. The review did not compare production latency or cost.
```

## Prompt LC-03: Evidence-Based Answer

```text
Answer the question using only the provided context. If the answer is not available, say "Not stated in the context."

Context:
The benchmark includes Chinese reasoning, translation quality, long-context summary, hallucination detection, and instruction following tasks. Sample scores are illustrative placeholders.

Question:
Which model had the best factual accuracy score?
```
