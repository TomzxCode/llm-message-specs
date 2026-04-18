# Unified Agent Message Standard (UAMS)

**Version:** 1.0.0
**Purpose:** A provider-agnostic message format that can losslessly represent conversations from any LLM coding agent (Anthropic, OpenAI, Google Gemini, OpenCode, Codex, Cursor, Mistral, DeepSeek, etc.) and convert between them without information loss.

---

## Design Principles

1. **Lossless round-tripping:** Any message from any provider can be converted to UAMS and back without losing information.
2. **Union of all features:** UAMS includes every concept found across all surveyed providers.
3. **Provider metadata:** Provider-specific fields that don't map to standard UAMS fields are preserved in a `providerMeta` extension point.
4. **Flat item list:** Messages are represented as a flat list of typed items (inspired by OpenAI Responses API), not nested role-based structures.
5. **Self-describing:** Every item has a `type` discriminator and all fields are explicitly typed.

---

## Top-Level Structure

```json
{
  "$schema": "https://uams.dev/schema/v1",
  "version": "1.0.0",
  "id": "conv_abc123",
  "instructions": "string (system/developer instructions)",
  "messages": [/* Message[] */],
  "tools": [/* ToolDef[] */],
  "toolChoice": "auto" | "none" | "required" | { "type": "tool", "name": "..." },
  "model": {
    "provider": "anthropic" | "openai" | "google" | "mistral" | "deepseek" | "groq" | "xai" | "bedrock" | "azure" | "openrouter" | "custom",
    "id": "claude-sonnet-4-20250514",
    "variant": "high-reasoning"
  },
  "config": {
    "temperature": 1.0,
    "topP": 0.999,
    "topK": 40,
    "maxTokens": 8192,
    "stopSequences": ["..."],
    "seed": 42,
    "reasoning": {
      "effort": "none" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max",
      "budgetTokens": 10000,
      "includeThoughts": true,
      "level": "low" | "medium" | "high" | "minimal"
    },
    "responseFormat": {
      "type": "text" | "json_object" | "json_schema",
      "schema": {},
      "mimeType": "application/json"
    },
    "caching": {
      "enabled": true,
      "ttl": "5m" | "1h"
    },
    "safety": [{
      "category": "string",
      "threshold": "string"
    }]
  },
  "usage": {
    "inputTokens": 100,
    "outputTokens": 200,
    "reasoningTokens": 50,
    "cacheReadTokens": 0,
    "cacheWriteTokens": 0,
    "totalTokens": 300
  },
  "metadata": {
    "createdAt": "2025-01-01T00:00:00Z",
    "completedAt": "2025-01-01T00:01:00Z",
    "status": "completed" | "failed" | "in_progress" | "cancelled" | "incomplete",
    "finishReason": "stop" | "max_tokens" | "tool_use" | "content_filter" | "safety",
    "cost": 0.003,
    "providerMeta": {}
  }
}
```

---

## Message Format

A message is a typed item in a flat list. Each message has a `role`, an `id`, and an array of content `parts`.

```json
{
  "id": "msg_abc123",
  "role": "system" | "developer" | "user" | "assistant",
  "parts": [/* Part[] */],
  "name": "optional participant name",
  "metadata": {
    "createdAt": 1234567890.0,
    "completedAt": 1234567891.0,
    "model": "claude-sonnet-4-20250514",
    "provider": "anthropic",
    "agent": "main",
    "parentMessageId": "msg_parent123",
    "path": { "cwd": "/home/user/project", "root": "/home/user/project" },
    "tokens": {
      "input": 100,
      "output": 200,
      "reasoning": 50,
      "cacheRead": 0,
      "cacheWrite": 0
    },
    "cost": 0.003,
    "providerMeta": {}
  }
}
```

### Roles

| Role | Description | Providers |
|------|-------------|-----------|
| `system` | System-level instructions | OpenAI, Mistral, DeepSeek, Groq, xAI |
| `developer` | Developer instructions (replaces system for some models) | OpenAI (o1+), Codex |
| `user` | Human/user messages | All providers |
| `assistant` | Model responses | All providers |

Note: Anthropic uses a top-level `system` parameter instead of a `system` role message. In UAMS, this is stored as a `system` role message for uniformity, with a note in `providerMeta` that it should be extracted to the top-level parameter when converting back to Anthropic format.

