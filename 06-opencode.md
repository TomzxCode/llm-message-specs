# OpenCode Internal Message Specification

**Repository:** https://github.com/anomalyco/opencode
**Language:** TypeScript (Bun runtime)
**AI SDK:** Vercel AI SDK v5
**Schema:** Zod + Effect Schema
**Storage:** SQLite via Drizzle ORM

OpenCode is a terminal-based coding agent with its own rich internal message format that normalizes across multiple LLM providers (Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, DeepSeek, etc.).

---

## Message Roles

Two roles stored as messages:

| Role | Description |
|------|-------------|
| `user` | User input messages |
| `assistant` | Model responses |

System prompts are attached to the `User` message via a `system` field and injected at the provider transform layer.

---

## Message Structure

### User Message

```typescript
{
  id: string,                    // MessageID
  sessionID: string,             // SessionID
  role: "user",
  time: { created: number },
  format: "text" | "json_schema",  // optional
  agent: string,                 // Agent name handling this turn
  model: {
    providerID: string,          // e.g., "anthropic", "openai"
    modelID: string,             // e.g., "claude-sonnet-4-20250514"
    variant: string              // optional reasoning variant
  },
  system: string,                // System prompt (injected per-turn)
  tools: { [toolName: string]: boolean }, // Tool availability
  summary: {                     // optional compaction summary
    title: string,
    body: string,
    diffs: FileDiff[]
  }
}
```

### Assistant Message

```typescript
{
  id: string,
  sessionID: string,
  role: "assistant",
  parentID: string,              // Corresponding UserMessage ID
  time: { created: number, completed?: number },
  modelID: string,
  providerID: string,
  agent: string,
  path: { cwd: string, root: string },
  cost: number,
  tokens: {
    total?: number,
    input: number,
    output: number,
    reasoning: number,
    cache: { read: number, write: number }
  },
  error?: APIError,
  finish?: string,               // Finish reason
  variant?: string,              // Reasoning variant used
  structured?: any               // Structured output data
}
```

---

## Part Types (Content Blocks)

Messages contain an array of typed "parts" (discriminated by `type`).

### 1. Text Part

```typescript
{
  type: "text",
  id: string,
  text: string,
  synthetic?: boolean,           // Auto-generated text (e.g., compaction)
  ignored?: boolean,             // Skip when converting to model messages
  time?: { start: number, end?: number },
  metadata?: Record<string, any>
}
```

### 2. Reasoning Part (thinking)

```typescript
{
  type: "reasoning",
  id: string,
  text: string,
  metadata?: Record<string, any>,
  time: { start: number, end?: number }
}
```

### 3. Tool Part (tool call + result)

```typescript
{
  type: "tool",
  id: string,
  callID: string,               // Tool call identifier
  tool: string,                  // Tool name (e.g., "bash", "edit", "read")
  state: ToolState,              // Discriminated union (see below)
  metadata?: Record<string, any>
}
```

#### Tool States

**Pending:**
```typescript
{ status: "pending", input: Record<string, any>, raw: string }
```

**Running:**
```typescript
{ status: "running", input: Record<string, any>, title?: string, metadata?: Record<string, any>, time: { start: number } }
```

**Completed:**
```typescript
{
  status: "completed",
  input: Record<string, any>,
  output: string,
  title: string,
  metadata: Record<string, any>,
  time: { start: number, end: number, compacted?: number },
  attachments?: FilePart[]       // Images/files from tool results
}
```

**Error:**
```typescript
{
  status: "error",
  input: Record<string, any>,
  error: string,
  metadata?: Record<string, any>,
  time: { start: number, end: number }
}
```

### 4. File Part (images/files)

```typescript
{
  type: "file",
  id: string,
  mime: string,                  // e.g., "image/png", "application/pdf"
  filename?: string,
  url: string,                   // data: URL or regular URL
  source?: {
    type: "file",                // FileSource
    path: string,
    text: { value: string, start: number, end: number }
  } | {
    type: "symbol",              // SymbolSource
    path: string,
    range: LSP.Range,
    name: string,
    kind: number
  } | {
    type: "resource",            // ResourceSource
    clientName: string,
    uri: string
  }
}
```

