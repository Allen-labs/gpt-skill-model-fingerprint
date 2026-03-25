# Report Template

Use this template when the user asks for a full report.

```markdown
# GPT API Authenticity Report

## Scope
- Base URL: [value]
- Claimed provider: [value]
- Claimed model: [value]
- Evidence date: [YYYY-MM-DD]

## Observed Facts
- Models endpoint: [summary]
- Error shape: [summary]
- Chat response structure: [summary]
- Responses API: [summary]
- Streaming behavior: [summary]
- Tool call behavior: [summary]
- Strict JSON / schema behavior: [summary]
- Parameter support matrix: [summary]
- Long-context probe: [summary]
- Cross-model comparison: [summary]
- Headers / request IDs: [summary]

## Inferences
- Provider consistency: [consistent / mixed / contradictory]
- OpenAI-likeness: [high / medium / low]
- Proxy likelihood: [high / medium / low]
- Relabeling likelihood: [high / medium / low]

## Verdict
- Classification: [more likely genuine OpenAI / compatible but unverified / suspicious or likely relabeled]
- Confidence: [high / medium / low]
- Rationale: [2-4 concise points]

## Missing Evidence
- [list gaps that limit certainty]
```
