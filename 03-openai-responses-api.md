# OpenAI Responses API Specification

**API Endpoint:** `POST https://api.openai.com/v1/responses`
**Documentation:** https://platform.openai.com/docs/api-reference/responses

The Responses API is a newer API that uses a flat list of input/output items rather than role-based messages. It is the API used by Codex CLI and other OpenAI agent products.

---

## Top-Level Request Structure

```json
{
  "model": "gpt-4o",
  "input": [/* ResponseInputItem[] */] | "string",
  "instructions": "System/developer instructions",
  "tools": [/* Tool[] */],
  "tool_choice": "auto" | "none" | "required" | { ... },
  "parallel_tool_calls": true,
  "temperature": 1.0,
  "top_p": 1.0,
  "max_output_tokens": 4096,
  "stream": false,
  "reasoning": {
    "effort": "none" | "minimal" | "low" | "medium" | "high" | "xhigh",
    "summary": "auto" | "none"
  },
  "text": {
    "format": { "type": "text" } | { "type": "json_schema", ... },
    "verbosity": "low" | "medium" | "high"
  },
  "previous_response_id": "resp_abc123",
  "store": true,
  "include": ["reasoning.encrypted_content"],
  "truncation": "auto" | "disabled",
  "metadata": { "key": "value" }
}
```

---

## Input Item Types

The `input` array is a flat list of typed items (discriminated by `type`).

### 1. Message Input

```json
{
  "type": "message",
  "role": "user" | "system" | "developer",
  "content": [/* ContentPart[] */]
}
```

Content part types:

**Input Text:**
```json
{ "type": "input_text", "text": "Hello" }
```

**Input Image:**
```json
{ "type": "input_image", "image_url": "https://... or data:..." }
```

**Output Text (from previous assistant responses):**
```json
{ "type": "output_text", "text": "Response text" }
```

**Refusal:**
```json
{ "type": "refusal", "refusal": "I cannot answer." }
```

### 2. Easy Input Message (shorthand)

```json
{
  "type": "message",
  "role": "user",
  "content": "Just a string"
}
```

### 3. Function Tool Call (from model)

```json
{
  "type": "function_call",
  "id": "fc_abc123",
  "call_id": "call_abc123",
  "name": "get_weather",
  "arguments": "{\"location\": \"NYC\"}",
  "status": "completed"
}
```

### 4. Function Call Output (tool result)

```json
{
  "type": "function_call_output",
  "call_id": "call_abc123",
  "output": "Sunny, 72F",
  "status": "completed"
}
```

The `output` can also be a structured list:

```json
{
  "type": "function_call_output",
  "call_id": "call_abc123",
  "output": [
    { "type": "input_text", "text": "result" },
    { "type": "input_image", "image_url": "data:..." }
  ]
}
```

### 5. Shell Call

```json
{
  "type": "shell_call",
  "id": "sc_abc123",
  "call_id": "call_abc123",
  "action": {
    "commands": ["ls -la"],
    "timeout_ms": 30000,
    "max_output_length": 10000
  },
  "environment": {
    "type": "local"
  },
  "status": "completed"
}
```

### 6. Shell Call Output

```json
{
  "type": "shell_call_output",
  "call_id": "call_abc123",
  "output": [
    { "type": "stdout", "text": "file1.txt\nfile2.txt\n" },
    { "type": "exit_code", "code": 0 }
  ],
  "status": "completed"
}
```

### 7. Local Shell Call

```json
{
  "type": "local_shell_call",
  "id": "lsc_abc123",
  "call_id": "call_abc123",
  "action": {
    "type": "exec",
    "command": ["ls", "-la"],
    "working_directory": "/home/user",
    "env": { "PATH": "/usr/bin" },
    "timeout_ms": 30000
  },
  "status": "completed"
}
```

### 8. Local Shell Call Output

```json
{
  "type": "local_shell_call_output",
  "id": "lsc_output_abc123",
  "output": "{\"stdout\": \"file1.txt\", \"exit_code\": 0}",
  "status": "completed"
}
```

### 9. Apply Patch Call

```json
{
  "type": "apply_patch_call",
  "id": "apc_abc123",
  "call_id": "call_abc123",
  "operation": {
    "type": "create_file" | "update_file" | "delete_file",
    "path": "src/newfile.ts",
    "diff": "--- /dev/null\n+++ src/newfile.ts\n@@ -0,0 +1,5 @@\n+hello\n"
  },
  "status": "completed"
}
```

### 10. Apply Patch Call Output

```json
{
  "type": "apply_patch_call_output",
  "call_id": "call_abc123",
  "status": "completed" | "failed",
  "output": "Applied successfully"
}
```

### 11. Computer Use Call

```json
{
  "type": "computer_call",
  "id": "cc_abc123",
  "call_id": "call_abc123",
  "action": {
    "type": "click" | "type" | "scroll" | "keypress" | "screenshot" | "double_click" | "triple_click" | "wait" | "move" | "drag",
    "x": 100, "y": 200,
    "button": "left" | "right" | "wheel",
    "text": "hello"
  },
  "status": "completed"
}
```

### 12. Computer Call Output

