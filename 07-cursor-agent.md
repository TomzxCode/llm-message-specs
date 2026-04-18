# Cursor Agent Message Specification

**Product:** Cursor AI Code Editor (proprietary, closed-source)
**No Public API:** Cursor has no documented API, SDK, or open protocol specification.
**Source:** Reverse-engineered system prompts, official blog posts, and the Composer 2 arXiv paper (2603.24477).

---

## Architecture Overview

Cursor uses a ReAct-style agent loop:

```
System Prompt (with tool definitions)
  -> User Message (with context)
    -> Assistant Response (text + tool calls)
      -> Tool Results
        -> ... repeat ...
          -> Final Assistant Response
```

The underlying LLM API is provider-standard (OpenAI Chat Completions or Anthropic Messages), using native function calling/tool use.

---

## System Prompt Structure

System prompts are divided into tagged sections:

```
<communication> ... </communication>
<tool_calling> ... </tool_calling>
<maximize_parallel_tool_calls> ... </maximize_parallel_tool_calls>
<maximize_context_understanding> ... </maximize_context_understanding>
<making_code_changes> ... </making_code_changes>
<summarization> ... </summarization>
<memories> ... </memories>
<status_update_spec> ... </status_update_spec>
<summary_spec> ... </summary_spec>
<flow> ... </flow>
<code_style> ... </code_style>
<todo_spec> ... </todo_spec>
<markdown_spec> ... </markdown_spec>
<citing_code> ... </citing_code>
<user_info> ... </user_info>
<project_layout> ... </project_layout>
```

Key features:
- Identifies model: "You are powered by GPT-5" / "powered by Claude Sonnet 4"
- User query wrapped in `<user_query>` tags
- Override via `<most_important_user_query>` tag
- Auto-attached context: open files, cursor position, recent edits, linter errors

---

## Message Roles

Standard LLM roles, as Cursor delegates to provider APIs:

| Role | Description |
|------|-------------|
| `system` | System instructions with behavioral rules and tool definitions |
| `user` | Human messages with attached context |
| `assistant` | Model responses with text and tool calls |
| `tool` | Tool execution results |

---

## Tool Definitions

Tools are defined using standard JSON Schema format compatible with OpenAI/Anthropic APIs.

### Available Tools

| Tool Name | Purpose |
|-----------|---------|
| `codebase_search` | Semantic code search |
| `read_file` | Read file contents (200-250 line windows) |
| `run_terminal_cmd` | Execute shell commands (requires approval) |
| `list_dir` | List directory contents |
| `grep_search` | Regex search (ripgrep) |
| `edit_file` | Sketch-based file editing |
| `search_replace` | Search-and-replace in files |
| `file_search` | Fuzzy file path search |
| `delete_file` | Delete a file |
| `reapply` | Re-apply last edit with smarter model |
| `web_search` | Web search |
| `create_diagram` | Create Mermaid diagrams |
| `edit_notebook` | Edit Jupyter notebook cells |
| `update_memory` | Persistent memory management (v1.2+) |
| `fetch_pull_request` | PR/issue/commit info (v1.2+) |
| `todo_write` | Task list management (v1.2+) |

### Tool Call Format

Standard function-calling format:

```json
{
  "name": "codebase_search",
  "parameters": {
    "query": "How does authentication work?",
    "target_directories": [],
    "explanation": "Finding the auth flow"
  }
}
```

### Parallel Tool Calls

A `multi_tool_use.parallel` wrapper enables calling multiple tools simultaneously:

```json
{
  "name": "multi_tool_use.parallel",
  "parameters": {
    "tool_uses": [
      { "name": "read_file", "parameters": { "file_path": "src/auth.ts" } },
      { "name": "grep_search", "parameters": { "query": "authenticate" } }
    ]
  }
}
```

---

## File Editing: Sketch-Based Approach

The `edit_file` tool uses a unique sketch-based format where only changed lines are specified:

```
// ... existing code ...
FIRST_EDIT_START
new code here
FIRST_EDIT_END
// ... existing code ...
SECOND_EDIT_START
more new code
SECOND_EDIT_END
// ... existing code ...
```

A less intelligent model applies the edit. The `reapply` tool can escalate to a smarter model if needed.

---

## Context Compaction (Self-Summarization)

When context limits are reached:

1. Generation pauses at a fixed token-length trigger
2. A synthetic query asks the model to summarize
3. Model generates condensed context (~1,000 tokens from 100,000+)
4. Agent continues with condensed context including:
   - Summary
   - Conversation state (plan, remaining tasks, summarization count)

---

## Code Citation Format

Assistant responses cite code using:

````
```startLine:endLine:filepath
cited code here
```
````

---

## Message Flow

```
[System Message]
  - Model identification
  - Behavioral instructions (communication, tool calling, code changes)
  - Tool definitions (JSON Schema)
  - User context (open files, cursor position, linter errors)

[User Message]
  - Attached context (open files, recent edits, errors)
  - <user_query>Actual question</user_query>

[Assistant Message]
  - Status update text
  - Tool calls (function calling format)

[Tool Response]
  - Results from tool execution

[... assistant/tool exchange repeats ...]

[Final Assistant Message]
  - Summary of changes
  - Code citations with line ranges
```

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Multi-part content | Yes (via underlying provider API) |
| Images | Yes (via provider image support) |
| Tool use | Yes (standard function calling) |
| Parallel tool calls | Yes (multi_tool_use.parallel) |
| File editing | Yes (sketch-based with reapply fallback) |
| Shell execution | Yes (run_terminal_cmd, requires approval) |
| Web search | Yes (built-in tool) |
| Semantic code search | Yes (codebase_search) |
| Context compaction | Yes (self-summarization) |
| Memory | Yes (persistent memories, v1.2+) |
| Multi-provider | Yes (OpenAI, Anthropic, custom Composer models) |
| RL-trained agents | Yes (Composer 2, trained with RL) |
