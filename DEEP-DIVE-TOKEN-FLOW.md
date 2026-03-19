# Deep Dive: Token Flow in OpenCode

A comprehensive technical analysis of how a user prompt flows through OpenCode's architecture, from input to final response.

## Table of Contents

1. [Introduction](#1-introduction)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Entry Points](#3-entry-points)
4. [Message Construction](#4-message-construction)
5. [Context Management](#5-context-management)
   - [5.5 Prompt Caching](#55-prompt-caching)
   - [5.6 Context Growth Pattern](#56-context-growth-pattern)
   - [5.7 Compaction in Detail](#57-compaction-in-detail)
   - [5.8 Tool Output Pruning in Detail](#58-tool-output-pruning-in-detail)
6. [Tool Resolution](#6-tool-resolution)
7. [Provider Integration](#7-provider-integration)
8. [LLM Stream Processing](#8-llm-stream-processing)
9. [Tool Execution](#9-tool-execution)
10. [Response & Events](#10-response--events)
11. [Complete Flow Example with Token Walkthrough](#11-complete-flow-example-with-token-walkthrough)
12. [Quick Reference](#12-quick-reference)

---

## 1. Introduction

This document traces the complete lifecycle of a request through OpenCode's architecture. It's written for advanced users who want to understand the internals—whether for contributing, debugging, or extending the system.

**Prerequisites**: Familiarity with TypeScript, async/await patterns, and basic AI/LLM concepts.

**How to use this document**: Read sequentially for a complete understanding, or jump to specific sections for reference. Each section includes file references and key code snippets.

---

## 2. High-Level Architecture

```mermaid
flowchart TD
    subgraph Input["User Input"]
        A[CLI / HTTP / TUI]
    end

    subgraph Session["Session Layer"]
        B[SessionPrompt.prompt]
        C[Message Construction]
        D[Context Check]
    end

    subgraph Tools["Tool Layer"]
        E[Tool Registry]
        F[MCP Tools]
    end

    subgraph Provider["Provider Layer"]
        G[Provider Abstraction]
        H[SDK Initialization]
    end

    subgraph LLM["LLM Processing"]
        I[Stream Setup]
        J[SessionProcessor]
        K[Event Emission]
    end

    subgraph Output["Response"]
        L[SSE Stream]
        M[CLI Output]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    K --> M

    J -->|Tool Call| E
```

**Key Files by Stage:**

| Stage     | Primary File                                                 | Responsibility             |
| --------- | ------------------------------------------------------------ | -------------------------- |
| Entry     | `src/index.ts`, `src/cli/cmd/run.ts`, `src/server/server.ts` | Input routing              |
| Session   | `src/session/prompt.ts`, `src/session/index.ts`              | Prompt orchestration       |
| Messages  | `src/session/message-v2.ts`                                  | Message types & conversion |
| Context   | `src/session/compaction.ts`                                  | Token management           |
| Tools     | `src/tool/registry.ts`, `src/tool/*.ts`                      | Tool discovery & execution |
| Providers | `src/provider/provider.ts`, `src/provider/transform.ts`      | Model abstraction          |
| Stream    | `src/session/llm.ts`, `src/session/processor.ts`             | Response handling          |
| Events    | `src/bus/bus-event.ts`                                       | Real-time updates          |

---

## 3. Entry Points

OpenCode accepts user input through three primary entry points. All paths converge at `SessionPrompt.prompt()`.

```mermaid
flowchart LR
    subgraph EntryPoints["Entry Points"]
        CLI[CLI: opencode run]
        HTTP[HTTP: POST /session/:id/message]
        TUI[TUI: Interactive]
    end

    subgraph Core["Core"]
        SessionPrompt[SessionPrompt.prompt]
    end

    CLI --> SessionPrompt
    HTTP --> SessionPrompt
    TUI --> SessionPrompt
```

### 3.1 CLI Entry Point

**File**: `packages/opencode/src/cli/cmd/run.ts`

The `opencode run` command provides headless execution:

```typescript
// packages/opencode/src/cli/cmd/run.ts
async function execute(sdk: OpencodeClient) {
  // 1. Subscribe to event stream (SSE)
  const events = await sdk.event.subscribe()

  // 2. Create or resume session
  const sessionID = await session(sdk)

  // 3. Build message parts (text + file attachments)
  const parts = [...files.map((f) => ({ type: "file", ...f })), { type: "text", text: message }]

  // 4. Send prompt to session
  await sdk.session.prompt({
    sessionID,
    agent,
    model,
    parts,
  })

  // 5. Process streaming events
  for await (const event of events.stream) {
    // Handle text, tool calls, errors, etc.
  }
}
```

### 3.2 HTTP Server Entry Point

**File**: `packages/opencode/src/server/routes/session.ts`

```typescript
// packages/opencode/src/server/routes/session.ts
.post("/:sessionID/message", async (c) => {
  const sessionID = c.req.valid("param").sessionID
  const body = c.req.valid("json")

  // Core prompt call
  const msg = await SessionPrompt.prompt({
    ...body,
    sessionID
  })

  // Stream response
  return stream(c, async (stream) => {
    stream.write(JSON.stringify(msg))
  })
})
```

### 3.3 Entry Flow Summary

All entry points ultimately call:

```typescript
// packages/opencode/src/session/prompt.ts
export async function prompt(input: {
  sessionID: SessionID
  parts: MessageV2.Part[]
  agent: string
  model?: { providerID: string; modelID: string }
  system?: string
}): Promise<MessageV2.User>
```

This creates the initial `User` message and triggers the processing loop.

---

## 4. Message Construction

Messages are the fundamental data structure flowing through OpenCode. All message types are defined using Zod schemas for runtime validation.

### 4.1 Message Types

**File**: `packages/opencode/src/session/message-v2.ts`

```mermaid
classDiagram
    class User {
        +role: "user"
        +id: MessageID
        +agent: string
        +model: ModelSelection
        +parts: Part[]
        +time: Timestamp
    }

    class Assistant {
        +role: "assistant"
        +id: MessageID
        +parentID: MessageID
        +modelID: string
        +providerID: string
        +tokens: TokenUsage
        +cost: number
        +parts: Part[]
    }

    class Part {
        +type: string
        +id: string
    }

    class TextPart {
        +type: "text"
        +text: string
    }

    class ToolPart {
        +type: "tool"
        +tool: string
        +state: ToolState
    }

    class ReasoningPart {
        +type: "reasoning"
        +text: string
    }

    User --> Part : contains
    Assistant --> Part : contains
    Part <|-- TextPart
    Part <|-- ToolPart
    Part <|-- ReasoningPart
```

### 4.2 User Message Schema

```typescript
// packages/opencode/src/session/message-v2.ts
export const User = Base.extend({
  role: z.literal("user"),
  time: z.object({ created: z.number() }),
  format: Format.optional(), // text or json_schema
  agent: z.string(), // Agent name (e.g., "opencode")
  model: z.object({
    providerID: ProviderID.zod, // e.g., "anthropic"
    modelID: ModelID.zod, // e.g., "claude-sonnet-4-20250514"
  }),
  system: z.string().optional(), // Custom system prompt override
  tools: z.record(z.string(), z.boolean()).optional(),
  variant: z.string().optional(), // Model variant (reasoning effort)
})
```

### 4.3 Assistant Message Schema

```typescript
// packages/opencode/src/session/message-v2.ts
export const Assistant = Base.extend({
  role: z.literal("assistant"),
  time: z.object({
    created: z.number(),
    completed: z.number().optional()
  }),
  error: z.discriminatedUnion("name", [...]).optional(),
  parentID: MessageID.zod,          // Links to user message
  modelID: ModelID.zod,
  providerID: ProviderID.zod,
  agent: z.string(),
  cost: z.number(),
  tokens: z.object({
    input: z.number(),
    output: z.number(),
    reasoning: z.number(),
    cache: z.object({
      read: z.number(),
      write: z.number()
    }),
  }),
  finish: z.string().optional(),    // "stop", "tool-calls", etc.
})
```

### 4.4 Part Types

Messages contain typed parts that represent different content:

```typescript
// packages/opencode/src/session/message-v2.ts
export const Part = z.discriminatedUnion("type", [
  TextPart, // { type: "text", text: string }
  ReasoningPart, // { type: "reasoning", text: string }
  ToolPart, // { type: "tool", tool: string, state: ToolState }
  FilePart, // { type: "file", url: string, mime: string }
  StepStartPart, // { type: "step-start" }
  StepFinishPart, // { type: "step-finish", tokens, cost }
  SnapshotPart, // { type: "snapshot", files: [...] }
  PatchPart, // { type: "patch", path: string, diff: string }
  CompactionPart, // { type: "compaction", summary: string }
  SubtaskPart, // { type: "subtask", ... }
  RetryPart, // { type: "retry", ... }
  AgentPart, // { type: "agent", ... }
])
```

### 4.5 Tool State Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: Tool call received
    Pending --> Running: Execution starts
    Running --> Completed: Success
    Running --> Error: Failure
    Completed --> Compacted: Pruned for tokens
    Error --> Compacted: Pruned for tokens
    Compacted --> [*]
    Completed --> [*]
    Error --> [*]
```

```typescript
// packages/opencode/src/session/message-v2.ts
export const ToolState = z.discriminatedUnion("status", [
  ToolStatePending, // { status: "pending", input: any }
  ToolStateRunning, // { status: "running", input: any, time: {...} }
  ToolStateCompleted, // { status: "completed", input: any, output: string, ... }
  ToolStateError, // { status: "error", input: any, error: string, ... }
])
```

### 4.6 Message Conversion for Models

Before sending to the LLM, internal messages are converted to AI SDK format:

```typescript
// packages/opencode/src/session/message-v2.ts
export function toModelMessages(
  input: WithParts[],
  model: Provider.Model,
  options?: { stripMedia?: boolean },
): ModelMessage[] {
  const result: UIMessage[] = []

  for (const msg of input) {
    if (msg.info.role === "user") {
      const userMessage: UIMessage = {
        id: msg.info.id,
        role: "user",
        parts: [],
      }

      for (const part of msg.parts) {
        switch (part.type) {
          case "text":
            userMessage.parts.push({ type: "text", text: part.text })
            break
          case "file":
            userMessage.parts.push({
              type: "file",
              url: part.url,
              mediaType: part.mime,
            })
            break
          // ... other part types
        }
      }
      result.push(userMessage)
    }

    if (msg.info.role === "assistant") {
      // Convert text, reasoning, and tool results
      const assistantMessage = convertAssistantMessage(msg)
      result.push(assistantMessage)
    }
  }

  return convertToModelMessages(result, { tools })
}
```

---

## 5. Context Management

OpenCode manages context window limits through automatic compaction and token-aware message handling.

### 5.1 Token Tracking

Every assistant message tracks token usage:

```typescript
// packages/opencode/src/session/index.ts
export const getUsage = fn(
  z.object({
    model: z.custom<Provider.Model>(),
    usage: z.custom<LanguageModelV2Usage>(),
    metadata: z.custom<ProviderMetadata>().optional(),
  }),
  (input) => {
    const tokens = {
      total,
      input: adjustedInputTokens,
      output: outputTokens,
      reasoning: reasoningTokens,
      cache: {
        write: cacheWriteInputTokens,
        read: cacheReadInputTokens,
      },
    }

    // Cost calculation
    const cost = new Decimal(0)
      .add(new Decimal(tokens.input).mul(costInfo?.input ?? 0).div(1_000_000))
      .add(new Decimal(tokens.output).mul(costInfo?.output ?? 0).div(1_000_000))
      .add(new Decimal(tokens.cache.read).mul(costInfo?.cache?.read ?? 0).div(1_000_000))
      // ... cache write, reasoning
      .toNumber()

    return { cost, tokens }
  },
)
```

### 5.2 Overflow Detection

**File**: `packages/opencode/src/session/compaction.ts`

```typescript
export async function isOverflow(input: { tokens: MessageV2.Assistant["tokens"]; model: Provider.Model }) {
  const config = await Config.get()
  if (config.compaction?.auto === false) return false

  const context = input.model.limit.context
  const count =
    input.tokens.total || input.tokens.input + input.tokens.output + input.tokens.cache.read + input.tokens.cache.write

  // Reserve tokens for response
  const reserved =
    config.compaction?.reserved ?? Math.min(COMPACTION_BUFFER, ProviderTransform.maxOutputTokens(input.model))

  const usable = input.model.limit.input
    ? input.model.limit.input - reserved
    : context - ProviderTransform.maxOutputTokens(input.model)

  return count >= usable
}
```

### 5.3 Compaction Flow

```mermaid
flowchart TD
    A[Check Token Usage] --> B{Overflow?}
    B -->|No| C[Continue Normal Processing]
    B -->|Yes| D[Create Compaction User Message]
    D --> E[Invoke Compaction Agent]
    E --> F[Summarize Conversation]
    F --> G[Store Summary as Assistant Message]
    G --> H[Prune Old Tool Outputs]
    H --> I[Continue with Compacted Context]
```

### 5.4 Tool Output Pruning

Old tool outputs are pruned to save tokens:

```typescript
// packages/opencode/src/session/compaction.ts
export async function prune(input: { sessionID: SessionID }) {
  // Go backwards through parts until 40,000 tokens worth of tool calls
  // Erase output of previous tool calls
  const TOOL_TOKEN_THRESHOLD = 40_000

  for (const part of toPrune) {
    if (part.state.status === "completed") {
      part.state.time.compacted = Date.now()
      await Session.updatePart(part)
    }
  }
}
```

### 5.5 Prompt Caching

OpenCode leverages prompt caching (Anthropic, OpenAI) to reduce costs and latency on repeated content.

**How Caching Works**:

```mermaid
flowchart LR
    subgraph Turn1["Turn 1"]
        A1[System Prompt]
        A2[Tool Definitions]
        A3[User Message]
        A1 --> Cache[Cache Write]
        A2 --> Cache
        A3 --> Cache
    end

    subgraph Turn2["Turn 2"]
        B1[System Prompt]
        B2[Tool Definitions]
        B3[Conversation History]
        B4[New User Message]
        B1 --> Hit[Cache Hit]
        B2 --> Hit
        B3 --> Hit
        B4 --> Miss[Cache Miss]
    end

    Turn1 --> Turn2
```

**Cache Token Types**:

| Token Type    | Description             | When It Occurs                        |
| ------------- | ----------------------- | ------------------------------------- |
| `cache.write` | Tokens written to cache | First time content is sent            |
| `cache.read`  | Tokens read from cache  | Subsequent requests with same content |

**Cache-Eligible Content**:

- System prompt (always cached)
- Tool definitions (always cached)
- Previous messages (when using conversation history)
- Large file contents (when attached)

**Example Cache Savings**:

```
Turn 1:
  Input: 6,858 tokens (no cache)
  Cache Write: 0 tokens
  Cost: $0.0137

Turn 2:
  Input: 7,215 tokens
  Cache Read: 6,850 tokens (95% of input)
  Cache Write: 0 tokens
  Effective new tokens: 365 tokens
  Cost: $0.0089 (vs $0.0144 without cache)

Savings: ~40% cost reduction
```

**Cache Invalidation**:

Caches are invalidated when:

- System prompt changes (different model, agent, or skills)
- Tool definitions change (new tools, updated schemas)
- Message content is modified (edits, compaction)

### 5.6 Context Growth Pattern

Context grows predictably across conversation turns.

**Growth Contributors** (ordered by typical impact):

| Source               | Token Impact | Growth Rate                |
| -------------------- | ------------ | -------------------------- |
| Tool Results         | High         | 100-5000+ tokens per call  |
| Conversation History | Medium       | 50-500 tokens per turn     |
| User Messages        | Low          | 10-100 tokens per message  |
| Assistant Text       | Low          | 50-200 tokens per response |
| System/Tools         | Fixed        | ~7,000 tokens (constant)   |

**Typical Growth Curve**:

```mermaid
xychart-beta
    title "Context Growth Over Conversation Turns"
    x-axis ["T1", "T2", "T3", "T4", "T5", "T6", "T7", "T8"]
    y-axis "Tokens" 0 --> 100000
    line [7000, 8500, 15000, 28000, 45000, 62000, 85000, 110000]
```

**Growth Mitigation Strategies**:

1. **Automatic Compaction**: Triggers at ~90% context capacity
2. **Tool Output Pruning**: Removes old tool results at 40K threshold
3. **Summary Messages**: Replaces detailed history with summaries
4. **Selective Tool Results**: Only includes relevant tool outputs

### 5.7 Compaction in Detail

When context exceeds the threshold, OpenCode automatically compacts the conversation.

**Compaction Threshold Calculation**:

```typescript
// Simplified calculation
const contextWindow = model.limit.context // e.g., 200,000
const maxOutput = model.limit.output // e.g., 16,384
const buffer = Math.min(40_000, maxOutput) // Reserve for response

const usableContext = contextWindow - buffer // 183,616
const currentTokens = tokens.input + tokens.output + tokens.cache.read

const isOverflow = currentTokens >= usableContext
```

**Compaction Process**:

```mermaid
sequenceDiagram
    participant Proc as Processor
    participant S as Session
    participant CA as Compaction Agent
    participant DB as Database

    Note over Proc: Context overflow detected
    Proc->>S: return "compact"
    S->>DB: Create compaction user message
    S->>CA: Invoke compaction agent
    CA->>CA: Analyze conversation
    CA->>CA: Generate summary
    CA->>DB: Store summary as assistant message
    S->>S: Prune old tool outputs
    S->>S: Mark old messages as compacted
    S->>S: Continue with compacted context
```

**Before/After Compaction Example**:

```
BEFORE COMPACTION (95,000 tokens):
┌─────────────────────────────────────────────────────────────────┐
│ System Prompt (2,500)                                           │
│ Tool Definitions (4,200)                                        │
│ User: "list files in src/" (12)                                 │
│ Assistant: text + tool call (150)                               │
│ Tool Result: file list (2,800)                                  │
│ Assistant: response (200)                                       │
│ User: "read src/index.ts" (15)                                  │
│ Assistant: text + tool call (180)                               │
│ Tool Result: file contents (4,500)                              │
│ Assistant: response (300)                                       │
│ User: "read src/config.ts" (15)                                 │
│ Assistant: text + tool call (180)                               │
│ Tool Result: file contents (3,200)                              │
│ ... (more turns with tool results)                              │
│ User: "add a new function" (25)                                 │
└─────────────────────────────────────────────────────────────────┘

AFTER COMPACTION (15,000 tokens):
┌─────────────────────────────────────────────────────────────────┐
│ System Prompt (2,500)                                           │
│ Tool Definitions (4,200)                                        │
│ Summary: "User explored src/ directory, read index.ts and       │
│ config.ts, asked about adding a new function..." (800)          │
│ User: "add a new function" (25)                                 │
└─────────────────────────────────────────────────────────────────┘

Token savings: 80,000 tokens (84% reduction)
```

**Compaction Message Structure**:

```json
{
  "id": "msg_compact_001",
  "role": "user",
  "parts": [
    {
      "type": "text",
      "text": "<compaction_request>\nThe context is getting long. Summarize the conversation so far...\n</compaction_request>"
    }
  ]
}
```

```json
{
  "id": "msg_summary_001",
  "role": "assistant",
  "summary": true,
  "parts": [
    {
      "type": "text",
      "text": "## Conversation Summary\n\n1. User listed files in src/ directory\n2. User read src/index.ts (exports main function)\n3. User read src/config.ts (configuration loading)\n4. User is now asking to add a new function...\n\nKey decisions made:\n- Using TypeScript\n- Following existing patterns"
    },
    {
      "type": "compaction",
      "summary": "Context compacted from 95,000 to 15,000 tokens"
    }
  ]
}
```

### 5.8 Tool Output Pruning in Detail

Tool outputs are the primary driver of context growth. Pruning removes old outputs while preserving the conversation structure.

**Pruning Trigger**:

```typescript
const TOOL_TOKEN_THRESHOLD = 40_000

// Check if tool outputs exceed threshold
const toolOutputTokens = calculateToolOutputTokens(messages)
if (toolOutputTokens > TOOL_TOKEN_THRESHOLD) {
  await prune({ sessionID })
}
```

**Pruning Process**:

```mermaid
flowchart TD
    A[Scan messages backwards] --> B{Tool output found?}
    B -->|Yes| C{Tokens > 40K?}
    C -->|Yes| D[Mark for pruning]
    D --> E[Clear output field]
    E --> F[Set compacted timestamp]
    F --> A
    C -->|No| G[Stop pruning]
    B -->|No| G
    G --> H[Update database]
```

**Before/After Pruning Example**:

```json
// BEFORE PRUNING
{
  "type": "tool",
  "tool": "read",
  "state": {
    "status": "completed",
    "input": { "filePath": "/src/old-file.ts" },
    "output": "<path>/src/old-file.ts</path>\n<type>file</type>\n<content>\n1: // old-file.ts\n2: export function oldFunction() {...}\n... (3000 lines)\n</content>",
    "time": { "start": 1703123400000, "end": 1703123401000 }
  }
}

// AFTER PRUNING
{
  "type": "tool",
  "tool": "read",
  "state": {
    "status": "completed",
    "input": { "filePath": "/src/old-file.ts" },
    "output": "",  // Cleared
    "time": {
      "start": 1703123400000,
      "end": 1703123401000,
      "compacted": 1703123456000  // Pruning timestamp
    }
  }
}
```

**Pruning vs Compaction**:

| Aspect    | Pruning                      | Compaction                     |
| --------- | ---------------------------- | ------------------------------ |
| Trigger   | Tool outputs > 40K tokens    | Total context > 90%            |
| Scope     | Only tool outputs            | Entire conversation            |
| Data Loss | Tool output content          | Detailed history               |
| Preserved | Tool name, input, timestamps | Summary of key points          |
| Frequency | Multiple times per session   | Once or twice per long session |

---

## 6. Tool Resolution

Tools are registered centrally and resolved before each LLM call.

### 6.1 Tool Registry

**File**: `packages/opencode/src/tool/registry.ts`

```mermaid
flowchart LR
    subgraph BuiltIn["Built-in Tools"]
        B1[BashTool]
        B2[ReadTool]
        B3[EditTool]
        B4[WriteTool]
        B5[GlobTool]
        B6[GrepTool]
        B7[TaskTool]
        B8[WebFetchTool]
        B9[TodoWriteTool]
        B10[SkillTool]
        B11[QuestionTool]
        B12[ApplyPatchTool]
    end

    subgraph MCP["MCP Tools"]
        M1[External MCP Servers]
    end

    subgraph Plugins["Plugin Tools"]
        P1[Custom Extensions]
    end

    BuiltIn --> Registry[Tool Registry]
    MCP --> Registry
    Plugins --> Registry
    Registry --> LLM[Tool Definitions for LLM]
```

```typescript
// packages/opencode/src/tool/registry.ts
export namespace ToolRegistry {
  async function all(): Promise<Tool.Info[]> {
    const custom = await Plugin.tools()
    return [
      InvalidTool,
      QuestionTool,
      BashTool,
      ReadTool,
      GlobTool,
      GrepTool,
      EditTool,
      WriteTool,
      TaskTool,
      WebFetchTool,
      TodoWriteTool,
      WebSearchTool,
      CodeSearchTool,
      SkillTool,
      ApplyPatchTool,
      ...custom,
    ]
  }
}
```

### 6.2 Tool Interface

**File**: `packages/opencode/src/tool/tool.ts`

```typescript
export interface Info<Parameters extends z.ZodType = z.ZodType, M extends Metadata = Metadata> {
  id: string
  init: (ctx?: InitContext) => Promise<{
    description: string
    parameters: Parameters
    execute(
      args: z.infer<Parameters>,
      ctx: Context,
    ): Promise<{
      title: string
      metadata: M
      output: string
      attachments?: Omit<MessageV2.FilePart, "id" | "sessionID" | "messageID">[]
    }>
    formatValidationError?(error: z.ZodError): string
  }>
}

export interface Context<M extends Metadata = Metadata> {
  sessionID: SessionID
  messageID: MessageID
  agent: string
  abort: AbortSignal
  callID?: string
  messages: MessageV2.WithParts[]
  metadata(input: { title?: string; metadata?: M }): void
  ask(input: Omit<PermissionNext.Request, "id" | "sessionID" | "tool">): Promise<void>
}
```

### 6.3 Tool Resolution for LLM

**File**: `packages/opencode/src/session/prompt.ts`

```typescript
export async function resolveTools(input: {
  agent: Agent.Info
  model: Provider.Model
  session: Session.Info
  processor: SessionProcessor.Info
  messages: MessageV2.WithParts[]
}) {
  const tools: Record<string, AITool> = {}

  // Register built-in tools
  for (const item of await ToolRegistry.tools(model, agent)) {
    tools[item.id] = tool({
      id: item.id,
      description: item.description,
      inputSchema: jsonSchema(schema),
      async execute(args, options) {
        const ctx = context(args, options)

        // Plugin hooks
        await Plugin.trigger("tool.execute.before", { tool: item.id, args })

        const result = await item.execute(args, ctx)

        await Plugin.trigger("tool.execute.after", {
          tool: item.id,
          args,
          result,
        })

        return result
      },
    })
  }

  // Register MCP tools
  for (const [key, item] of Object.entries(await MCP.tools())) {
    tools[key] = item
  }

  return tools
}
```

---

## 7. Provider Integration

OpenCode abstracts multiple AI providers behind a unified interface.

### 7.1 Provider Architecture

```mermaid
flowchart TD
    subgraph OpenCode["OpenCode Layer"]
        A[Provider.getLanguage]
        B[Provider.getProvider]
    end

    subgraph SDK["AI SDK Layer"]
        C[streamText]
        D[generateText]
    end

    subgraph Providers["Provider SDKs"]
        E[Anthropic]
        F[OpenAI]
        G[Google]
        H[Azure]
        I[Bedrock]
        J[OpenRouter]
        K[...20+ more]
    end

    A --> B
    A --> C
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
    C --> J
    C --> K
```

### 7.2 Provider Model Schema

**File**: `packages/opencode/src/provider/provider.ts`

```typescript
export const Model = z.object({
  id: ModelID.zod,              // e.g., "claude-sonnet-4-20250514"
  providerID: ProviderID.zod,   // e.g., "anthropic"
  api: z.object({
    id: z.string(),             // API model name
    url: z.string(),            // API endpoint
    npm: z.string(),            // SDK package
  }),
  capabilities: z.object({
    temperature: z.boolean(),
    reasoning: z.boolean(),
    attachment: z.boolean(),
    toolcall: z.boolean(),
    input: z.object({
      text: z.boolean(),
      audio: z.boolean(),
      image: z.boolean(),
      video: z.boolean(),
      pdf: z.boolean(),
    }),
    output: z.object({
      text: z.boolean(),
      audio: z.boolean(),
      image: z.boolean(),
      video: z.boolean(),
      pdf: z.boolean(),
    }),
    interleaved: z.union([
      z.boolean(),
      z.object({ field: z.enum([...]) })
    ]),
  }),
  cost: z.object({
    input: z.number(),
    output: z.number(),
    cache: z.object({
      read: z.number(),
      write: z.number(),
    }),
  }),
  limit: z.object({
    context: z.number(),        // Max context window
    input: z.number().optional(),
    output: z.number(),         // Max output tokens
  }),
})
```

### 7.3 Provider Initialization

```typescript
// packages/opencode/src/provider/provider.ts
const BUNDLED_PROVIDERS: Record<string, (options: any) => SDK> = {
  "@ai-sdk/amazon-bedrock": createAmazonBedrock,
  "@ai-sdk/anthropic": createAnthropic,
  "@ai-sdk/azure": createAzure,
  "@ai-sdk/google": createGoogleGenerativeAI,
  "@ai-sdk/openai": createOpenAI,
  "@ai-sdk/openai-compatible": createOpenAICompatible,
  "@openrouter/ai-sdk-provider": createOpenRouter,
  "@ai-sdk/google-vertex": createVertex,
  "@ai-sdk/cerebras": createCerebras,
  "@ai-sdk/cohere": createCohere,
  "@ai-sdk/deepinfra": createDeepInfra,
  "@ai-sdk/deepseek": createDeepSeek,
  "@ai-sdk/fireworks": createFireworks,
  "@ai-sdk/gateway": createGateway,
  "@ai-sdk/groq": createGroq,
  "@ai-sdk/mistral": createMistral,
  "@ai-sdk/perplexity": createPerplexity,
  "@ai-sdk/togetherai": createTogetherAI,
  "@ai-sdk/xai": createXAI,
}

const state = Instance.state(async () => {
  const config = await Config.get()
  const modelsDev = await ModelsDev.get() // Fetch from models.dev

  // Load providers from config, env, API keys
  for (const [id, provider] of Object.entries(database)) {
    const apiKey = provider.env.map((item) => env[item]).find(Boolean)

    if (apiKey) {
      mergeProvider(providerID, {
        source: "env",
        key: apiKey,
      })
    }
  }

  return { providers, models, sdk, modelLoaders }
})
```

### 7.4 Getting a Language Model

```typescript
// packages/opencode/src/provider/provider.ts
export async function getLanguage(model: Provider.Model): Promise<LanguageModelV2> {
  const s = await state()
  const key = `${model.providerID}/${model.id}`

  if (s.models.has(key)) return s.models.get(key)!

  const provider = s.providers[model.providerID]
  const sdk = await getSDK(model)

  const language = s.modelLoaders[model.providerID]
    ? await s.modelLoaders[model.providerID](sdk, model.api.id, provider.options)
    : sdk.languageModel(model.api.id)

  s.models.set(key, language)
  return language
}
```

---

## 8. LLM Stream Processing

The core loop that processes LLM responses and orchestrates tool execution.

### 8.1 Stream Setup

**File**: `packages/opencode/src/session/llm.ts`

```typescript
export namespace LLM {
  export type StreamInput = {
    user: MessageV2.User
    sessionID: string
    model: Provider.Model
    agent: Agent.Info
    abort: AbortSignal
    messages: ModelMessage[]
    tools: Record<string, Tool>
    system: string[]
  }

  export async function stream(input: StreamInput) {
    const [language, cfg, provider, auth] = await Promise.all([
      Provider.getLanguage(input.model),
      Config.get(),
      Provider.getProvider(input.model.providerID),
      Auth.get(input.model.providerID),
    ])

    // Build system prompt
    const system = [
      input.agent.prompt ?? SystemPrompt.provider(input.model),
      ...input.system,
      input.user.system,
    ].filter(Boolean)

    // Resolve tools
    const tools = await resolveTools(input)

    return streamText({
      temperature: params.temperature,
      topP: params.topP,
      providerOptions: ProviderTransform.providerOptions(input.model, params.options),
      activeTools: Object.keys(tools),
      tools,
      abortSignal: input.abort,
      messages: [
        ...system.map(x => ({ role: "system", content: x })),
        ...input.messages
      ],
      model: wrapLanguageModel({
        model: language,
        middleware: [...]
      }),
    })
  }
}
```

### 8.2 Session Processor

**File**: `packages/opencode/src/session/processor.ts`

```mermaid
stateDiagram-v2
    [*] --> StreamSetup
    StreamSetup --> ProcessStream

    state ProcessStream {
        [*] --> EventLoop
        EventLoop --> TextStart: text-start
        EventLoop --> TextDelta: text-delta
        EventLoop --> TextEnd: text-end
        EventLoop --> ReasoningStart: reasoning-start
        EventLoop --> ToolInputStart: tool-input-start
        EventLoop --> ToolCall: tool-call
        EventLoop --> FinishStep: finish-step

        TextStart --> EventLoop
        TextDelta --> EventLoop
        TextEnd --> EventLoop
        ReasoningStart --> EventLoop
        ToolInputStart --> EventLoop
        ToolCall --> ToolExecution
        ToolExecution --> EventLoop
        FinishStep --> [*]
    }

    ProcessStream --> Continue: more steps needed
    ProcessStream --> Stop: stop sequence
    ProcessStream --> Compact: context overflow

    Continue --> StreamSetup
    Stop --> [*]
    Compact --> CompactionHandler
    CompactionHandler --> StreamSetup
```

```typescript
// packages/opencode/src/session/processor.ts
export namespace SessionProcessor {
  export function create(input: {
    assistantMessage: MessageV2.Assistant
    sessionID: SessionID
    model: Provider.Model
    abort: AbortSignal
  }) {
    const toolcalls: Record<string, MessageV2.ToolPart> = {}

    return {
      async process(streamInput: LLM.StreamInput) {
        const stream = await LLM.stream(streamInput)

        for await (const value of stream.fullStream) {
          switch (value.type) {
            case "text-start":
              // Create text part, save to DB
              const textPart = await createTextPart()
              await Session.updatePart(textPart)
              break

            case "text-delta":
              // Update text part, emit delta event
              await appendTextDelta(value.delta)
              BusEvent.emit(MessageV2.Event.PartDelta, { ... })
              break

            case "text-end":
              // Finalize text part
              await finalizeTextPart()
              break

            case "reasoning-start":
            case "reasoning-delta":
            case "reasoning-end":
              // Handle thinking/reasoning blocks
              await processReasoning(value)
              break

            case "tool-input-start":
              // Create pending tool part
              const toolPart = await createToolPart(value)
              toolcalls[value.id] = toolPart
              break

            case "tool-call":
              // Execute tool
              const result = await executeTool(value)
              toolcalls[value.id].state = { status: "running", ... }
              break

            case "tool-result":
              // Tool completed successfully
              toolcalls[value.id].state = {
                status: "completed",
                output: result
              }
              break

            case "tool-error":
              // Tool failed
              toolcalls[value.id].state = {
                status: "error",
                error: value.error
              }
              break

            case "finish-step":
              // Calculate usage, create step-finish part
              const usage = getUsage(value.usage)
              await createStepFinishPart(usage)
              break
          }
        }

        // Determine next action
        if (hasPendingToolCalls(toolcalls)) {
          return "continue"  // Another step needed
        }
        if (await isOverflow(usage)) {
          return "compact"   // Context overflow
        }
        return "stop"        // Done
      }
    }
  }
}
```

### 8.3 Stream Event Types

| Event              | Description           | Data                    |
| ------------------ | --------------------- | ----------------------- |
| `text-start`       | Text block begins     | `id`                    |
| `text-delta`       | Text increment        | `id`, `delta`           |
| `text-end`         | Text block ends       | `id`                    |
| `reasoning-start`  | Thinking block begins | `id`                    |
| `reasoning-delta`  | Thinking increment    | `id`, `delta`           |
| `reasoning-end`    | Thinking block ends   | `id`                    |
| `tool-input-start` | Tool call begins      | `id`, `tool`            |
| `tool-call`        | Tool ready to execute | `id`, `tool`, `args`    |
| `tool-result`      | Tool success          | `id`, `output`          |
| `tool-error`       | Tool failure          | `id`, `error`           |
| `finish-step`      | Step complete         | `usage`, `finishReason` |

---

## 9. Tool Execution

### 9.1 Tool Execution Flow

```mermaid
sequenceDiagram
    participant LLM
    participant Processor as SessionProcessor
    participant Registry as ToolRegistry
    participant Tool
    participant Permission
    participant DB as Database

    LLM->>Processor: tool-call event
    Processor->>Registry: resolveTool(toolName)
    Registry-->>Processor: Tool.Info
    Processor->>Tool: validate(args)
    alt Invalid Args
        Tool-->>Processor: ValidationError
    else Valid Args
        Processor->>Permission: check(tool, args)
        alt Denied
            Permission-->>Processor: Deny
        else Ask User
            Permission->>User: PermissionPrompt
            User-->>Permission: Allow/Deny
        end
        alt Allowed
            Processor->>Tool: execute(args, context)
            Tool-->>Processor: { title, output, metadata }
            Processor->>DB: updatePart(completed)
            Processor->>LLM: Tool result in next step
        else Denied
            Processor->>DB: updatePart(error)
        end
    end
```

### 9.2 Tool Context

Each tool execution receives a context with session info and utilities:

```typescript
// packages/opencode/src/tool/tool.ts
export interface Context<M extends Metadata = Metadata> {
  sessionID: SessionID
  messageID: MessageID
  agent: string
  abort: AbortSignal
  callID?: string
  messages: MessageV2.WithParts[]

  // Update tool metadata/title
  metadata(input: { title?: string; metadata?: M }): void

  // Request permission from user
  ask(input: Omit<PermissionNext.Request, "id" | "sessionID" | "tool">): Promise<void>
}
```

### 9.3 Example: BashTool

**File**: `packages/opencode/src/tool/bash.ts`

```typescript
export const BashTool = {
  id: "bash",
  async init(ctx?: InitContext) {
    return {
      description: "Execute a shell command",
      parameters: z.object({
        command: z.string(),
        description: z.string(),
        timeout: z.number().optional(),
        workdir: z.string().optional(),
      }),

      async execute(args, ctx: Context<BashMetadata>) {
        // Check permission
        await ctx.ask({
          permission: "bash",
          pattern: args.command,
        })

        // Execute command
        const result = await execAsync(args.command, {
          cwd: args.workdir,
          timeout: args.timeout,
          signal: ctx.abort,
        })

        ctx.metadata({
          title: args.description,
          metadata: {
            command: args.command,
            exitCode: result.exitCode,
          },
        })

        return {
          title: args.description,
          output: result.stdout + result.stderr,
          metadata: { exitCode: result.exitCode },
        }
      },
    }
  },
}
```

### 9.4 Permission System

**File**: `packages/opencode/src/permission/index.ts`

```typescript
export namespace PermissionNext {
  export type Action = "allow" | "deny" | "ask"

  export type Request = {
    id: string
    sessionID: SessionID
    tool: string
    permission: string
    pattern: string
    message?: string
  }

  export async function evaluate(permission: string, pattern: string, rules: Ruleset): Promise<Action> {
    for (const rule of rules.rules) {
      if (matches(permission, pattern, rule)) {
        return rule.action
      }
    }
    return "ask" // Default: ask user
  }
}
```

---

## 10. Response & Events

### 10.1 Event Bus Architecture

```mermaid
flowchart LR
    subgraph Producers["Event Producers"]
        A[Session]
        B[Processor]
        C[Tools]
        D[Permissions]
    end

    subgraph Bus["Event Bus"]
        E[BusEvent.emit]
        F[BusEvent.subscribe]
    end

    subgraph Consumers["Event Consumers"]
        G[SSE Stream]
        H[CLI Output]
        I[TUI]
        J[Plugins]
    end

    A --> E
    B --> E
    C --> E
    D --> E

    F --> G
    F --> H
    F --> I
    F --> J
```

### 10.2 Event Types

**File**: `packages/opencode/src/bus/bus-event.ts`

```typescript
export namespace BusEvent {
  export function define<Type extends string, Properties extends ZodType>(type: Type, properties: Properties) {
    return { type, properties }
  }
}
```

Key events defined across modules:

| Module     | Event                  | Description               |
| ---------- | ---------------------- | ------------------------- |
| Session    | `session.created`      | New session created       |
| Session    | `session.updated`      | Session metadata changed  |
| Session    | `session.error`        | Session error occurred    |
| Message    | `message.updated`      | Message content changed   |
| Message    | `message.part.updated` | Part status changed       |
| Message    | `message.part.delta`   | Streaming text delta      |
| Permission | `permission.asked`     | User permission requested |
| Permission | `permission.replied`   | User responded            |
| Tool       | `tool.execute.before`  | Tool execution starting   |
| Tool       | `tool.execute.after`   | Tool execution finished   |

### 10.3 SSE Event Streaming

**File**: `packages/opencode/src/server/server.ts`

```typescript
.get("/event", async (c) => {
  return streamSSE(c, async (stream) => {
    // Initial connection event
    await stream.writeSSE({
      data: JSON.stringify({
        type: "server.connected",
        properties: {}
      })
    })

    // Subscribe to all events
    const unsub = Bus.subscribeAll(async (event) => {
      await stream.writeSSE({
        data: JSON.stringify(event)
      })
    })

    // Heartbeat every 10 seconds
    const heartbeat = setInterval(() => {
      stream.writeSSE({
        data: JSON.stringify({ type: "server.heartbeat" })
      })
    }, 10_000)

    // Cleanup on disconnect
    c.req.raw.signal.addEventListener("abort", () => {
      clearInterval(heartbeat)
      unsub()
    })
  })
})
```

---

## 11. Complete Flow Example with Token Walkthrough

This section traces a realistic conversation through OpenCode's architecture, showing both the data flow and token state at each step.

**Scenario**: User asks to read a TypeScript file, model calls read tool, returns result.

**Model**: `anthropic/claude-sonnet-4-20250514` (200K context window)

---

### 11.1 Complete Flow Overview

The following diagram shows the complete request lifecycle from user input to final response:

```mermaid
sequenceDiagram
    participant U as User
    participant CLI as CLI (run.ts)
    participant SP as SessionPrompt
    participant S as Session
    participant M as MessageV2
    participant TR as ToolRegistry
    participant P as Provider
    participant LLM as LLM.stream
    participant Proc as Processor
    participant RT as ReadTool
    participant DB as Database
    participant E as EventBus

    U->>CLI: "read foo.ts"
    CLI->>SP: prompt({ parts: [text], sessionID })
    SP->>M: create User message
    M->>DB: store message
    SP->>S: loop()

    Note over S: Load messages from DB
    S->>M: stream(sessionID)

    Note over S: Check context overflow
    S->>S: isOverflow()

    Note over S: Resolve tools
    S->>TR: tools(model, agent)
    TR-->>S: [BashTool, ReadTool, ...]

    Note over S: Build system prompt
    S->>P: getProvider(providerID)
    S->>P: getLanguage(model)

    Note over S: Start LLM stream
    S->>LLM: stream({ messages, tools, system })
    LLM->>P: streamText()

    loop Stream Events
        P-->>LLM: text-delta "I'll read"
        LLM-->>Proc: text-delta
        Proc->>DB: updatePart()
        Proc->>E: emit PartDelta

        P-->>LLM: tool-call { tool: "read", args: { path: "foo.ts" } }
        LLM-->>Proc: tool-call
        Proc->>DB: createPart({ tool: "read", state: "pending" })
        Proc->>TR: resolve("read")
        Proc->>RT: execute({ path: "foo.ts" }, context)
        RT->>DB: updatePart({ state: "running" })
        RT->>RT: readFile("foo.ts")
        RT-->>Proc: { title, output: "file contents..." }
        Proc->>DB: updatePart({ state: "completed" })
        Proc->>E: emit PartUpdated
    end

    P-->>LLM: finish-step
    LLM-->>Proc: finish-step
    Proc->>DB: createPart({ type: "step-finish", tokens, cost })

    Note over Proc: Has tool results, need another step
    Proc-->>S: return "continue"

    Note over S: Second LLM call with tool results
    S->>LLM: stream({ messages + tool_results })

    P-->>LLM: text-delta "The file contains..."
    LLM-->>Proc: text-delta
    Proc->>E: emit PartDelta

    P-->>LLM: finish-step
    LLM-->>Proc: finish-step
    Proc-->>S: return "stop"

    S->>E: emit message.updated
    E-->>CLI: SSE event
    CLI-->>U: Display response
```

---

### 11.2 Step 1: User Input Received

**User types**: `read foo.ts`

**Sequence Diagram**:

```mermaid
sequenceDiagram
    participant U as User
    participant CLI as CLI
    participant SP as SessionPrompt
    participant DB as Database

    U->>CLI: "read foo.ts"
    CLI->>SP: prompt({ parts: [text], sessionID })
    SP->>DB: store User message
    SP->>SP: loop()
```

**User Message Created** (stored in database):

```json
{
  "id": "msg_user_001",
  "role": "user",
  "time": { "created": 1703123456000 },
  "agent": "opencode",
  "model": {
    "providerID": "anthropic",
    "modelID": "claude-sonnet-4-20250514"
  },
  "parts": [
    {
      "id": "part_001",
      "type": "text",
      "text": "read foo.ts"
    }
  ]
}
```

**Token Count**: User message = ~8 tokens

---

### 11.3 Step 2: Building LLM Request

**Sequence Diagram**:

```mermaid
sequenceDiagram
    participant S as Session
    participant TR as ToolRegistry
    participant P as Provider
    participant Sys as SystemPrompt

    S->>S: Load messages from DB
    S->>S: Check context overflow (isOverflow)
    S->>TR: tools(model, agent)
    TR-->>S: [BashTool, ReadTool, GlobTool, ...]
    S->>Sys: provider(model)
    Sys-->>S: System prompt for Claude
    S->>P: getLanguage(model)
    P-->>S: LanguageModel instance
```

**Messages Sent to Anthropic API**:

```json
[
  {
    "role": "system",
    "content": "You are OpenCode, the best coding agent on the planet.\n\nYou are an interactive CLI tool that helps users with software engineering tasks. Use the instructions below and the tools available to you to assist the user.\n\nIMPORTANT: You must NEVER generate or guess URLs for the user unless you are confident that the URLs are for helping the user with programming...\n\n# Tone and style\n- Only use emojis if the user explicitly requests it. Avoid using emojis in all communication unless asked.\n- Your output will be displayed on a command line interface. Your responses should be short and concise...\n\n# Task Management\nYou have access to the TodoWrite tools to help you manage and plan tasks...\n\n# Tool usage policy\n- When doing file search, prefer to use the Task tool in order to reduce context usage...\n\n[... continues for ~2500 tokens ...]"
  },
  {
    "role": "user",
    "content": [
      {
        "type": "text",
        "text": "read foo.ts"
      }
    ]
  }
]
```

**Tools Sent to API** (simplified for brevity):

```json
[
  {
    "name": "bash",
    "description": "Execute a given bash command in a persistent shell session with optional timeout, ensuring proper handling and security measures...",
    "input_schema": {
      "type": "object",
      "properties": {
        "command": { "type": "string", "description": "The command to execute" },
        "description": { "type": "string", "description": "Clear, concise description of what this command does" },
        "timeout": { "type": "number", "description": "Optional timeout in milliseconds" },
        "workdir": { "type": "string", "description": "The working directory to run the command in" }
      },
      "required": ["command", "description"]
    }
  },
  {
    "name": "read",
    "description": "Read a file or directory from the local filesystem. If the path does not exist, an error is returned.\n\nUsage:\n- The filePath parameter should be an absolute path.\n- By default, this tool returns up to 2000 lines from the start of the file...",
    "input_schema": {
      "type": "object",
      "properties": {
        "filePath": { "type": "string", "description": "The absolute path to the file or directory to read" },
        "offset": { "type": "number", "description": "The line number to start reading from (1-indexed)" },
        "limit": { "type": "number", "description": "The maximum number of lines to read (defaults to 2000)" }
      },
      "required": ["filePath"]
    }
  },
  {
    "name": "glob",
    "description": "Fast file pattern matching tool that works with any codebase size...",
    "input_schema": { "type": "object", "properties": { ... } }
  },
  {
    "name": "grep",
    "description": "Fast content search tool that works with any codebase size...",
    "input_schema": { "type": "object", "properties": { ... } }
  },
  {
    "name": "edit",
    "description": "Performs exact string replacements in files...",
    "input_schema": { "type": "object", "properties": { ... } }
  },
  {
    "name": "write",
    "description": "Writes a file to the local filesystem...",
    "input_schema": { "type": "object", "properties": { ... } }
  }
]
```

**Token Breakdown for Step 1 Request**:

| Component        | Tokens     | Notes                                  |
| ---------------- | ---------- | -------------------------------------- |
| System Prompt    | ~2,500     | Agent personality, tone, tool policies |
| Environment Info | ~150       | Working directory, platform, date      |
| Tool Definitions | ~4,200     | 15 built-in tools with schemas         |
| User Message     | 8          | "read foo.ts"                          |
| **Total Input**  | **~6,858** | First request, no cache                |

**Context State**:

```
┌─────────────────────────────────────────────────────────────────┐
│ Context Window: 200,000 tokens                                  │
├─────────────────────────────────────────────────────────────────┤
│ ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│ Used: 6,858 tokens (3.4%)                                       │
│ Remaining: 193,142 tokens                                       │
│ Cache: None (first request)                                     │
└─────────────────────────────────────────────────────────────────┘
```

---

### 11.4 Step 3: LLM Response (Tool Call)

**Sequence Diagram**:

```mermaid
sequenceDiagram
    participant LLM as LLM.stream
    participant Proc as Processor
    participant DB as Database
    participant E as EventBus

    LLM->>Proc: text-start
    LLM->>Proc: text-delta "I'll read the file"
    LLM->>Proc: text-end
    LLM->>Proc: tool-input-start { tool: "read" }
    LLM->>Proc: tool-call { filePath: "/path/foo.ts" }
    LLM->>Proc: finish-step { usage }

    Proc->>DB: createPart(text)
    Proc->>DB: createPart(tool, state: pending)
    Proc->>E: emit PartDelta events
```

**Stream Events Received** (in order):

```json
// Event 1: text-start
{ "type": "text-start", "id": "text_001" }

// Event 2: text-delta
{ "type": "text-delta", "id": "text_001", "text": "I'll read" }

// Event 3: text-delta
{ "type": "text-delta", "id": "text_001", "text": " the file for you." }

// Event 4: text-end
{ "type": "text-end", "id": "text_001" }

// Event 5: tool-input-start
{ "type": "tool-input-start", "id": "tool_001", "toolName": "read" }

// Event 6: tool-call
{
  "type": "tool-call",
  "toolCallId": "tool_001",
  "toolName": "read",
  "input": {
    "filePath": "/Users/hisec/code/opencode/foo.ts"
  }
}

// Event 7: finish-step
{
  "type": "finish-step",
  "usage": {
    "inputTokens": 6858,
    "outputTokens": 67,
    "reasoningTokens": 0,
    "cachedInputTokens": 0
  },
  "finishReason": "tool-calls"
}
```

**Assistant Message Stored**:

```json
{
  "id": "msg_asst_001",
  "role": "assistant",
  "parentID": "msg_user_001",
  "modelID": "claude-sonnet-4-20250514",
  "providerID": "anthropic",
  "agent": "opencode",
  "path": {
    "cwd": "/Users/hisec/code/opencode",
    "root": "/Users/hisec/code/opencode"
  },
  "cost": 0.0137,
  "tokens": {
    "total": 6925,
    "input": 6858,
    "output": 67,
    "reasoning": 0,
    "cache": {
      "read": 0,
      "write": 0
    }
  },
  "finish": "tool-calls",
  "parts": [
    {
      "id": "part_002",
      "type": "text",
      "text": "I'll read the file for you."
    },
    {
      "id": "part_003",
      "type": "tool",
      "callID": "tool_001",
      "tool": "read",
      "state": {
        "status": "pending",
        "input": {
          "filePath": "/Users/hisec/code/opencode/foo.ts"
        },
        "raw": "{\"filePath\":\"/Users/hisec/code/opencode/foo.ts\"}"
      }
    },
    {
      "id": "part_004",
      "type": "step-finish",
      "tokens": {
        "input": 6858,
        "output": 67
      },
      "cost": 0.0137
    }
  ]
}
```

**Token State After First LLM Call**:

| Metric            | Value                         |
| ----------------- | ----------------------------- |
| Context Used      | 6,925 tokens                  |
| Context Remaining | 193,075 tokens                |
| Cache Written     | 0 (first request, no caching) |
| Total Cost        | $0.0137                       |

---

### 11.5 Step 4: Tool Execution

**Sequence Diagram**:

```mermaid
sequenceDiagram
    participant Proc as Processor
    participant TR as ToolRegistry
    participant RT as ReadTool
    participant FS as Filesystem
    participant DB as Database

    Proc->>TR: resolve("read")
    TR-->>Proc: ReadTool.Info
    Proc->>RT: execute({ filePath }, context)
    RT->>RT: Check permission (ctx.ask)
    RT->>FS: readFile("/Users/hisec/code/opencode/foo.ts")
    FS-->>RT: file contents
    RT->>DB: updatePart(state: running)
    RT-->>Proc: { title, output, metadata }
    Proc->>DB: updatePart(state: completed)
```

**Tool Context Created**:

```typescript
{
  sessionID: "sess_abc123",
  messageID: "msg_asst_001",
  agent: "opencode",
  abort: AbortSignal { aborted: false },
  messages: [UserMessage, AssistantMessage],
  // Permission check function
  ask: async (request) => {
    // Checks permission rules, may prompt user
  },
  // Metadata update function
  metadata: (info) => {
    // Updates tool part metadata in real-time
  }
}
```

**ReadTool.execute Called With**:

```json
{
  "filePath": "/Users/hisec/code/opencode/foo.ts"
}
```

**File Content (foo.ts)**:

```typescript
// foo.ts
export function greet(name: string): string {
  return `Hello, ${name}!`
}

export function farewell(name: string): string {
  return `Goodbye, ${name}!`
}

export const VERSION = "1.0.0"

export interface Config {
  name: string
  version: string
  debug: boolean
}

export function loadConfig(path: string): Config {
  return {
    name: "opencode",
    version: VERSION,
    debug: process.env.DEBUG === "true",
  }
}
```

**Tool Output (ReadTool return value)**:

```json
{
  "title": "foo.ts",
  "output": "<path>/Users/hisec/code/opencode/foo.ts</path>\n<type>file</type>\n<content>\n1: // foo.ts\n2: export function greet(name: string): string {\n3:   return `Hello, ${name}!`;\n4: }\n5: \n6: export function farewell(name: string): string {\n7:   return `Goodbye, ${name}!`;\n8: }\n9: \n10: export const VERSION = \"1.0.0\";\n11: \n12: export interface Config {\n13:   name: string;\n14:   version: string;\n15:   debug: boolean;\n16: }\n17: \n18: export function loadConfig(path: string): Config {\n19:   return {\n20:     name: \"opencode\",\n21:     version: VERSION,\n22:     debug: process.env.DEBUG === \"true\"\n23:   };\n24: }\n\n(End of file - total 24 lines)\n</content>",
  "metadata": {
    "preview": "// foo.ts\nexport function greet(name: string): string {\n  return `Hello, ${name}!`;\n}\n...",
    "truncated": false,
    "loaded": []
  }
}
```

**Tool Part Updated (state: completed)**:

```json
{
  "id": "part_003",
  "type": "tool",
  "callID": "tool_001",
  "tool": "read",
  "state": {
    "status": "completed",
    "input": {
      "filePath": "/Users/hisec/code/opencode/foo.ts"
    },
    "output": "<path>/Users/hisec/code/opencode/foo.ts</path>\n<type>file</type>\n<content>\n1: // foo.ts\n...",
    "title": "foo.ts",
    "metadata": {
      "preview": "// foo.ts\nexport function greet...",
      "truncated": false,
      "loaded": []
    },
    "time": {
      "start": 1703123457000,
      "end": 1703123457150
    }
  }
}
```

---

### 11.6 Step 5: Second LLM Request (With Tool Result)

**Sequence Diagram**:

```mermaid
sequenceDiagram
    participant S as Session
    participant M as MessageV2
    participant LLM as LLM.stream
    participant P as Provider

    Note over S: Processor returned "continue"
    S->>M: toModelMessages(messages)
    M-->>S: ModelMessage[] with tool result
    S->>LLM: stream({ messages + tool_result })
    LLM->>P: streamText (with cache)
```

**Messages Sent to Anthropic API**:

```json
[
  {
    "role": "system",
    "content": "You are OpenCode, the best coding agent on the planet..."
  },
  {
    "role": "user",
    "content": [
      {
        "type": "text",
        "text": "read foo.ts"
      }
    ]
  },
  {
    "role": "assistant",
    "content": [
      {
        "type": "text",
        "text": "I'll read the file for you."
      },
      {
        "type": "tool_use",
        "id": "tool_001",
        "name": "read",
        "input": {
          "filePath": "/Users/hisec/code/opencode/foo.ts"
        }
      }
    ]
  },
  {
    "role": "user",
    "content": [
      {
        "type": "tool_result",
        "tool_use_id": "tool_001",
        "content": "<path>/Users/hisec/code/opencode/foo.ts</path>\n<type>file</type>\n<content>\n1: // foo.ts\n2: export function greet(name: string): string {\n3:   return `Hello, ${name}!`;\n...\n\n(End of file - total 24 lines)\n</content>"
      }
    ]
  }
]
```

**Token Breakdown for Step 2 Request**:

| Component        | Tokens     | Notes                                 |
| ---------------- | ---------- | ------------------------------------- |
| System Prompt    | ~2,500     | **Cached** (cache read)               |
| Environment Info | ~150       | **Cached**                            |
| Tool Definitions | ~4,200     | **Cached**                            |
| User Message     | 8          | "read foo.ts"                         |
| Assistant Text   | 12         | "I'll read the file for you."         |
| Tool Call        | 25         | read(filePath)                        |
| Tool Result      | 320        | File contents (24 lines)              |
| **Total Input**  | **~7,215** |                                       |
| **Cache Read**   | **~6,850** | System + Tools + Messages from turn 1 |
| **Cache Write**  | **0**      | All cached                            |

**Context State**:

```
┌─────────────────────────────────────────────────────────────────┐
│ Context Window: 200,000 tokens                                  │
├─────────────────────────────────────────────────────────────────┤
│ █████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│ Used: 7,215 tokens (3.6%)                                       │
│ Remaining: 192,785 tokens                                       │
│ Cache Hit: 6,850 tokens (95% of input)                          │
│ Cache Savings: ~$0.01                                           │
└─────────────────────────────────────────────────────────────────┘
```

---

### 11.7 Step 6: Final Response

**Stream Events**:

```json
// Event 1: text-start
{ "type": "text-start", "id": "text_002" }

// Event 2-5: text-delta (streaming)
{ "type": "text-delta", "id": "text_002", "text": "The file `foo.ts` " }
{ "type": "text-delta", "id": "text_002", "text": "contains:\n\n" }
{ "type": "text-delta", "id": "text_002", "text": "- `greet(name)`: " }
{ "type": "text-delta", "id": "text_002", "text": "Returns a greeting\n" }
{ "type": "text-delta", "id": "text_002", "text": "- `farewell(name)`: " }
{ "type": "text-delta", "id": "text_002", "text": "Returns a farewell\n" }
{ "type": "text-delta", "id": "text_002", "text": "- `VERSION`: " }
{ "type": "text-delta", "id": "text_002", "text": "Version constant\n" }
{ "type": "text-delta", "id": "text_002", "text": "- `Config`: " }
{ "type": "text-delta", "id": "text_002", "text": "Configuration interface\n" }
{ "type": "text-delta", "id": "text_002", "text": "- `loadConfig(path)`: " }
{ "type": "text-delta", "id": "text_002", "text": "Loads configuration" }

// Event 6: text-end
{ "type": "text-end", "id": "text_002" }

// Event 7: finish-step
{
  "type": "finish-step",
  "usage": {
    "inputTokens": 7215,
    "outputTokens": 89,
    "reasoningTokens": 0,
    "cachedInputTokens": 6850
  },
  "finishReason": "stop"
}
```

**Final Assistant Message**:

```json
{
  "id": "msg_asst_002",
  "role": "assistant",
  "parentID": "msg_user_001",
  "modelID": "claude-sonnet-4-20250514",
  "providerID": "anthropic",
  "agent": "opencode",
  "cost": 0.0089,
  "tokens": {
    "total": 7304,
    "input": 7215,
    "output": 89,
    "reasoning": 0,
    "cache": {
      "read": 6850,
      "write": 0
    }
  },
  "finish": "stop",
  "parts": [
    {
      "id": "part_005",
      "type": "text",
      "text": "The file `foo.ts` contains:\n\n- `greet(name)`: Returns a greeting\n- `farewell(name)`: Returns a farewell\n- `VERSION`: Version constant\n- `Config`: Configuration interface\n- `loadConfig(path)`: Loads configuration"
    },
    {
      "id": "part_006",
      "type": "step-finish",
      "tokens": {
        "input": 7215,
        "output": 89
      },
      "cost": 0.0089
    }
  ]
}
```

---

### 11.8 Token Summary

**Context Growth Over Steps**:

```mermaid
xychart-beta
    title "Token Usage by Step"
    x-axis ["Turn 1\nInput", "Turn 1\nOutput", "Turn 2\nInput", "Turn 2\nOutput"]
    y-axis "Tokens" 0 --> 8000
    bar [6858, 67, 7215, 89]
```

**Per-Request Summary**:

| Step                 | Input Tokens | Output Tokens | Cache Read | Cache Write | Cost        |
| -------------------- | ------------ | ------------- | ---------- | ----------- | ----------- |
| Turn 1: User message | 6,858        | 67            | 0          | 0           | $0.0137     |
| Turn 2: Tool result  | 7,215        | 89            | 6,850      | 0           | $0.0089     |
| **Total**            | **14,073**   | **156**       | **6,850**  | **0**       | **$0.0226** |

**Cache Efficiency**:

- Turn 2 reused 6,850 cached tokens (95% of input)
- Cache saved ~$0.01 compared to re-sending

**Context State After Conversation**:

```
┌─────────────────────────────────────────────────────────────────┐
│ Context Window: 200,000 tokens                                  │
├─────────────────────────────────────────────────────────────────┤
│ █████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│                                                                 │
│ Messages in Context:                                            │
│ ├─ System Prompt (2,500 tokens)                                 │
│ ├─ Tool Definitions (4,200 tokens)                              │
│ ├─ User: "read foo.ts" (8 tokens)                               │
│ ├─ Assistant: text + tool call (79 tokens)                      │
│ ├─ Tool Result: file contents (320 tokens)                      │
│ └─ Assistant: final response (89 tokens)                        │
│                                                                 │
│ Total: 7,196 tokens (3.6% of window)                            │
│ Remaining: 192,804 tokens                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

### 11.9 Key File References

| Step              | File                       | Line Range | Description                     |
| ----------------- | -------------------------- | ---------- | ------------------------------- |
| CLI entry         | `src/cli/cmd/run.ts`       | 50-120     | Parse args, subscribe to events |
| Prompt creation   | `src/session/prompt.ts`    | 180-250    | Create user message, start loop |
| Message storage   | `src/session/index.ts`     | 300-380    | Database operations             |
| Tool resolution   | `src/session/prompt.ts`    | 745-933    | Build tool definitions          |
| System prompt     | `src/session/system.ts`    | 17-72      | Build system prompt             |
| LLM stream setup  | `src/session/llm.ts`       | 50-150     | Configure streamText            |
| Provider call     | `src/provider/provider.ts` | 1237-1262  | Get language model              |
| Stream processing | `src/session/processor.ts` | 100-350    | Handle stream events            |
| Tool execution    | `src/tool/read.ts`         | 21-233     | Read file tool                  |
| Token tracking    | `src/session/index.ts`     | 791-868    | getUsage calculation            |
| Event emission    | `src/bus/bus-event.ts`     | 30-60      | Type-safe events                |

---

## 12. Quick Reference

### 12.1 Key Files

| Category      | File                           | Responsibility       |
| ------------- | ------------------------------ | -------------------- |
| **Entry**     | `src/index.ts`                 | CLI initialization   |
|               | `src/cli/cmd/run.ts`           | Headless execution   |
|               | `src/server/server.ts`         | HTTP server          |
|               | `src/server/routes/session.ts` | Session API          |
| **Session**   | `src/session/index.ts`         | Session CRUD         |
|               | `src/session/prompt.ts`        | Prompt orchestration |
|               | `src/session/processor.ts`     | Stream handling      |
|               | `src/session/llm.ts`           | LLM setup            |
| **Messages**  | `src/session/message-v2.ts`    | Message types        |
| **Context**   | `src/session/compaction.ts`    | Token management     |
| **Tools**     | `src/tool/tool.ts`             | Tool interface       |
|               | `src/tool/registry.ts`         | Tool discovery       |
|               | `src/tool/bash.ts`             | Shell commands       |
|               | `src/tool/read.ts`             | File reading         |
|               | `src/tool/edit.ts`             | File editing         |
|               | `src/tool/write.ts`            | File writing         |
| **Providers** | `src/provider/provider.ts`     | Provider abstraction |
|               | `src/provider/transform.ts`    | Message transforms   |
| **Events**    | `src/bus/bus-event.ts`         | Event system         |

### 12.2 Important Types

```typescript
// Core message types (src/session/message-v2.ts)
type User = { role: "user", parts: Part[], ... }
type Assistant = { role: "assistant", parts: Part[], tokens: TokenUsage, ... }
type Part = TextPart | ToolPart | ReasoningPart | FilePart | ...

// Provider model (src/provider/provider.ts)
type Model = {
  id: string
  providerID: string
  capabilities: { toolcall, reasoning, ... }
  cost: { input, output, cache }
  limit: { context, output }
}

// Tool interface (src/tool/tool.ts)
interface Tool.Info {
  id: string
  init: () => Promise<{
    description: string
    parameters: ZodType
    execute: (args, ctx) => Promise<{ title, output, metadata }>
  }>
}

// Session info (src/session/index.ts)
type SessionInfo = {
  id: string
  projectID: string
  directory: string
  title: string
  permission: PermissionRuleset
}
```

### 12.3 Event Types

| Event                  | When Fired               |
| ---------------------- | ------------------------ |
| `session.created`      | New session created      |
| `session.updated`      | Session metadata changed |
| `message.updated`      | Message content modified |
| `message.part.updated` | Part status changed      |
| `message.part.delta`   | Streaming text increment |
| `permission.asked`     | User input needed        |
| `tool.execute.before`  | Tool starting            |
| `tool.execute.after`   | Tool finished            |

---

## Summary

OpenCode's token flow follows a clear pipeline:

1. **Input** → CLI, HTTP, or TUI entry points create a user message
2. **Session** → Messages loaded, context checked, tools resolved
3. **Provider** → Appropriate SDK initialized, model selected
4. **Stream** → LLM streams responses, processor handles events
5. **Tools** → Tool calls executed with permission checks
6. **Events** → Real-time updates broadcast to all clients

The architecture is modular, type-safe, and extensible—new tools, providers, and event handlers can be added without modifying core flow logic.