```json
{
  "type": "computer_call_output",
  "call_id": "call_abc123",
  "output": {
    "type": "computer_screenshot",
    "image_url": "data:image/png;base64,...",
    "file_id": "file-abc123"
  },
  "acknowledged_safety_checks": [
    { "id": "sc_abc123", "code": "...", "message": "..." }
  ]
}
```

### 13. File Search Call

```json
{
  "type": "file_search_call",
  "id": "fs_abc123",
  "queries": ["search terms"],
  "status": "completed",
  "results": [
    {
      "file_id": "file-abc123",
      "file_name": "doc.pdf",
      "text": "matching text...",
      "score": 0.95
    }
  ]
}
```

### 14. Web Search Call

```json
{
  "type": "web_search_call",
  "id": "ws_abc123",
  "status": "completed",
  "action": { "type": "search", "query": "..." }
}
```

### 15. Image Generation Call

```json
{
  "type": "image_generation_call",
  "id": "ig_abc123",
  "status": "completed",
  "result": "<base64>"
}
```

### 16. Code Interpreter Call

```json
{
  "type": "code_interpreter_call",
  "id": "ci_abc123",
  "code": "print('hello')",
  "status": "completed",
  "results": [
    { "type": "file", "file_id": "..." }
  ]
}
```

### 17. MCP (Model Context Protocol) Items

**MCP List Tools:**
```json
{
  "type": "mcp_list_tools",
  "id": "mcp_abc123",
  "server_label": "my-mcp-server",
  "tools": [
    {
      "name": "my_tool",
      "description": "...",
      "input_schema": { /* JSON Schema */ },
      "annotations": {}
    }
  ]
}
```

**MCP Call:**
```json
{
  "type": "mcp_call",
  "id": "mcp_call_abc123",
  "server_label": "my-mcp-server",
  "name": "my_tool",
  "arguments": "{\"arg1\": \"value\"}",
  "output": "result text",
  "error": null,
  "status": "completed"
}
```

**MCP Approval Request:**
```json
{
  "type": "mcp_approval_request",
  "id": "mcp_apr_abc123",
  "server_label": "my-mcp-server",
  "name": "dangerous_tool",
  "arguments": "{}"
}
```

**MCP Approval Response:**
```json
{
  "type": "mcp_approval_response",
  "approval_request_id": "mcp_apr_abc123",
  "approve": true,
  "reason": "User approved"
}
```

### 18. Custom Tool Call

```json
{
  "type": "custom_tool_call",
  "id": "ct_abc123",
  "call_id": "call_abc123",
  "name": "my_custom_tool",
  "input": "JSON string or structured input",
  "status": "completed"
}
```

### 19. Custom Tool Call Output

```json
{
  "type": "custom_tool_call_output",
  "call_id": "call_abc123",
  "output": "result"
}
```

### 20. Reasoning Item

```json
{
  "type": "reasoning",
  "id": "rs_abc123",
  "summary": [
    { "type": "summary_text", "text": "I need to search for..." }
  ],
  "encrypted_content": "..."
}
```

### 21. Item Reference

```json
{
  "type": "item_reference",
  "id": "ref_abc123"
}
```

### 22. Compaction Item

```json
{
  "type": "compaction",
  "encrypted_content": "..."
}
```

---

## Response Structure

```json
{
  "id": "resp_abc123",
  "object": "response",
  "model": "gpt-4o",
  "status": "completed" | "failed" | "in_progress" | "cancelled" | "queued" | "incomplete",
  "output": [/* ResponseOutputItem[] */],
  "instructions": "...",
  "tools": [],
  "parallel_tool_calls": true,
  "previous_response_id": null,
  "created_at": 1234567890,
  "completed_at": 1234567891,
  "usage": {
    "input_tokens": 100,
    "output_tokens": 200,
    "total_tokens": 300,
    "input_tokens_details": { "cached_tokens": 50 },
    "output_tokens_details": { "reasoning_tokens": 80 }
  },
  "conversation": {
    "id": "conv_abc123"
  },
  "metadata": {}
}
```

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Flat item list | Yes (no nested role-based structure) |
| Multi-part content | Yes (typed content parts) |
| Images | Yes (URL or data URL) |
| Tool use | Yes (function_call / function_call_output) |
| Shell execution | Yes (shell_call, local_shell_call) |
| File editing | Yes (apply_patch_call) |
| Computer use | Yes (computer_call) |
| Web search | Yes (web_search_call, built-in) |
| File search | Yes (file_search_call, built-in) |
| Image generation | Yes (image_generation_call, built-in) |
| Code interpreter | Yes (code_interpreter_call, built-in) |
| MCP support | Yes (mcp_list_tools, mcp_call, mcp_approval) |
| Thinking/reasoning | Yes (reasoning item with encrypted content) |
| Context compaction | Yes (compaction item) |
| Streaming | Yes (SSE with item-level events) |
| Conversation chaining | Yes (previous_response_id, conversation ID) |
| Custom tools | Yes (custom_tool_call / custom_tool_call_output) |
| Tool search | Yes (tool_search_call) |
| Parallel tool calls | Yes |
| Multi-turn | Via previous_response_id or full input array |