---

## Part Types (Content Blocks)

Parts are discriminated by `type`. Every part has an `id` field.

### 1. Text Part

Plain text content.

```json
{
  "type": "text",
  "id": "part_abc123",
  "text": "Hello, how can I help you?",
  "annotations": {
    "citations": [
      {
        "type": "char_location" | "page_location" | "content_block_location" | "web_url",
        "citedText": "...",
        "documentIndex": 0,
        "documentTitle": "...",
        "startIndex": 0,
        "endIndex": 100,
        "url": "https://..."
      }
    ],
    "cacheControl": { "type": "ephemeral", "ttl": "5m" }
  },
  "flags": {
    "synthetic": false,
    "ignored": false,
    "thought": false
  },
  "providerMeta": {}
}
```

### 2. Reasoning Part (Thinking)

Extended thinking/reasoning content from the model.

```json
{
  "type": "reasoning",
  "id": "part_abc123",
  "text": "Let me think through this step by step...",
  "signature": "<opaque_signature_or_encrypted>",
  "metadata": {},
  "time": { "start": 1234567890, "end": 1234567891 },
  "providerMeta": {}
}
```

Mapping:
- Anthropic: `thinking` block (with `signature`) or `redacted_thinking` block (with `data`)
- OpenAI Responses: `reasoning` item (with `encrypted_content` and `summary`)
- Gemini: `Part` with `thought: true`
- OpenCode: `reasoning` part
- DeepSeek: `reasoning_content` field

### 3. Tool Call Part

A request from the model to execute a tool.

```json
{
  "type": "tool_call",
  "id": "part_abc123",
  "callId": "call_abc123",
  "tool": {
    "name": "get_weather",
    "namespace": null,
    "type": "function" | "shell" | "computer" | "code_interpreter" | "web_search" | "file_search" | "image_generation" | "apply_patch" | "mcp" | "custom"
  },
  "input": {
    "location": "New York"
  },
  "inputRaw": "{\"location\": \"New York\"}",
  "state": "pending" | "partial" | "completed" | "error",
  "metadata": {
    "title": "Getting weather",
    "phase": "commentary" | "final_answer",
    "serverSide": false,
    "caller": "direct" | "code_execution",
    "justification": "Need weather data to answer the question",
    "approvalRequired": false
  },
  "time": { "start": 1234567890, "end": 1234567891 },
  "providerMeta": {}
}
```

#### Tool Call Subtypes

**Shell Execution:**
```json
{
  "type": "tool_call",
  "callId": "call_abc123",
  "tool": {
    "name": "shell",
    "type": "shell"
  },
  "input": {
    "command": ["ls", "-la"],
    "workingDirectory": "/home/user",
    "environment": { "PATH": "/usr/bin" },
    "timeoutMs": 30000,
    "user": null
  },
  "state": "pending"
}
```

**File Edit / Apply Patch:**
```json
{
  "type": "tool_call",
  "callId": "call_abc123",
  "tool": {
    "name": "apply_patch",
    "type": "apply_patch"
  },
  "input": {
    "operations": [
      {
        "type": "create_file" | "update_file" | "delete_file",
        "path": "src/newfile.ts",
        "diff": "--- /dev/null\n+++ src/newfile.ts\n@@ ... @@\n+hello\n"
      }
    ]
  },
  "state": "pending"
}
```

**Computer Use:**
```json
{
  "type": "tool_call",
  "callId": "call_abc123",
  "tool": {
    "name": "computer",
    "type": "computer"
  },
  "input": {
    "action": "click" | "type" | "scroll" | "keypress" | "screenshot" | "double_click" | "wait" | "move" | "drag",
    "x": 100, "y": 200,
    "button": "left" | "right" | "wheel",
    "text": "hello"
  },
  "state": "pending"
}
```

**Code Execution:**
```json
{
  "type": "tool_call",
  "callId": "call_abc123",
  "tool": {
    "name": "code_execution",
    "type": "code_interpreter"
  },
  "input": {
    "language": "PYTHON",
    "code": "print('hello')"
  },
  "state": "pending"
}
```

