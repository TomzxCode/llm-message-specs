# Other LLM Provider Message Specifications

This document covers additional LLM providers used for coding agents: Mistral, DeepSeek, Groq/xAI, and the OpenAI-compatible interface pattern.

---

## Mistral AI

**API Endpoint:** `POST https://api.mistral.ai/v1/chat/completions`
**Documentation:** https://docs.mistral.ai/api/

Mistral follows the OpenAI Chat Completions format with extensions.

### Message Format

Identical to OpenAI Chat Completions:

```json
{
  "model": "mistral-large-latest",
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "...", "tool_calls": [...] },
    { "role": "tool", "tool_call_id": "...", "content": "..." }
  ],
  "tools": [...],
  "tool_choice": "auto" | "none" | "any",
  "temperature": 0.7,
  "max_tokens": 4096,
  "stream": false
}
```

### Tool Call Format

```json
{
  "id": "tool_call_abc123",
  "type": "function",
  "function": {
    "name": "get_weather",
    "arguments": "{\"location\": \"NYC\"}"
  }
}
```

### Thinking Support (Mistral Medium/Small with enable_thinking)

```json
{
  "model": "mistral-medium-latest",
  "messages": [...],
  "enable_thinking": true
}
```

Response includes thinking content inline or as a separate field.

### Key Differences from OpenAI

- Supports `any` as a `tool_choice` value (force tool use)
- `enable_thinking` parameter for reasoning models
- Some models support native function calling without JSON schema validation

---

## DeepSeek

**API Endpoint:** `POST https://api.deepseek.com/v1/chat/completions`
**Documentation:** https://platform.deepseek.com/api-docs

DeepSeek follows the OpenAI Chat Completions format with extensions.

### Message Format

```json
{
  "model": "deepseek-chat" | "deepseek-reasoner",
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "...", "tool_calls": [...] },
    { "role": "tool", "tool_call_id": "...", "content": "..." }
  ],
  "tools": [...],
  "temperature": 0.7,
  "max_tokens": 4096,
  "stream": false
}
```

### Reasoning Model (deepseek-reasoner)

The reasoning model returns thinking tokens separately:

```json
{
  "choices": [{
    "message": {
      "role": "assistant",
      "content": "Final answer",
      "reasoning_content": "Let me think through this step by step..."
    }
  }]
}
```

### Key Differences

- `reasoning_content` field in responses for reasoning models
- Compatible with OpenAI SDKs
- Tool calling format identical to OpenAI

---

## Groq / xAI

### Groq

**API Endpoint:** `POST https://api.groq.com/openai/v1/chat/completions`

Fully OpenAI-compatible. Same message format as OpenAI Chat Completions.

### xAI (Grok)

**API Endpoint:** `POST https://api.x.ai/v1/chat/completions`

Fully OpenAI-compatible. Same message format as OpenAI Chat Completions.

---

## OpenRouter

**API Endpoint:** `POST https://openrouter.ai/api/v1/chat/completions`

OpenRouter is a proxy that normalizes across providers. Uses OpenAI Chat Completions format.

Extensions:

```json
{
  "model": "anthropic/claude-sonnet-4",
  "messages": [...],
  "provider": {
    "reasoning": {
      "effort": "high"
    }
  }
}
```

---

## OpenAI-Compatible Interface Pattern

Many providers implement the OpenAI Chat Completions format as a de facto standard:

| Provider | Endpoint Pattern | Compatibility |
|----------|-----------------|---------------|
| OpenAI | `/v1/chat/completions` | Native |
| Azure OpenAI | `/openai/deployments/{model}/chat/completions` | Native |
| Mistral | `/v1/chat/completions` | Full |
| DeepSeek | `/v1/chat/completions` | Full |
| Groq | `/openai/v1/chat/completions` | Full |
| xAI | `/v1/chat/completions` | Full |
| OpenRouter | `/api/v1/chat/completions` | Full |
| Together AI | `/v1/chat/completions` | Full |
| Fireworks AI | `/v1/chat/completions` | Full |
| Ollama | `/v1/chat/completions` | Full |
| LM Studio | `/v1/chat/completions` | Full |
| vLLM | `/v1/chat/completions` | Full |

### Common Message Schema (OpenAI-Compatible)

```json
{
  "messages": [
    { "role": "system", "content": "string" },
    { "role": "user", "content": "string | ContentPart[]" },
    { "role": "assistant", "content": "string | null", "tool_calls": [ToolCall] },
    { "role": "tool", "tool_call_id": "string", "content": "string" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "string",
        "description": "string",
        "parameters": { /* JSON Schema */ }
      }
    }
  ]
}
```

### Tool Call (Universal Format)

```json
{
  "id": "call_abc123",
  "type": "function",
  "function": {
    "name": "tool_name",
    "arguments": "{\"arg1\": \"value\"}"
  }
}
```

### Content Parts (User Messages)

```json
[
  { "type": "text", "text": "What is in this image?" },
  { "type": "image_url", "image_url": { "url": "data:image/png;base64,..." } }
]
```

---

## Amazon Bedrock (Anthropic/Other Models)

**API Endpoint:** `POST https://bedrock-runtime.{region}.amazonaws.com/model/{model-id}/converse`

### Message Format

```json
{
  "messages": [
    { "role": "user", "content": [{ "text": "Hello" }] },
    { "role": "assistant", "content": [{ "text": "Hi there" }, { "toolUse": { "toolUseId": "...", "name": "...", "input": {} } }] }
  ],
  "system": [{ "text": "You are a helpful assistant" }],
  "toolConfig": {
    "tools": [{ "toolSpec": { "name": "...", "description": "...", "inputSchema": { "json": {} } } }]
  },
  "inferenceConfig": {
    "maxTokens": 4096,
    "temperature": 0.7
  }
}
```

### Tool Use Format

**Model output (tool use request):**
```json
{ "toolUse": { "toolUseId": "abc123", "name": "get_weather", "input": { "location": "NYC" } } }
```

**Tool result (user input):**
```json
{ "toolResult": { "toolUseId": "abc123", "content": [{ "text": "Sunny, 72F" }], "status": "success" } }
```

### Reasoning (for Claude models on Bedrock)

```json
{
  "additionalModelRequestFields": {
    "reasoning_config": {
      "type": "enabled",
      "budget_tokens": 10000
    }
  }
}
```

---

## Key Observations

1. **OpenAI Chat Completions is the de facto standard** - Most providers implement it directly or with minor extensions.

2. **Three main message API paradigms exist:**
   - **OpenAI Chat Completions** (role-based, `tool_calls` in assistant messages)
   - **OpenAI Responses API** (flat item list, `function_call` / `function_call_output` items)
   - **Anthropic Messages API** (content block array, `tool_use` / `tool_result` blocks)

3. **Provider-specific extensions:**
   - Anthropic: Server-side tools, caching breakpoints, citations
   - Google Gemini: Executable code, code execution, grounding, safety ratings
   - OpenAI Responses: Shell calls, apply patch, computer use, MCP, compaction
   - OpenCode: Sub-agents, git snapshots, step tracking, retry management
   - Cursor: Sketch-based editing, parallel tool wrapper, memory persistence

4. **Thinking/reasoning is converging** across providers but with different configuration mechanisms.
