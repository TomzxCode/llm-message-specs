# Google Gemini / Vertex AI Message Specification

**API Endpoint:** `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`
**Vertex AI Endpoint:** `POST https://{region}-aiplatform.googleapis.com/v1/projects/{project}/locations/{region}/publishers/google/models/{model}:generateContent`
**Documentation:** https://ai.google.dev/gemini-api/docs/text-generation

---

## Top-Level Request Structure

```json
{
  "contents": [/* Content[] */],
  "systemInstruction": { "parts": [/* Part[] */] },
  "tools": [/* Tool[] */],
  "toolConfig": { "functionCallingConfig": { "mode": "AUTO" | "ANY" | "NONE" } },
  "safetySettings": [{ "category": "...", "threshold": "..." }],
  "generationConfig": {
    "temperature": 1.0,
    "topP": 0.95,
    "topK": 40,
    "maxOutputTokens": 8192,
    "stopSequences": ["..."],
    "responseMimeType": "text/plain" | "application/json",
    "responseSchema": { /* OpenAPI Schema */ },
    "responseModalities": ["TEXT", "IMAGE", "AUDIO"],
    "thinkingConfig": {
      "includeThoughts": true,
      "thinkingBudget": 8192,
      "thinkingLevel": "LOW" | "MEDIUM" | "HIGH" | "MINIMAL"
    }
  }
}
```

---

## Message Format (Content)

A `Content` object represents a single message turn:

```json
{
  "role": "user" | "model",
  "parts": [/* Part[] */]
}
```

### Roles

| Role | Description |
|------|-------------|
| `user` | Human/user messages |
| `model` | Model responses |

Note: System instructions are passed via the top-level `systemInstruction` parameter, not as a message role.

---

## Part Types (Content Blocks)

Each `Part` is a discriminated union where only one data field may be set at a time.

### 1. Text Part

```json
{
  "text": "Hello, Gemini",
  "thought": false,
  "thoughtSignature": "<bytes>"
}
```

When `thought` is `true`, this part represents model reasoning/thinking.

### 2. Inline Data (Blob)

```json
{
  "inlineData": {
    "mimeType": "image/jpeg",
    "data": "<base64>"
  }
}
```

### 3. File Data (URI-based)

```json
{
  "fileData": {
    "mimeType": "application/pdf",
    "fileUri": "gs://bucket/file.pdf"
  }
}
```

### 4. Function Call (model output)

```json
{
  "functionCall": {
    "name": "get_weather",
    "args": {
      "location": "New York"
    }
  }
}
```

Streaming variant with partial arguments:

```json
{
  "functionCall": {
    "name": "get_weather",
    "partialArgs": [
      {
        "jsonPath": "$.location",
        "stringValue": "New York",
        "willContinue": false
      }
    ],
    "willContinue": false
  }
}
```

### 5. Function Response (user/tool result)

```json
{
  "functionResponse": {
    "name": "get_weather",
    "response": {
      "output": "Sunny, 72F"
    },
    "parts": [
      {
        "inlineData": { "mimeType": "image/png", "data": "<base64>" }
      }
    ]
  }
}
```

### 6. Executable Code (model output)

```json
{
  "executableCode": {
    "language": "PYTHON",
    "code": "print('Hello')"
  }
}
```

### 7. Code Execution Result

```json
{
  "codeExecutionResult": {
    "outcome": "OUTCOME_OK" | "OUTCOME_FAILED" | "OUTCOME_DEADLINE_EXCEEDED",
    "output": "Hello\n"
  }
}
```

### 8. Video Metadata (attach to inline/file data)

```json
{
  "videoMetadata": {
    "startOffset": { "seconds": 0 },
    "endOffset": { "seconds": 60 },
    "fps": 1.0
  }
}
```

---

## Tool Definition Format

### Function Declaration