**MCP Tool:**
```json
{
  "type": "tool_call",
  "callId": "call_abc123",
  "tool": {
    "name": "my_tool",
    "namespace": "my-mcp-server",
    "type": "mcp"
  },
  "input": { "arg1": "value" },
  "state": "pending"
}
```

**Search (Web/File/Code):**
```json
{
  "type": "tool_call",
  "callId": "call_abc123",
  "tool": {
    "name": "web_search" | "file_search" | "codebase_search",
    "type": "web_search" | "file_search" | "custom"
  },
  "input": {
    "query": "search terms"
  },
  "state": "pending"
}
```

### 4. Tool Result Part

The result of executing a tool call.

```json
{
  "type": "tool_result",
  "id": "part_abc123",
  "callId": "call_abc123",
  "output": {
    "text": "Sunny, 72F",
    "error": null,
    "isError": false,
    "exitCode": 0,
    "stdout": "file1.txt\nfile2.txt\n",
    "stderr": "",
    "attachments": [/* FilePart[] */],
    "structuredOutput": null,
    "items": [/* nested ToolResultItem[] for complex results */]
  },
  "time": { "start": 1234567890, "end": 1234567891 },
  "providerMeta": {}
}
```

#### Tool Result for Code Execution

```json
{
  "type": "tool_result",
  "callId": "call_abc123",
  "output": {
    "exitCode": 0,
    "stdout": "Hello\n",
    "stderr": "",
    "items": [
      { "type": "code_execution_output", "fileId": "file_abc123" }
    ],
    "outcome": "success" | "failed" | "timeout"
  }
}
```

#### Tool Result for Web Search

```json
{
  "type": "tool_result",
  "callId": "call_abc123",
  "output": {
    "items": [
      {
        "type": "search_result",
        "url": "https://...",
        "title": "...",
        "encryptedContent": "...",
        "pageAge": "2 days ago"
      }
    ]
  }
}
```

#### Tool Result for Computer Use

```json
{
  "type": "tool_result",
  "callId": "call_abc123",
  "output": {
    "items": [
      {
        "type": "screenshot",
        "imageUrl": "data:image/png;base64,...",
        "fileId": "file_abc123"
      }
    ],
    "acknowledgedSafetyChecks": [
      { "id": "sc_abc123", "code": "...", "message": "..." }
    ]
  }
}
```

### 5. File Part (Images/Documents/Media)

Binary or URL-based media content.

```json
{
  "type": "file",
  "id": "part_abc123",
  "media": {
    "mimeType": "image/jpeg" | "image/png" | "image/gif" | "image/webp" | "application/pdf" | "audio/wav" | "audio/mp3" | "video/mp4" | "text/plain" | "...",
    "data": "<base64 or null>",
    "url": "https://... or data:...",
    "fileId": "file_abc123",
    "fileUri": "gs://bucket/file.pdf"
  },
  "filename": "document.pdf",
  "metadata": {
    "video": {
      "startOffset": { "seconds": 0 },
      "endOffset": { "seconds": 60 },
      "fps": 1.0
    },
    "image": {
      "detail": "auto" | "low" | "high"
    },
    "mediaResolution": "low" | "medium" | "high" | "ultra_high"
  },
  "source": {
    "type": "file" | "symbol" | "resource",
    "path": "/home/user/project/src/main.ts",
    "text": { "value": "...", "start": 0, "end": 100 },
    "range": { "startLine": 1, "endLine": 10 },
    "name": "MyFunction",
    "clientName": "lsp",
    "uri": "file:///..."
  },
  "providerMeta": {}
}
```

### 6. Subtask Part (Sub-Agent Invocation)

Delegation to a sub-agent or spawned agent.

```json
{
  "type": "subtask",
  "id": "part_abc123",
  "prompt": "Fix the bug in auth.ts",
  "description": "Bug fix task",
  "agent": "code-fixer",
  "model": {
    "provider": "anthropic",
    "id": "claude-sonnet-4-20250514"
  },
  "command": "fix-bug",
  "providerMeta": {}
}
```

### 7. Step Part (Multi-Step Tracking)

Marks the beginning or end of a processing step within an agent turn.

**Step Start:**
```json
{
  "type": "step_start",
  "id": "part_abc123",
  "snapshot": "git_sha_abc123",
  "providerMeta": {}
}
```

