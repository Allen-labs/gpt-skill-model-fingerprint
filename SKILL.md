---
name: gpt-skill-model-fingerprint
description: Detect whether a GPT-compatible API is likely genuine OpenAI, a reverse proxy, or a relabeled non-OpenAI backend. Use when the user asks to verify GPT API authenticity, inspect suspicious OpenAI-compatible endpoints, compare model behavior against expected OpenAI patterns, or produce a structured authenticity report.
---

# GPT Model Fingerprint

Use this skill to evaluate a GPT-compatible API with layered protocol, behavior, and consistency checks rather than trusting names, branding, or self-identification.

Keep the process strict:
- Treat every result as heuristic evidence, not official proof.
- Prefer direct API behavior over self-reported identity strings.
- Separate `observed`, `claimed`, and `inferred`.
- Use exact dates in findings when responses make time-sensitive claims.
- Assume a proxy can imitate some OpenAI behavior but usually not all of it consistently.

## Workflow

1. Read [references/quick-tests.md](references/quick-tests.md).
2. Gather the minimum context needed from the user:
   - Base URL
   - Endpoint family in use: `chat/completions`, `responses`, or both
   - Claimed provider
   - Claimed model name
   - Optional request/response samples, headers, and stream captures
3. Run the quick tests first.
4. If the endpoint survives quick tests or the user wants a deeper review, read [references/advanced-tests.md](references/advanced-tests.md).
5. Score each signal as:
   - `matches expected OpenAI behavior`
   - `compatible but inconclusive`
   - `suspicious`
   - `strong contradiction`
6. When the user wants runnable examples, read [references/curl-examples.md](references/curl-examples.md).
7. When the user wants structured output, read [references/report-template.md](references/report-template.md) and follow it.

## Test Order

Prioritize checks in this order:
1. Error shape and protocol compliance
2. Non-stream response structure
3. Streaming SSE behavior
4. Tool-call and JSON-schema behavior
5. Models listing and naming consistency
6. Response headers, request IDs, and gateway hints
7. Parameter support and long-context behavior
8. Cross-model and repeated-run consistency

## High-Value Signals

The strongest indicators usually come from combinations, not single checks:
- Error payload shape plus HTTP status consistency
- SSE chunk structure plus finish signaling
- Tool-call object shape plus valid JSON arguments
- Claimed model family plus actual feature support
- Long-context claims plus retrieval fidelity
- Stable request IDs plus non-contradictory headers

Do not treat any of the following as decisive on their own:
- The model saying it is GPT-5 or OpenAI
- A model ID that looks official
- A `/v1/models` response containing familiar names
- A single successful completion on a simple prompt

## How To Judge Results

Classify results as:

### More likely genuine OpenAI

Use this only when most major checks line up:
- Error payloads and statuses are coherent across invalid requests
- Non-stream and stream responses follow expected shapes
- Tool calls and structured outputs behave consistently
- Model listings match served behavior
- Headers and request identifiers look coherent
- No strong contradictions appear across tests

### Compatible but unverified

Use this when:
- The endpoint behaves plausibly like OpenAI-compatible middleware
- Several checks pass, but origin cannot be proven
- The service may be a normal proxy over a real OpenAI backend

### Suspicious or likely relabeled

Use this when:
- Claimed identity conflicts with protocol behavior
- Error objects, stream chunks, or tool-call schema are malformed
- Feature support claims do not match real behavior
- Model naming is inconsistent or obviously fabricated
- Repeated tests suggest a non-OpenAI backend behind an OpenAI-style facade

## Constraints

- Do not claim `official OpenAI` unless the user also has infrastructure-side proof.
- Clearly label inferences and confidence.
- If the user provides live API output, analyze that output directly instead of substituting memory.
- If no endpoint output is available, say the conclusion is limited by missing evidence.