```json
{
  "functionDeclarations": [
    {
      "name": "get_weather",
      "description": "Get the weather",
      "parameters": {
        "type": "OBJECT",
        "properties": {
          "location": { "type": "STRING" }
        },
        "required": ["location"]
      },
      "parametersJsonSchema": { /* alternative: JSON Schema format */ },
      "response": { /* OpenAPI Schema for response */ },
      "responseJsonSchema": { /* alternative: JSON Schema format */ }
    }
  ]
}
```

### Built-in Tool Types

```json
{
  "googleSearch": {
    "excludeDomains": ["example.com"]
  }
}
```

```json
{
  "codeExecution": {}
}
```

```json
{
  "urlContext": {}
}
```

```json
{
  "computerUse": {
    "environment": "ENVIRONMENT_BROWSER"
  }
}
```

```json
{
  "enterpriseWebSearch": {
    "excludeDomains": []
  }
}
```

```json
{
  "googleMaps": {
    "enableWidget": true
  }
}
```

### Tool Configuration

```json
{
  "toolConfig": {
    "functionCallingConfig": {
      "mode": "AUTO" | "ANY" | "NONE" | "VALIDATED",
      "allowedFunctionNames": ["get_weather"],
      "streamFunctionCallArguments": true
    }
  }
}
```

---

## Response Structure

```json
{
  "candidates": [
    {
      "index": 0,
      "content": {
        "role": "model",
        "parts": [/* Part[] */]
      },
      "finishReason": "STOP" | "MAX_TOKENS" | "SAFETY" | "RECITATION" | "OTHER" | "BLOCKLIST" | "PROHIBITED_CONTENT" | "SPII" | "MALFORMED_FUNCTION_CALL" | "MODEL_ARMOR",
      "finishMessage": "...",
      "safetyRatings": [
        {
          "category": "HARM_CATEGORY_HATE_SPEECH",
          "probability": "NEGLIGIBLE",
          "probabilityScore": 0.01,
          "severity": "HARM_SEVERITY_NEGLIGIBLE",
          "severityScore": 0.01,
          "blocked": false
        }
      ],
      "citationMetadata": {
        "citations": [
          {
            "startIndex": 0,
            "endIndex": 100,
            "uri": "https://...",
            "title": "...",
            "license": "...",
            "publicationDate": { "year": 2024, "month": 1, "day": 1 }
          }
        ]
      },
      "groundingMetadata": {
        "groundingChunks": [
          { "web": { "uri": "...", "title": "..." } }
        ],
        "groundingSupports": [
          {
            "groundingChunkIndices": [0],
            "segment": { "startIndex": 0, "endIndex": 50, "text": "..." }
          }
        ],
        "searchEntryPoint": { "renderedContent": "..." }
      },
      "logprobsResult": { ... },
      "avgLogprobs": -0.5
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 50,
    "candidatesTokenCount": 100,
    "totalTokenCount": 150,
    "thoughtsTokenCount": 20,
    "cachedContentTokenCount": 0
  },
  "modelVersion": "gemini-2.0-flash"
}
```

---

## Key Characteristics

| Feature | Support |
|---------|---------|
| Multi-part content | Yes (array of Parts) |
| Images | Yes (inline base64 Blob) |
| Video | Yes (inline or file URI, with metadata) |
| Audio | Yes (inline Blob) |
| Documents/PDFs | Yes (inline or file URI) |
| Tool use | Yes (FunctionCall / FunctionResponse) |
| Streaming function args | Yes (partialArgs with JSON paths) |
| Code execution | Yes (built-in tool: ExecutableCode / CodeExecutionResult) |
| Thinking/reasoning | Yes (thought flag + thinkingConfig) |
| Google Search | Yes (built-in grounding tool) |
| Computer use | Yes (built-in browser automation) |
| Safety ratings | Yes (per-category probability + severity) |
| Citations | Yes (with character-level indices) |
| Grounding | Yes (with search entry points) |
| Structured output | Yes (responseMimeType + responseSchema) |
| Multi-modal output | Yes (TEXT, IMAGE, AUDIO response modalities) |
| System instructions | Top-level `systemInstruction` parameter |
| Multi-turn | Alternating user/model Content objects |
| Streaming | Yes (SSE with incremental parts) |