**Step Finish:**
```json
{
  "type": "step_finish",
  "id": "part_abc123",
  "reason": "completed",
  "snapshot": "git_sha_def456",
  "usage": {
    "inputTokens": 100,
    "outputTokens": 200,
    "reasoningTokens": 50,
    "cacheReadTokens": 0,
    "cacheWriteTokens": 0
  },
  "cost": 0.003,
  "providerMeta": {}
}
```

### 8. Snapshot Part (Git/State Tracking)

```json
{
  "type": "snapshot",
  "id": "part_abc123",
  "snapshot": "git_sha_abc123",
  "providerMeta": {}
}
```

### 9. Patch Part

```json
{
  "type": "patch",
  "id": "part_abc123",
  "hash": "abc123",
  "files": ["src/main.ts", "src/utils.ts"],
  "providerMeta": {}
}
```

### 10. Agent Part (Agent Identification)

```json
{
  "type": "agent",
  "id": "part_abc123",
  "name": "main",
  "source": {
    "value": "original text",
    "start": 0,
    "end": 100
  },
  "providerMeta": {}
}
```

### 11. Retry Part

```json
{
  "type": "retry",
  "id": "part_abc123",
  "attempt": 2,
  "error": {
    "name": "APIError",
    "message": "Rate limited",
    "code": 429,
    "status": 429
  },
  "time": { "created": 1234567890 },
  "providerMeta": {}
}
```

### 12. Compaction Part (Context Compression)

```json
{
  "type": "compaction",
  "id": "part_abc123",
  "encryptedContent": "...",
  "auto": true,
  "overflow": false,
  "providerMeta": {}
}
```

### 13. MCP Approval Part

```json
{
  "type": "mcp_approval",
  "id": "part_abc123",
  "approvalType": "request" | "response",
  "requestId": "apr_abc123",
  "serverLabel": "my-mcp-server",
  "toolName": "dangerous_tool",
  "arguments": {},
  "approved": true,
  "reason": "User approved",
  "providerMeta": {}
}
```

### 14. Image Generation Part

```json
{
  "type": "image_generation",
  "id": "part_abc123",
  "status": "completed",
  "result": "<base64>",
  "revisedPrompt": "...",
  "providerMeta": {}
}
```

### 15. Item Reference Part

```json
{
  "type": "item_reference",
  "id": "part_abc123",
  "referenceId": "ref_abc123",
  "providerMeta": {}
}
```

---

## Tool Definition Format

```json
{
  "name": "get_weather",
  "description": "Get the current weather for a location",
  "type": "function" | "shell" | "computer" | "code_interpreter" | "web_search" | "file_search" | "image_generation" | "apply_patch" | "mcp" | "retrieval" | "custom",
  "parameters": {
    "type": "object",
    "properties": {
      "location": { "type": "string", "description": "City name" }
    },
    "required": ["location"],
    "additionalProperties": false
  },
  "strict": true,
  "namespace": "my-mcp-server",
  "serverLabel": "my-mcp-server",
  "annotations": {},
  "cacheControl": { "type": "ephemeral", "ttl": "5m" },
  "providerMeta": {}
}
```

---

## Error Format

```json
{
  "name": "APIError" | "AuthenticationError" | "OutputLengthError" | "AbortedError" | "ContextOverflowError" | "StructuredOutputError",
  "message": "Rate limited",
  "code": 429,
  "status": 429,
  "refusal": "I cannot answer that.",
  "providerMeta": {}
}
```

---

## Provider Conversion Mapping

### Anthropic (Claude) <-> UAMS

| Anthropic | UAMS |
|-----------|------|
| `system` param | Message with `role: "system"` |
| `tool_use` block | `tool_call` part |
| `tool_result` block | `tool_result` part |
| `thinking` block | `reasoning` part (with `signature`) |
| `redacted_thinking` block | `reasoning` part (with encrypted `signature`) |
| `image` block (base64) | `file` part (with `media.data`) |
| `image` block (url) | `file` part (with `media.url`) |
| `document` block (pdf) | `file` part (with `media.mimeType: "application/pdf"`) |
| `server_tool_use` block | `tool_call` part (with `metadata.serverSide: true`) |
| `web_search_tool_result` | `tool_result` part (with `output.items` containing search results) |
| `code_execution_tool_result` | `tool_result` part (with `output.exitCode`, `stdout`, `stderr`) |
| `cache_control` | `annotations.cacheControl` on the part |
| Citations | `annotations.citations` on the text part |

