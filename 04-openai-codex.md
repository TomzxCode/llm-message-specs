# OpenAI Codex CLI Message Specification

**Repository:** https://github.com/openai/codex
**Language:** Rust (codex-rs) with TypeScript SDK
**Underlying API:** OpenAI Responses API

Codex CLI is a terminal-based coding agent that uses the OpenAI Responses API internally. It has its own internal representation layer on top of the Responses API items.

---

## Architecture Layers

1. **Wire Protocol:** OpenAI Responses API (`ResponseItem` objects)
2. **Internal Protocol:** Codex Rust types (`codex-rs/protocol/`)
3. **Exec Events:** JSONL event stream (`codex-rs/exec/`)
4. **TypeScript SDK:** TypeScript type wrappers (`sdk/typescript/`)

---

## Internal Response Item Types

The core enum `ResponseItem` is a tagged union:

```rust
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ResponseItem {
    Message {
        id: Option<String>,
        role: "user" | "assistant" | "developer",
        content: Vec<ContentItem>,
        end_turn: Option<bool>,
        phase: Option<MessagePhase>,  // "commentary" | "final_answer"
    },
    Reasoning {
        id: String,
        summary: Vec<ReasoningSummary>,
        content: Option<Vec<ReasoningContent>>,
        encrypted_content: Option<String>,
    },
    FunctionCall {
        id: Option<String>,
        name: String,
        namespace: Option<String>,
        arguments: String,
        call_id: String,
    },
    FunctionCallOutput {
        call_id: String,
        output: FunctionCallOutputPayload,
    },
    LocalShellCall {
        id: Option<String>,
        call_id: Option<String>,
        status: "completed" | "in_progress" | "incomplete",
        action: LocalShellAction,
    },
    CustomToolCall {
        id: Option<String>,
        status: Option<String>,
        call_id: String,
        name: String,
        input: String,
    },
    CustomToolCallOutput {
        call_id: String,
        name: Option<String>,
        output: FunctionCallOutputPayload,
    },
    ToolSearchCall { ... },
    ToolSearchOutput { ... },
    WebSearchCall { ... },
    ImageGenerationCall { ... },
    GhostSnapshot { ... },
    Compaction { encrypted_content: String },
    Other,
}
```

### Content Item Types

```rust
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ContentItem {
    InputText { text: String },
    InputImage { image_url: String },
    OutputText { text: String },
}
```

### Message Phases

Assistant messages use a `phase` field to distinguish:
- **`commentary`** -- Mid-turn narration (more tool calls may follow)
- **`final_answer`** -- Terminal answer for the turn

---

## Shell Tool Parameters

When a `FunctionCall` has `name == "shell"` or `"container.exec"`:

```rust
pub struct ShellToolCallParams {
    pub command: Vec<String>,
    pub workdir: Option<String>,
    pub timeout_ms: Option<u64>,
    pub sandbox_permissions: Option<SandboxPermissions>,
    pub prefix_rule: Option<Vec<String>>,
    pub additional_permissions: Option<PermissionProfile>,
    pub justification: Option<String>,
}
```

---

## Function Call Output Format

The output payload supports two formats:

```rust
pub enum FunctionCallOutputBody {
    Text(String),
    ContentItems(Vec<FunctionCallOutputContentItem>),
}

pub enum FunctionCallOutputContentItem {
    InputText { text: String },
    InputImage { image_url: String, detail: Option<ImageDetail> },
}
```

---

## Exec Event Stream (JSONL)

The `codex exec` command emits a JSONL event stream with these event types:

```json
{ "type": "thread.started", ... }
{ "type": "turn.started", ... }
{ "type": "turn.completed", ... }
{ "type": "turn.failed", ... }
{ "type": "item.started", ... }
{ "type": "item.updated", ... }
{ "type": "item.completed", ... }
{ "type": "error", ... }
```

### Thread Item Types (TypeScript SDK)

Each item within events:

**Command Execution Item:**
```typescript
interface CommandExecutionItem {
  id: string;
  type: "command_execution";
  command: string;
  aggregated_output: string;
  exit_code?: number;
  status: "in_progress" | "completed" | "failed";
}
```

**File Change Item:**
```typescript
interface FileChangeItem {
  id: string;
  type: "file_change";
  changes: Array<{ path: string; kind: "add" | "delete" | "update" }>;
  status: "completed" | "failed";
}
```

**MCP Tool Call Item:**
```typescript
interface McpToolCallItem {
  id: string;
  type: "mcp_tool_call";
  server: string;
  tool: string;
  arguments: unknown;
  result?: { content: McpContentBlock[]; structured_content: unknown };
  error?: { message: string };
  status: "in_progress" | "completed" | "failed";
}
```

**Web Search Item:**
```typescript
interface WebSearchItem {
  id: string;
  type: "web_search";
  query: string;
}
```

**Reasoning Item:**
```typescript
interface ReasoningItem {
  id: string;
  type: "reasoning";
  text: string;
}
```

**Error Item:**
```typescript
interface ErrorItem {
  id: string;
  type: "error";
  message: string;
}
```

**Collaboration Tool Call Item (multi-agent):**
```typescript
interface CollabToolCallItem {
  id: string;
  type: "collab_tool_call";
  tool: "spawn_agent" | "send_input" | "wait" | "close_agent";
  sender_thread_id: string;
  receiver_thread_ids: string[];
  prompt?: string;
  agents_states: Record<string, CollabAgentState>;
  status: CollabToolCallStatus;
}
```

---

## Conversation Management

### Prompt Assembly

```rust
pub struct Prompt {
    pub input: Vec<ResponseItem>,
    pub tools: Vec<ToolSpec>,
    pub parallel_tool_calls: bool,
    pub base_instructions: BaseInstructions,
    pub personality: Option<Personality>,
    pub output_schema: Option<Value>,
}
```

### Context Compaction

When context grows too large, the system calls a `/responses/compact` endpoint which produces a `Compaction` item with `encrypted_content` that replaces the full history.

### Thread Persistence

Sessions are stored in `~/.codex/sessions/` and can be resumed:
- `Codex.startThread()` -- new thread
- `Codex.resumeThread(id)` -- resume persisted thread

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Flat item list | Yes (Responses API style) |
| Message phases | Yes (commentary vs final_answer) |
| Shell execution | Yes (shell, container.exec) |
| File editing | Yes (apply_patch) |
| MCP support | Yes (via Responses API MCP items) |
| Multi-agent | Yes (collab tools: spawn, send_input, wait, close) |
| Reasoning | Yes (with encrypted content) |
| Context compaction | Yes (encrypted compaction items) |
| Git snapshots | Yes (GhostSnapshot) |
| Sandbox isolation | Yes (container-based execution) |
| Streaming | Yes (JSONL event stream) |
| Thread persistence | Yes (session storage) |
