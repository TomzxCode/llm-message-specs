# OpenAI Chat Completions API Specification

**API Endpoint:** `POST https://api.openai.com/v1/chat/completions`
**Documentation:** https://platform.openai.com/docs/api-reference/chat

---

## Top-Level Request Structure

```json
{
  "model": "gpt-4o",
  "messages": [/* ChatCompletionMessageParam[] */],
  "tools": [/* ToolDef[] */],
  "tool_choice": "auto" | "none" | "required" | { "type": "function", "function": { "name": "..." } },
  "temperature": 1.0,
  "top_p": 1.0,
  "max_tokens": 4096,
  "max_completion_tokens": 4096,
  "stop": ["..."],
  "stream": false,
  "stream_options": { "include_usage": true },
  "response_format": { "type": "json_object" | "json_schema", "json_schema": {} },
  "reasoning_effort": "none" | "minimal" | "low" | "medium" | "high" | "xhigh",
  "seed": 42,
  "user": "user-id"
}
```

---

## Message Roles

Messages are a union of typed objects, each with a `role` field:

| Role | Type | Description |
|------|------|-------------|
| `system` | ChatCompletionSystemMessageParam | Developer system instructions (legacy) |
| `developer` | ChatCompletionDeveloperMessageParam | Developer instructions (o1+ models) |
| `user` | ChatCompletionUserMessageParam | Human/user messages |
| `assistant` | ChatCompletionAssistantMessageParam | Model responses |
| `tool` | ChatCompletionToolMessageParam | Tool/function results |

---

## Message Formats

### System Message

```json
{
  "role": "system",
  "content": "string | TextContentPart[]",
  "name": "optional-participant-name"
}
```

### Developer Message (replaces `system` for o1+)

```json
{
  "role": "developer",
  "content": "string | TextContentPart[]",
  "name": "optional-participant-name"
}
```

### User Message

```json
{
  "role": "user",
  "content": "string | ContentPart[]",
  "name": "optional-participant-name"
}
```

Content part types for user messages:

**Text:**
```json
{ "type": "text", "text": "Hello" }
```

**Image (URL):**
```json
{
  "type": "image_url",
  "image_url": {
    "url": "https://... or data:image/png;base64,...",
    "detail": "auto" | "low" | "high"
  }
}
```

**Input Audio:**
```json
{
  "type": "input_audio",
  "input_audio": {
    "data": "<base64>",
    "format": "wav" | "mp3"
  }
}
```

**File:**
```json
{
  "type": "file",
  "file": {
    "file_data": "<base64>",
    "file_id": "file-abc123",
    "filename": "document.pdf"
  }
}
```

### Assistant Message

```json
{
  "role": "assistant",
  "content": "string | ContentPart[] | null",
  "tool_calls": [/* ToolCall[] */],
  "function_call": { "name": "...", "arguments": "..." },
  "refusal": null,
  "audio": {
    "id": "audio-abc123"
  },
  "name": "optional-participant-name"
}
```

Content parts for assistant messages:

**Text:**
```json
{ "type": "text", "text": "Response text" }
```

**Refusal:**
```json
{ "type": "refusal", "refusal": "I cannot answer that." }
```

### Tool Message (function result)

```json
{
  "role": "tool",
  "tool_call_id": "call_abc123",
  "content": "string | TextContentPart[]"
}
```

### Function Message (deprecated)

```json
{
  "role": "function",
  "name": "function_name",
  "content": "string"
}
```

---

## Tool Call Format

### In Assistant Message (`tool_calls`)

```json
{
  "id": "call_abc123",
  "type": "function",
  "function": {
    "name": "get_weather",
    "arguments": "{\"location\": \"New York\"}"
  }
}
```

### Legacy Function Call (`function_call` - deprecated)

```json
{
  "name": "get_weather",
  "arguments": "{\"location\": \"New York\"}"
}
```

---

## Tool Definition Format

```json
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get the weather",
    "strict": true,
    "parameters": {
      "type": "object",
      "properties": {
        "location": { "type": "string" }
      },
      "required": ["location"],
      "additionalProperties": false
    }
  }
}
```

---

## Response Structure

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-4o-2024-08-06",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "...",
        "tool_calls": [],
        "refusal": null
      },
      "finish_reason": "stop" | "length" | "tool_calls" | "content_filter",
      "logprobs": null
    }
  ],
  "usage": {
    "prompt_tokens": 50,
    "completion_tokens": 100,
    "total_tokens": 150,
    "completion_tokens_details": {
      "reasoning_tokens": 0,
      "accepted_prediction_tokens": 0,
      "rejected_prediction_tokens": 0
    }
  }
}
```

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Multi-part content | Yes (array of typed content parts) |
| Images | Yes (URL or base64 data URL, with detail level) |
| Audio input | Yes (base64 wav/mp3) |
| Audio output | Yes (audio response IDs) |
| Files | Yes (base64 or file ID) |
| Tool use | Yes (function calling via `tool_calls`) |
| Thinking/reasoning | Yes (via `reasoning_effort`, reasoning tokens in usage) |
| System instructions | `system` or `developer` role |
| Structured output | Yes (`response_format` with JSON schema) |
| Refusals | Yes (explicit `refusal` field) |
| Streaming | Yes (SSE with delta chunks) |
| Multi-turn | System/developer + alternating user/assistant/tool |
| Parallel tool calls | Yes (multiple `tool_calls` in one assistant message) |