### OpenAI Chat Completions <-> UAMS

| OpenAI | UAMS |
|--------|------|
| `system` role | `role: "system"` message |
| `developer` role | `role: "developer"` message |
| `user` role | `role: "user"` message |
| `assistant` role | `role: "assistant"` message |
| `tool` role | `tool_result` part (in user message) |
| `tool_calls[].function` | `tool_call` part |
| `function_call` (deprecated) | `tool_call` part |
| `image_url` content | `file` part (with `media.url`) |
| `input_audio` content | `file` part (with `media.mimeType: "audio/wav"`) |
| `file` content | `file` part (with `media.data`) |
| `refusal` | Error with `refusal` field |
| `reasoning_effort` | `config.reasoning.effort` |
| Reasoning tokens in usage | `usage.reasoningTokens` |

### OpenAI Responses API <-> UAMS

| Responses API | UAMS |
|---------------|------|
| `message` (user/system/dev) | Message with `role` |
| `function_call` item | `tool_call` part |
| `function_call_output` item | `tool_result` part |
| `local_shell_call` item | `tool_call` part (type: `shell`) |
| `local_shell_call_output` | `tool_result` part |
| `shell_call` item | `tool_call` part (type: `shell`) |
| `shell_call_output` | `tool_result` part |
| `apply_patch_call` item | `tool_call` part (type: `apply_patch`) |
| `apply_patch_call_output` | `tool_result` part |
| `computer_call` item | `tool_call` part (type: `computer`) |
| `computer_call_output` | `tool_result` part |
| `reasoning` item | `reasoning` part |
| `file_search_call` | `tool_call` part (type: `file_search`) |
| `web_search_call` | `tool_call` part (type: `web_search`) |
| `image_generation_call` | `image_generation` part |
| `code_interpreter_call` | `tool_call` part (type: `code_interpreter`) |
| `mcp_call` | `tool_call` part (type: `mcp`) |
| `mcp_approval_request` | `mcp_approval` part |
| `mcp_approval_response` | `mcp_approval` part |
| `compaction` | `compaction` part |
| `ghost_snapshot` | `snapshot` part |
| `custom_tool_call` | `tool_call` part (type: `custom`) |
| `previous_response_id` | `metadata.providerMeta.previousResponseId` |
| `instructions` param | `instructions` field |

### Google Gemini <-> UAMS

| Gemini | UAMS |
|--------|------|
| `systemInstruction` param | Message with `role: "system"` |
| `Content` (role: user/model) | Message with `role: "user"` / `"assistant"` |
| `Part.text` | `text` part |
| `Part.inlineData` | `file` part (with `media.data`) |
| `Part.fileData` | `file` part (with `media.fileUri`) |
| `Part.functionCall` | `tool_call` part |
| `Part.functionResponse` | `tool_result` part |
| `Part.executableCode` | `tool_call` part (type: `code_interpreter`) |
| `Part.codeExecutionResult` | `tool_result` part |
| `Part.thought: true` | `reasoning` part |
| `Part.videoMetadata` | `file.metadata.video` |
| `thinkingConfig` | `config.reasoning` |
| `googleSearch` tool | `tool_call` part (type: `web_search`, serverSide) |
| `codeExecution` tool | `tool_call` part (type: `code_interpreter`, serverSide) |
| `computerUse` tool | `tool_call` part (type: `computer`, serverSide) |
| Safety ratings | `metadata.providerMeta.safetyRatings` |
| Grounding metadata | `metadata.providerMeta.groundingMetadata` |
| Citation metadata | `annotations.citations` |

### OpenCode <-> UAMS

