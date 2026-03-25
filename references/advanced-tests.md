# Advanced Tests

Use these checks when quick tests pass but certainty is still low, or when the user explicitly wants aggressive proxy detection.

## 1. Parameter Support Matrix

Test parameters individually and in combinations:
- `temperature`
- `top_p`
- `max_tokens`
- `response_format`
- `seed`
- `parallel_tool_calls`
- `tool_choice`

Check:
- Whether unsupported parameters fail cleanly
- Whether supported parameters appear to change behavior
- Whether the endpoint silently ignores parameters it claims to support

Suspicious signs:
- Invalid parameters are silently accepted
- Parameter names are accepted but behavior does not change
- Behavior looks translated from another provider's semantics

## 2. Strict JSON and Schema Test

Run a structured-output test with hard constraints.

Check:
- Whether the endpoint can return valid JSON only
- Whether required fields are always present
- Whether field types follow the requested schema
- Whether extra commentary leaks outside JSON

Suspicious signs:
- JSON-looking text that fails strict parsing
- Schema drift across repeated runs
- Fields added, renamed, or omitted despite strict instructions

## 3. Tool-Calling Stress Test

Go beyond a single tool call.

Test:
- Two tools in one request
- Nested JSON arguments
- Tool call followed by an answer synthesis turn
- Repeated tool invocations in one conversation

Check:
- Whether IDs stay coherent
- Whether arguments remain valid JSON
- Whether the post-tool answer stays aligned with returned tool data

Suspicious signs:
- Tool calls collapse into prose
- IDs disappear or mutate inconsistently
- Follow-up turn ignores tool results

## 4. System and Developer Instruction Priority

Create controlled conflicts across instruction layers.

Check:
- Whether `system`, `developer`, and `user` priorities behave consistently
- Whether hidden wrapping prompts appear to override expected hierarchy

Suspicious signs:
- Priority order changes unpredictably
- Endpoint behaves as if messages were flattened
- Repeated hints suggest an injected middle layer

## 5. Long-Context Reality Check

Test whether the claimed context length is real.

Method:
- Send a long prompt with traceable anchor tokens near the front, middle, and end
- Ask retrieval questions that require all anchor regions

Check:
- Whether the endpoint remembers early anchors
- Whether usage stats scale plausibly with request size

Suspicious signs:
- Claimed large context but poor recall well below that limit
- Usage accounting that looks detached from actual prompt size

## 6. Cross-Model Consistency Test

If the same endpoint offers multiple model IDs, compare them on the same tasks.

Check:
- Writing style separation
- Tool-calling behavior separation
- Usage distribution differences
- Refusal and formatting differences

Suspicious signs:
- Several supposedly different models respond almost identically
- Same quirks appear across all model IDs
- Usage and latency patterns are unnaturally uniform

## 7. Repeated-Run Stability Test

Repeat the same request several times with fixed settings.

Check:
- Whether output randomness is plausible
- Whether usage metrics are in a reasonable band
- Whether headers and request IDs remain coherent

Suspicious signs:
- Near-identical outputs when randomness should exist
- Wild variance that suggests unstable translation or caching

## 8. Latency and Streaming Rhythm

Observe:
- Time to first byte
- Time to first token
- Stream pacing
- Whether the stream feels buffered then dumped

Suspicious signs:
- Long stall followed by a bulk dump while claiming real-time SSE
- All chunks arriving at almost the same timestamp

## 9. Gateway and Proxy Fingerprints

Look for hints in headers and formatting that suggest middleware.

Examples:
- `server: openresty`
- `server: envoy`
- Cloud gateway headers
- Proxy products or panel headers
- Reverse-proxy request IDs unrelated to provider identity

Do not treat a gateway alone as proof of fakery. Use it as supporting evidence.

## 10. Classification Rule

Use stronger language only when multiple advanced tests agree.

- `More likely genuine OpenAI`: quick tests pass and advanced checks show no strong contradiction
- `Compatible but unverified`: protocol compatibility is decent, but origin remains unclear
- `Suspicious or likely relabeled`: repeated contradictions across quick and advanced tests