### 5. Step Start Part

```typescript
{
  type: "step-start",
  id: string,
  snapshot?: string              // Git snapshot reference
}
```

### 6. Step Finish Part

```typescript
{
  type: "step-finish",
  id: string,
  reason: string,
  snapshot?: string,
  cost: number,
  tokens: {
    total?: number,
    input: number,
    output: number,
    reasoning: number,
    cache: { read: number, write: number }
  }
}
```

### 7. Subtask Part (sub-agent)

```typescript
{
  type: "subtask",
  id: string,
  prompt: string,
  description: string,
  agent: string,
  model?: { providerID: string, modelID: string },
  command?: string
}
```

### 8. Snapshot Part

```typescript
{
  type: "snapshot",
  id: string,
  snapshot: string               // Git snapshot hash
}
```

### 9. Patch Part

```typescript
{
  type: "patch",
  id: string,
  hash: string,
  files: string[]
}
```

### 10. Agent Part

```typescript
{
  type: "agent",
  id: string,
  name: string,
  source?: { value: string, start: number, end: number }
}
```

### 11. Retry Part

```typescript
{
  type: "retry",
  id: string,
  attempt: number,
  error: APIError,
  time: { created: number }
}
```

### 12. Compaction Part

```typescript
{
  type: "compaction",
  id: string,
  auto: boolean,
  overflow?: boolean
}
```

---

## API-Facing Format (v2)

A simplified subset for external consumers (TUI, desktop app):

```typescript
type MessagePart =
  | { type: "text", text: string }
  | { type: "reasoning", text: string }
  | { type: "tool-invocation", toolInvocation: ToolInvocation }
  | { type: "source-url", url: string, title?: string }
  | { type: "file", mime: string, url: string, filename?: string }
  | { type: "step-start", snapshot?: string }
```

Tool invocation states:

```typescript
type ToolInvocation =
  | { state: "call", toolCallId: string, toolName: string, args: any, step?: number }
  | { state: "partial-call", toolCallId: string, toolName: string, args: any, step?: number }
  | { state: "result", toolCallId: string, toolName: string, args: any, result: any, step?: number }
```

---

## Built-in Tools

| Tool | Description |
|------|-------------|
| `bash` | Shell command execution |
| `read` | File reading |
| `write` | File writing |
| `edit` | Search/replace file editing |
| `multiedit` | Multiple search/replace edits |
| `apply_patch` | Apply unified diff patches |
| `glob` | File pattern matching |
| `grep` | Content search |
| `codesearch` | Semantic code search |
| `webfetch` | URL content fetching |
| `websearch` | Web search |
| `lsp` | LSP operations |
| `task` | Sub-agent tasks |
| `question` | User questions |
| `skill` | Skill invocation |
| `todo` | Todo list management |

---

## Provider-Specific Reasoning Configuration

| Provider | Configuration |
|----------|---------------|
| Anthropic | `thinking: { type: "enabled"/"adaptive", budgetTokens }` |
| OpenAI | `reasoningEffort: "none"/"minimal"/"low"/"medium"/"high"/"xhigh"` |
| Google | `thinkingConfig: { includeThoughts: true, thinkingBudget/Level }` |
| Bedrock | `reasoningConfig: { type: "enabled"/"adaptive", budgetTokens }` |
| Azure | `reasoningEffort` levels |
| Mistral | `enable_thinking` flag |
| DeepSeek | Provider-specific thinking flags |

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Multi-part content | Yes (part-based architecture) |
| Images/files | Yes (FilePart with MIME types, data URLs) |
| Tool use | Yes (rich state machine: pending/running/completed/error) |
| Sub-agents | Yes (SubtaskPart) |
| Reasoning/thinking | Yes (ReasoningPart, per-provider config) |
| Step tracking | Yes (StepStart/StepFinish with token counts) |
| Git integration | Yes (SnapshotPart, PatchPart) |
| Error handling | Yes (RetryPart, per-tool error state) |
| Context compaction | Yes (CompactionPart) |
| Multi-provider | Yes (Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, DeepSeek, etc.) |
| Structured output | Yes (format + schema support) |
