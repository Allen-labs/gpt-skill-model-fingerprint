# Quick Tests

Use these checks first for GPT-compatible API authenticity analysis.

## 1. Baseline Capture

Collect:
- Base URL
- Endpoint path
- Claimed provider
- Claimed model name
- One normal non-stream response if available
- One stream response if available
- Response headers if available

If the user has not provided raw request/response data, ask for it or explain that confidence will be limited.

## 2. Models Endpoint Check

Inspect `/v1/models` or equivalent.

Look for:
- Stable object structure
- Consistent IDs and metadata
- Model IDs that fit the provider's naming conventions
- Whether listed models match what the endpoint actually serves

Suspicious signs:
- Many copied official-looking IDs with inconsistent metadata
- Placeholder timestamps or null-heavy objects
- Listed models imply one provider while behavior implies another

## 3. Error Shape Check

Trigger safe validation errors:
- Missing required field
- Wrong type for `messages`
- Invalid `model`

Check:
- HTTP status behavior
- Whether the response uses a coherent structured error object
- Whether similar invalid requests fail in a similar shape

Suspicious signs:
- Plain text errors instead of structured JSON
- Error schema changing across similar requests
- Vendor-specific wording that conflicts with claimed OpenAI identity

## 4. Non-Stream Chat Structure

Inspect a normal non-stream `chat/completions` response.

Check:
- Top-level object naming
- Presence and shape of `choices`
- Finish reason shape
- Message structure
- Usage block consistency

Suspicious signs:
- Inconsistent token usage fields
- Extra backend-specific fields leaking through
- Assistant content shape varying unexpectedly across identical request styles

## 5. Responses API Check

If `/v1/responses` is claimed or available, test it separately.

Check:
- Whether the endpoint actually supports the route
- Whether output items have coherent structure
- Whether text, refusal, and tool-related content blocks are shaped consistently

Suspicious signs:
- Endpoint claims support but rejects valid requests
- Response shape looks hand-translated from another API
- Content blocks are inconsistent between runs

## 6. Streaming Check

Inspect server-sent events if available.

Check:
- Chunk ordering
- Delta structure
- Finish signaling
- Final usage behavior if present

Suspicious signs:
- Non-SSE framing while claiming streaming compatibility
- Tool calls emitted in malformed partial fragments
- Finish events contradicting prior chunks

## 7. Tool Call Check

If the endpoint claims function calling or tool calling support, test a minimal tool schema.

Check:
- Whether tool call objects are shaped consistently
- Whether arguments are valid JSON strings when expected
- Whether IDs and finish reasons are coherent

Suspicious signs:
- Tool calls serialized as plain prose
- Broken or partial JSON that repeats vendor-specific quirks from other APIs
- Missing linkage between tool call objects and assistant turn metadata

## 8. Header and Request-ID Check

Compare response headers across multiple requests.

Check:
- Whether request IDs exist and look stable
- Whether headers reveal a gateway, reverse proxy, or alternate vendor
- Whether rate-limit or tracing headers are internally consistent

Suspicious signs:
- Reverse-proxy branding while claiming direct official origin
- Conflicting provider hints across responses
- No coherent trace identifiers on a supposedly production-grade endpoint

## 9. Consistency Check

The strongest evidence is cross-test consistency.

Use this interpretation:
- Mostly coherent behavior with no hard contradictions: `more likely genuine or genuine-through-proxy`
- Coherent compatibility but unclear origin: `compatible but unverified`
- Repeated contradictions: `suspicious or likely relabeled`

## 10. Output Rules

Always separate:
- Observed facts
- Inferences
- Confidence level

Avoid absolute statements unless the user has direct infrastructure proof in addition to protocol evidence.
