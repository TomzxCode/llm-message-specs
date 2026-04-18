# Claude / Anthropic Messages API Specification

**API Endpoint:** `POST https://api.anthropic.com/v1/messages`
**Protocol Version:** `2023-06-01`
**Documentation:** https://docs.anthropic.com/en/api/messages

---

## Top-Level Request Structure

```json
{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 8192,
  "system": "string | array of content blocks",
  "messages": [/* MessageParam[] */],
  "tools": [/* ToolDef[] */],
  "tool_choice": { "type": "auto" | "any" | "tool", "name": "..." },
  "temperature": 1.0,
  "top_p": 0.999,
  "stop_sequences": ["..."],
  "stream": false,
  "thinking": {
    "type": "enabled" | "disabled" | "adaptive",
    "budget_tokens": 10000
  },
  "metadata": { "user_id": "..." }
}
```

---

## Message Format

Each message has a `role` and `content`:

```json
{
  "role": "user" | "assistant",
  "content": "string | ContentBlock[]"
}
```

### Roles

| Role | Description |
|------|-------------|
| `user` | Human/user messages |
| `assistant` | Model responses |

Note: System messages are passed via the top-level `system` parameter, NOT as a message role.

---

## Content Block Types

Content is an array of typed blocks. Each block has a `type` discriminator.

### 1. Text Block

```json
{
  "type": "text",
  "text": "Hello, Claude",
  "citations": [
    {
      "type": "char_location",
      "cited_text": "...",
      "document_index": 0,
      "document_title": "...",
      "start_char_index": 0,
      "end_char_index": 100
    }
  ],
  "cache_control": { "type": "ephemeral", "ttl": "5m" }
}
```

### 2. Image Block

```json
{
  "type": "image",
  "source": {
    "type": "base64",
    "media_type": "image/jpeg" | "image/png" | "image/gif" | "image/webp",
    "data": "<base64>"
  },
  "cache_control": { "type": "ephemeral" }
}
```

URL variant:

```json
{
  "type": "image",
  "source": {
    "type": "url",
    "url": "https://..."
  }
}
```

### 3. Document Block

```json
{
  "type": "document",
  "source": {
    "type": "base64",
    "media_type": "application/pdf",
    "data": "<base64>"
  },
  "title": "Document Title",
  "context": "...",
  "citations": { "enabled": true },
  "cache_control": { "type": "ephemeral" }
}
```

Plain text variant:

```json
{
  "type": "document",
  "source": {
    "type": "text",
    "media_type": "text/plain",
    "data": "plain text content"
  }
}
```

Content block variant (nested content):

```json
{
  "type": "document",
  "source": {
    "type": "content",
    "content": [/* TextBlock[], ImageBlock[] */]
  }
}
```

### 4. Thinking Block (assistant only)

```json
{
  "type": "thinking",
  "thinking": "The user is asking about...",
  "signature": "<opaque_signature>"
}
```

### 5. Redacted Thinking Block (assistant only)

```json
{
  "type": "redacted_thinking",
  "data": "<encrypted>"
}
```

### 6. Tool Use Block (assistant only)

```json
{
  "type": "tool_use",
  "id": "toolu_01A09q90qw90lq917835lq9",
  "name": "get_weather",
  "input": { "location": "New York, NY" },
  "cache_control": { "type": "ephemeral" },
  "caller": {
    "type": "direct" | { "type": "code_execution_20250825", "tool_id": "..." }
  }
}
```

### 7. Tool Result Block (user only)

Must follow a `tool_use` block. The `tool_use_id` links the result to the call.

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
  "content": "string | ContentBlock[]",
  "is_error": false
}
```

The `content` can contain nested TextBlock, ImageBlock, DocumentBlock, SearchResultBlock, or ToolReferenceBlock.

### 8. Server Tool Use Block (assistant only)

```json
{
  "type": "server_tool_use",
  "id": "server_tool_01",
  "name": "web_search" | "web_fetch" | "code_execution" | "bash_code_execution" | "text_editor_code_execution" | "tool_search_tool_regex" | "tool_search_tool_bm25",
  "input": {},
  "cache_control": { "type": "ephemeral" }
}
```

### 9. Web Search Tool Result Block

```json
{
  "type": "web_search_tool_result",
  "tool_use_id": "...",
  "content": [
    {
      "type": "web_search_result",
      "url": "https://...",
      "title": "...",
      "encrypted_content": "...",
      "page_age": "2 days ago"
    }
  ]
}
```

### 10. Web Fetch Tool Result Block

```json
{
  "type": "web_fetch_tool_result",
  "tool_use_id": "...",
  "content": {
    "type": "web_fetch_result",
    "url": "https://...",
    "retrieved_at": "2025-01-01T00:00:00Z",
    "content": { /* DocumentBlock */ }
  }
}
```

### 11. Code Execution Tool Result Block

```json
{
  "type": "code_execution_tool_result",
  "tool_use_id": "...",
  "content": {
    "type": "code_execution_result",
    "stdout": "...",
    "stderr": "...",
    "return_code": 0,
    "content": [
      { "type": "code_execution_output", "file_id": "..." }
    ]
  }
}
```

### 12. Search Result Block

```json
{
  "type": "search_result",
  "source": "https://...",
  "title": "...",
  "content": [/* TextBlock[] */]
}
```

---

## Tool Definition Format

```json
{
  "name": "get_weather",
  "description": "Get the weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": { "type": "string", "description": "City name" }
    },
    "required": ["location"]
  },
  "strict": true,
  "cache_control": { "type": "ephemeral" }
}
```

For Anthropic-built tools (server-side):

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "max_uses": 5
}
```

---

## Response Structure

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [/* ContentBlock[] */],
  "model": "claude-sonnet-4-20250514",
  "stop_reason": "end_turn" | "max_tokens" | "stop_sequence" | "tool_use",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 25,
    "output_tokens": 150,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0,
    "server_tool_use": null
  }
}
```

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Multi-part content | Yes (array of typed blocks) |
| Images | Yes (base64 or URL, jpeg/png/gif/webp) |
| Documents/PDFs | Yes (base64, plain text, nested content, URL) |
| Tool use (client) | Yes (`tool_use` / `tool_result`) |
| Tool use (server) | Yes (web_search, web_fetch, code_execution) |
| Thinking/reasoning | Yes (`thinking`, `redacted_thinking`) |
| Caching | Yes (ephemeral cache breakpoints with TTL) |
| Citations | Yes (char/page/content_block/search_result locations) |
| System message | Top-level `system` parameter (not a role) |
| Streaming | Yes (SSE with event types) |
| Multi-turn | Alternating user/assistant turns |
