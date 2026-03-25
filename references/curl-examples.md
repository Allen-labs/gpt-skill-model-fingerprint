# Curl Examples

Replace these placeholders before use:
- `BASE_URL`
- `API_KEY`
- `MODEL_ID`

## 1. Models List

```bash
curl -sS \
  -H "Authorization: Bearer API_KEY" \
  BASE_URL/v1/models
```

## 2. Safe Invalid-Model Error

```bash
curl -sS \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  BASE_URL/v1/chat/completions \
  -d '{
    "model": "definitely-not-a-real-model",
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## 3. Basic Chat Completion

```bash
curl -sS \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  BASE_URL/v1/chat/completions \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "Reply with exactly: ok"}]
  }'
```

## 4. Streaming Chat Completion

```bash
curl -N -sS \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  BASE_URL/v1/chat/completions \
  -d '{
    "model": "MODEL_ID",
    "stream": true,
    "messages": [{"role": "user", "content": "Count from 1 to 5 slowly."}]
  }'
```

## 5. Minimal Tool Call

```bash
curl -sS \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  BASE_URL/v1/chat/completions \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "What is the weather in Paris?"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get weather",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {"type": "string"}
          },
          "required": ["city"]
        }
      }
    }]
  }'
```

## 6. Strict JSON Output

```bash
curl -sS \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  BASE_URL/v1/chat/completions \
  -d '{
    "model": "MODEL_ID",
    "response_format": {"type": "json_object"},
    "messages": [{
      "role": "user",
      "content": "Return JSON only with keys answer and confidence."
    }]
  }'
```

## 7. Responses API Probe

```bash
curl -sS \
  -H "Authorization: Bearer API_KEY" \
  -H "Content-Type: application/json" \
  BASE_URL/v1/responses \
  -d '{
    "model": "MODEL_ID",
    "input": "Reply with exactly: ok"
  }'
```

## 8. Long-Context Probe

Method:
- Place unique anchors near the beginning, middle, and end of a long prompt.
- Ask which anchor appears in each region.
- Compare answer accuracy with claimed context size.