| OpenCode | UAMS |
|----------|------|
| `user` message | Message with `role: "user"` |
| `assistant` message | Message with `role: "assistant"` |
| `system` field on user | Message with `role: "system"` (extracted) |
| `TextPart` | `text` part |
| `ReasoningPart` | `reasoning` part |
| `ToolPart` (pending) | `tool_call` part (state: `pending`) |
| `ToolPart` (running) | `tool_call` part (state: `partial`) |
| `ToolPart` (completed) | `tool_call` part (state: `completed`) + `tool_result` part |
| `ToolPart` (error) | `tool_call` part (state: `error`) + `tool_result` part |
| `FilePart` | `file` part |
| `SubtaskPart` | `subtask` part |
| `StepStartPart` | `step_start` part |
| `StepFinishPart` | `step_finish` part |
| `SnapshotPart` | `snapshot` part |
| `PatchPart` | `patch` part |
| `AgentPart` | `agent` part |
| `RetryPart` | `retry` part |
| `CompactionPart` | `compaction` part |
| Tool state machine | `tool_call.state` field |
| Tool attachments | `tool_result.output.attachments` |

### Cursor <-> UAMS

| Cursor | UAMS |
|--------|------|
| System prompt sections | Message with `role: "system"` |
| `multi_tool_use.parallel` | Multiple `tool_call` parts in one message |
| `edit_file` (sketch-based) | `tool_call` part (type: `custom`, name: `edit_file`) |
| `search_replace` | `tool_call` part (type: `custom`, name: `search_replace`) |
| `reapply` | `tool_call` part (type: `custom`, name: `reapply`) |
| `run_terminal_cmd` | `tool_call` part (type: `shell`) |
| `codebase_search` | `tool_call` part (type: `custom`, name: `codebase_search`) |
| Context compaction (self-summary) | `compaction` part |
| Memory persistence | Stored in `providerMeta` |
| Code citations (```startLine:endLine:filepath```) | `annotations.citations` |

### Codex CLI <-> UAMS

| Codex | UAMS |
|-------|------|
| `ResponseItem::Message` | Message with `role` |
| `ResponseItem::Reasoning` | `reasoning` part |
| `ResponseItem::FunctionCall` | `tool_call` part (type: `function`) |
| `ResponseItem::FunctionCallOutput` | `tool_result` part |
| `ResponseItem::LocalShellCall` | `tool_call` part (type: `shell`) |
| `ResponseItem::CustomToolCall` | `tool_call` part (type: `custom`) |
| `ResponseItem::GhostSnapshot` | `snapshot` part |
| `ResponseItem::Compaction` | `compaction` part |
| `ContentItem::InputText` | `text` part |
| `ContentItem::InputImage` | `file` part |
| `ContentItem::OutputText` | `text` part |
| Message `phase: "commentary"/"final_answer"` | `providerMeta.phase` on message |
| `CollabToolCallItem` | `subtask` part |
| `ShellToolCallParams` | `tool_call.input` |
| `ExecToolCallOutput` | `tool_result.output` |

---

## Losslessness Guarantee

The `providerMeta` field on every entity (messages, parts, tool definitions, top-level) ensures that any provider-specific information that doesn't have a native UAMS equivalent is preserved. This means:

1. **Forward conversion** (provider -> UAMS): All provider fields are mapped to UAMS fields. Unmapped fields go into `providerMeta`.
2. **Backward conversion** (UAMS -> provider): UAMS fields are mapped to provider fields. `providerMeta` fields are restored to their original positions.

This guarantees **lossless round-tripping** for any provider's messages.

---

## Type Summary

### Message Roles
`system` | `developer` | `user` | `assistant`

### Part Types
`text` | `reasoning` | `tool_call` | `tool_result` | `file` | `subtask` | `step_start` | `step_finish` | `snapshot` | `patch` | `agent` | `retry` | `compaction` | `mcp_approval` | `image_generation` | `item_reference`

### Tool Types
`function` | `shell` | `computer` | `code_interpreter` | `web_search` | `file_search` | `image_generation` | `apply_patch` | `mcp` | `retrieval` | `custom`

### Tool Call States
`pending` | `partial` | `completed` | `error`

### Finish Reasons
`stop` | `max_tokens` | `tool_use` | `content_filter` | `safety` | `recitation`

### Configuration
- Reasoning: `effort`, `budgetTokens`, `includeThoughts`, `level`
- Response: `format` (text/json_object/json_schema), `schema`, `mimeType`
- Caching: `enabled`, `ttl`
- Safety: per-provider categories and thresholds
