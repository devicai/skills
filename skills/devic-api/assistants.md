# Assistants API

The Assistants API allows you to interact with AI assistants that can process messages, maintain conversation history, and provide specialized capabilities.

## Endpoints Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/assistants` | List the account's custom assistants |
| GET | `/api/v1/assistants/:identifier` | Get specific assistant |
| POST | `/api/v1/assistants` | Create a new assistant |
| PATCH | `/api/v1/assistants/:identifier` | Update an assistant |
| DELETE | `/api/v1/assistants/:identifier` | Delete an assistant |
| POST | `/api/v1/assistants/:identifier/messages` | Send message to assistant (sync or async) |
| GET | `/api/v1/assistants/:identifier/chats` | List chat histories for assistant |
| GET | `/api/v1/assistants/:identifier/chats/:chatUid` | Get specific chat history |
| GET | `/api/v1/assistants/:identifier/chats/:chatUid/realtime` | Get real-time chat history (for async polling) |
| GET | `/api/v1/assistants/:identifier/chats/:chatUid/stream` | Follow the real-time chat history over server-sent events (async mode without polling) |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/stop` | Stop an in-progress async chat |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/resume` | End a timed assistant pause early and continue the same turn |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/tool-response` | Submit tool responses (Model Interface Protocol) |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/tool-approvals` | Approve or reject backend tool calls waiting for approval |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/mcp-elicitations` | Answer MCP input requests (elicitations) |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/compact` | Compact an idle conversation now |
| GET | `/api/v1/assistants/:identifier/chats/:chatUid/search` | Search messages within one conversation |
| GET | `/api/v1/assistants/:identifier/chats/:chatUid/pins` | List the pinned messages of a conversation |
| POST | `/api/v1/assistants/:identifier/chats/:chatUid/pins` | Pin a user or assistant message |
| DELETE | `/api/v1/assistants/:identifier/chats/:chatUid/pins/:messageUid` | Unpin a message |
| POST | `/api/v1/assistants/chats` | Get all chat histories with filters |
| GET | `/api/v1/assistants/tags` | Get unique tags from chat histories |

Chat feedback (`POST`/`GET …/chats/:chatUid/feedback`) is documented in
[feedback.md](feedback.md).

---

## Assistant Specialization Structure

Assistant Specializations define how an assistant behaves, what tools it can use, and how it processes messages.

### Key Properties

| Property | Type | Description |
|----------|------|-------------|
| `identifier` | string | Unique identifier used in API paths |
| `name` | string | Display name |
| `description` | string | Description of the assistant's purpose |
| `presets` | string | System prompt / instructions. Writable on create and update; **readable only with `?includePresets=true`** — see [Reading the System Prompt](#reading-the-system-prompt) |
| `availableToolsGroupsUids` | string[] | Tool group IDs the assistant can use |
| `enabledTools` | string[] \| null | Explicit subset of enabled tool names, attached code snippets included (by their `toolName`). `null` enables every tool, `[]` enables none |
| `model` | string | Default LLM model |
| `provider` | string | Default LLM provider: `open-ai`, `deepseek`, `anthropic`, `google-gemini`, `kimi` or `xai` |
| `memoryDocuments` | object[] | Persistent context documents |
| `inputDelayMs` | number | Message buffer delay in ms for async mode (500–30000). See [Message Buffering](#message-buffering-input-delay) |
| `contextManagement` | object | Context depth control (summarize older turns). See [Context Depth](#context-depth) |
| `accessConfiguration` | object | Visibility and external access settings |

### Tool Access

Assistants access tools through `availableToolsGroupsUids`:

1. Each UID references a **Tools Group**
2. Tools Groups can include built-in tools or reference a **Tool Server**
3. When processing messages, the assistant can invoke available tools
4. Use `enabledTools` to restrict access to specific tools. It is an allowlist of
   tool names across all the assigned groups: `null` (or absent) enables every
   tool of those groups, `[]` enables none
5. Code snippets are attached apart, by id, in `codeSnippetIds`. `enabledTools`
   filters them too: when the assistant has a list, add each snippet's
   `toolName` to it or runs leave the snippet out. See
   [code-snippets.md](code-snippets.md#attaching-a-snippet)

### Access Configuration

Controls visibility and external API access:

```json
{
  "accessConfiguration": {
    "externalAccess": true,
    "visibilityByRole": ["admin", "user"]
  }
}
```

- `externalAccess: true` - Makes the assistant available via the public API
- `visibilityByRole` - Controls which user roles can see/use the assistant in the dashboard

---

## List Assistant Specializations

Retrieves the account's custom assistants, sorted by name. Built-in
specializations are not listed.

```
GET /api/v1/assistants
```

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `external` | boolean | No | Include only assistants with `accessConfiguration.externalAccess: true`. Send it only to filter: the value is not parsed, so `?external=false` filters too |
| `projectId` | string | No | Only assistants of this project. A non-admin caller without access to the project gets **403** |

### Response

```json
{
  "success": true,
  "data": [
    {
      "identifier": "a1289b11-fe5a-4c50-8e90-138850651932",
      "name": "Sales Assistant",
      "description": "A sales-oriented AI assistant",
      "state": "active",
      "imgUrl": "https://example.com/avatar.png",
      "model": "gpt-5",
      "isCustom": true,
      "creationTimestampMs": 1751020800000,
      "projectId": "6712f0c1a4b2c3d4e5f60718"
    }
  ]
}
```

Each item carries `identifier`, `name`, `description`, `state`, `imgUrl`,
`avatarStyle`, `model`, `isCustom` (always `true`), `creationTimestampMs` and
`projectId`. Read one assistant with `GET /api/v1/assistants/:identifier` for
its configuration.

### Example

```bash
curl -X GET "https://api.devic.ai/api/v1/assistants?external=true" \
  -H "Authorization: Bearer devic-your-api-key"
```

---

## Get Assistant Specialization

Retrieves detailed information about a specific assistant specialization.

```
GET /api/v1/assistants/:identifier
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `includePresets` | boolean | `false` | `true` or `1` returns the assistant's system prompt in `presets`. See [Reading the System Prompt](#reading-the-system-prompt) |

### Response

```json
{
  "success": true,
  "data": {
    "identifier": "a1289b11-fe5a-4c50-8e90-138850651932",
    "name": "Sales Assistant",
    "description": "A sales-oriented AI assistant",
    "state": "active",
    "imgUrl": "https://example.com/avatar.png",
    "projectId": "6712f0c1a4b2c3d4e5f60718",
    "model": "gpt-5",
    "provider": "open-ai",
    "effectiveModel": "gpt-5",
    "effectiveProvider": "open-ai",
    "modelSource": "assistant",
    "reasoningEffort": null,
    "isCustom": true,
    "creationTimestampMs": 1751020800000,
    "availableToolsGroupsUids": ["6712f0c1a4b2c3d4e5f60718"],
    "enabledTools": ["search_customers", "create_deal"],
    "smartTools": { "enabled": false },
    "inputDelayMs": 3000,
    "messageQueueEnabled": true,
    "maxQueuedMessages": 50,
    "pauseAndResumeEnabled": false,
    "liveVoice": { "enabled": false },
    "knowledgeSkills": [{ "id": "6712f0c1a4b2c3d4e5f60799", "type": "document" }],
    "tenantIntegrations": { "enabled": true, "count": 4 },
    "tenantMcpServers": { "enabled": false, "count": 0 }
  }
}
```

- `model`/`provider` are what is saved on the assistant (`null` when unset);
  `effectiveModel`/`effectiveProvider` are what a run uses when the message does
  not override them, and `modelSource` says where that comes from
  (`assistant`, `account_default` or `platform_default`).
- `projectId`, `avatarStyle`, `availableToolsGroupsUids`, `enabledTools`,
  `smartTools`, `inputDelayMs`, `messageQueueEnabled`, `maxQueuedMessages`,
  `pauseAndResumeEnabled`, `liveVoice` and `knowledgeSkills` are only returned
  for custom assistants. An `enabledTools` of `null` means every tool of the
  assigned tool groups is enabled. Read them before a partial update if you
  intend to preserve the current tool selection — see
  [Update Assistant](#update-assistant).
- This endpoint does **not** return the rest of the configuration
  (`accessConfiguration`, `widgetConfiguration`, `memory`, `contextManagement`,
  `structuredOutput`, `guardrailsConfiguration`, `subagentsIds`, ...). Those
  come back only in the create/update response.
- `tenantMcpServers` follows the same contract as `tenantIntegrations` below,
  for MCP servers the tenant connects themselves.

### Does this assistant offer connected apps?

`tenantIntegrations` answers, on this endpoint only (not on the listing),
whether the assistant lets its **tenants** connect their own third-party
accounts:

| Field | Meaning |
|---|---|
| `enabled` | Whether connected apps are on for this assistant, after resolving its environment |
| `count` | How many apps the catalogue offers. An upper bound — the listing drops any the provider cannot resolve — and enough to size a placeholder |

It is here so a UI does not have to ask. Without it, a page that shows a
connect-your-apps control had to call `GET /api/v1/tenant-integrations` on every
load just to discover there was nothing to show; assistants that offer nothing
now say so on a request the page was already making.

Built-in specializations state `{ "enabled": false, "count": 0 }` explicitly —
they have no catalogue to inherit, and saying so is what spares the caller the
request.

**An absent field means "cannot tell", not "no".** A deployment older than this
feature says nothing at all; read silence as unknown and fall back to asking, or
you will hide the control from anyone whose deployment has not caught up.

### Reading the System Prompt

`presets` is **absent unless you ask for it**, because this is the same endpoint
an embedded widget calls to render itself — and a widget runs on someone else's
page. Ask with `?includePresets=true`:

```bash
curl "https://api.devic.ai/api/v1/assistants/$ID?includePresets=true" \
  -H "x-api-key: $DEVIC_API_KEY"
```

```json
{
  "success": true,
  "data": {
    "identifier": "a1289b11-fe5a-4c50-8e90-138850651932",
    "name": "Sales Assistant",
    "presets": "You are a sales expert. Always be concise..."
  }
}
```

Asking is not by itself enough. The request is refused with **403** when:

| Refused | Why |
|---------|-----|
| The credential is a **tenant session** | That is the token a browser holds. The prompt is yours, not your end user's — read it from your own backend with an API key |
| The assistant is **built-in** (`isCustom: false`) | Its prompt belongs to the platform, and there is nothing to edit it back with |
| The caller cannot reach the assistant | The same project and per-entity access that governs this endpoint anyway |

It is a 403 rather than a 200 without the field, so you can always tell "not
allowed" from "the prompt is empty".

#### Editing a prompt instead of replacing it

`PATCH` overwrites `presets` wholesale, so any edit is a read-modify-write. This
is what the opt-in exists for — before it, the prompt could be written and never
read, so an edit meant retyping the whole thing:

```bash
# 1. read the current prompt
CURRENT=$(curl -s "https://api.devic.ai/api/v1/assistants/$ID?includePresets=true" \
  -H "x-api-key: $DEVIC_API_KEY" | jq -r '.data.presets')

# 2. make the change
UPDATED=${CURRENT//"old sentence"/"new sentence"}

# 3. write it back, JSON-encoding the whole prompt
curl -X PATCH "https://api.devic.ai/api/v1/assistants/$ID" \
  -H "x-api-key: $DEVIC_API_KEY" -H "Content-Type: application/json" \
  -d "$(jq -n --arg p "$UPDATED" '{presets: $p}')"
```

Send step 3 without step 1 and you replace the entire prompt with whatever you
sent.

### Error Responses

| Status | Description |
|--------|-------------|
| 403 | `includePresets` asked for by a tenant session, or on a built-in assistant |
| 404 | Assistant specialization not found |

---

## Create Assistant

Creates a new assistant specialization.

```
POST /api/v1/assistants
```

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | **Yes** | Assistant display name |
| `description` | string | No | Description of the assistant's purpose |
| `projectId` | string | No | Project the assistant belongs to |
| `presets` | string | No | System prompt / instructions |
| `model` | string | No | Default LLM model. Must be a known model (see `GET /api/v1/models`) and belong to `provider` when both are sent, or the request fails with 400 |
| `reasoningEffort` | string \| null | No | Saved assistant effort. Null clears it; choose a model-supported level. See [conversation options](conversation-options.md). |
| `provider` | string | No | Default LLM provider: `open-ai`, `deepseek`, `anthropic`, `google-gemini`, `kimi` or `xai` |
| `imgUrl` | string | No | Image URL for the assistant |
| `avatarStyle` | object | No | Generated-avatar style used when there is no `imgUrl`: `{ shape?: "round" \| "organic" \| "boxy" \| "nub" \| "cloud" \| "sun", hue?: 0-359, tone?: "pastel" \| "neutral" \| "mid" \| "deep" \| "bright" \| "ink" }`. Omitted fields keep deriving from the id |
| `state` | string | No | State: `active`, `inactive`, or `coming_soon` |
| `availableToolsGroupsUids` | string[] | No | Tool group UIDs the assistant can use |
| `enabledTools` | string[] \| null | No | Explicit subset of enabled tool names, attached code snippets included (by their `toolName`). Defaults to every tool |
| `smartTools` | object | No | `{ enabled?: boolean, alwaysTools?: string[] }`. When `enabled`, only the tools named in `alwaysTools` go in the prompt; the assistant finds the rest with the injected `discover_tools` tool and loads them with `load_tools`. Omitted or `enabled: false`: every configured tool is in the prompt |
| `accessConfiguration` | object | No | `{ externalAccess?: boolean, visibilityByRole?: string[] }` |
| `widgetConfiguration` | object | No | `{ enabled?: boolean, sourcesWhiteList?: string[], color?: string, welcomeMessage?: string }` |
| `memoryDocuments` | object[] | No | RAG memory documents `[{ genericDocument?, name?, summary? }]` |
| `memory` | object | No | Long-term memory. See [Long-term memory](#long-term-memory-memory) |
| `liveVoice` | object | No | Real-time voice: `{ enabled?: boolean, voice?: string, customVoiceId?: string, instructions?: string, language?: string, maxDurationSeconds?: number, idleTimeoutSeconds?: number, recordSessions?: boolean, countTowardsTenantLimits?: boolean }`. When a session starts, `maxDurationSeconds` is clamped to 30–6000 (default 6000), `idleTimeoutSeconds` to 30–900 (default 180, `0` = never), `voice` defaults to `marin`, `recordSessions` defaults to `true`, `instructions` may not exceed 16000 characters |
| `structuredOutput` | object | No | JSON schema configuration for structured output |
| `structuredOutputEnabled` | boolean | No | Whether `structuredOutput` is applied. `false` keeps the schema stored but unused |
| `guardrailsConfiguration` | object | No | `{ enabled?: boolean, guardrails?: any }` |
| `codeSnippetIds` | string[] | No | Ids of the [code snippets](code-snippets.md) the assistant can call as tools |
| `availableSkillIds` | string[] | No | Legacy Tool Skill IDs (mounted at runtime with `mount_skill`). Not the skills catalogue — for that use `knowledgeSkills` |
| `knowledgeSkills` | object[] | No | Knowledge Skills from `GET /api/v1/documents/skills`: `[{ id: string, type: "document" \| "folder", enabled?: boolean (default true), preloadContent?: boolean (default false) }]`. An `id` that is not a skill of the declared `type` fails with 400 |
| `subagentsIds` | string[] | No | Subagent (agent) IDs the assistant can invoke. Non-existing, disabled or archived agents fail with 400 |
| `maxChatMessages` | number | No | Maximum chat messages to include in context |
| `maxToolResponseInputTokens` | number | No | Maximum input tokens for tool responses |
| `toolResponseOverflow` | object | No | What happens to a tool response over `maxToolResponseInputTokens`: `{ saveToDocument?: boolean, previewCharacters?: number }`. With `saveToDocument: true` the full payload is stored as a JSON document and the model gets a preview plus its URL; otherwise it is truncated. `previewCharacters` defaults to 1000 (intended range 100–20000) |
| `inputDelayMs` | number | No | Message buffer delay in ms for async mode (intended range 500–30000). See [Message Buffering](#message-buffering-input-delay) |
| `messageQueueEnabled` | boolean | No | Accept async messages sent while the conversation is busy (run in flight, or waiting on a subagent, timed pause, tool response or user action) and answer them later, instead of rejecting them with 409 `CHAT_BUSY`. Off by default |
| `maxQueuedMessages` | number | No | How many messages may wait in the queue before further sends get 409. Default 50, capped at 500; values below 1 use the default |
| `contextManagement` | object | No | Context depth control: `{ fullContextTurnDepth?: number, alwaysIncludeUserMessages?: boolean, compaction?: object }`. See [Context Depth](#context-depth) |
| `pauseAndResumeEnabled` | boolean | No | Give the assistant the built-in `pause_and_resume` tool (off by default). See [Resume a Timed Assistant Pause Early](#resume-a-timed-assistant-pause-early) |
| `requiredToolUse` | object | No | `{ enabled?: boolean, finishToolName?: string }`. When enabled, the assistant must end every execution by calling a finish tool (`tool_choice` forced to required). Without `finishToolName` the built-in `finish_execution` tool is injected and its `message` argument becomes the final answer |
| `sandboxPreprovision` | object | No | `{ enabled?: boolean, timeoutMinutes?: number (default 5), ports?: number[], runtime?: "node24" \| "node22" \| "python3.13" }`. Starts the terminal sandbox in the background when a conversation starts or resumes. Needs the Terminal Sandbox tool group or an Environment with a sandbox |
| `tenantIntegrations` | object | No | Apps each end user connects with their own account from the chat: `{ enabled: boolean, connectionScope?: "subtenant" \| "tenant", identityMode?: "open" \| "signed", apps: [{ slug: string, tools?: string[], authConfigId?: string, triggers?: string[] }] }`. Slugs come from [integrations](integrations.md). `tools` absent offers the whole app; an empty list offers nothing. Replaces what was saved; unknown fields are a 400 |

The API does not validate request bodies against these types or ranges: a
value of the wrong type or out of range is stored as sent, so stay within what
the table says. There is no `identifier` field: the identifier is always
generated (a UUID).

### Response (201 Created)

Returns the full assistant detail object (`AssistantDetailResponseDto`): every
field of the table above as stored except `liveVoice` (read it with
`GET /api/v1/assistants/:identifier`), plus `_id`, `identifier`,
`creationTimestampMs` and `lastEditTimestampMs`. Fields never set are omitted.

```json
{
  "success": true,
  "data": {
    "_id": "60f7b2a1c3e4d5f6a7b8c9d0",
    "identifier": "a1289b11-fe5a-4c50-8e90-138850651932",
    "name": "Customer Support Assistant",
    "description": "Helps with customer inquiries",
    "presets": "You are a helpful support agent...",
    "model": "gpt-4.1-mini",
    "provider": "open-ai",
    "availableToolsGroupsUids": [],
    "codeSnippetIds": [],
    "availableSkillIds": [],
    "subagentsIds": [],
    "creationTimestampMs": 1772547299956
  }
}
```

### Example

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sales Assistant",
    "description": "Helps with sales inquiries",
    "presets": "You are a sales expert...",
    "model": "gpt-4.1-mini",
    "provider": "open-ai"
  }'
```

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | `name` missing; unknown `model` or `model` not of `provider`; `reasoningEffort` not supported by the model; invalid `subagentsIds` or `knowledgeSkills` |

---

## Update Assistant

Updates an existing assistant specialization. Supports partial updates — only include fields you want to change.

```
PATCH /api/v1/assistants/:identifier
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |

### Request Body

All fields from [Create Assistant](#create-assistant) are accepted, but all are optional. Only provided fields will be updated, with the same validations as on create. `projectId` also accepts `null` to detach the assistant from its project.

Object fields (`memory`, `liveVoice`, `smartTools`, `contextManagement`,
`accessConfiguration`, ...) and arrays are replaced whole, not merged: send the
complete value.

`enabledTools` follows the same rule: omit it and the current tool selection is
left untouched. To change it, send the full list of tool names you want enabled;
send `null` to enable every tool of the assigned tool groups, or `[]` to enable
none.

### Response (200 OK)

Returns the updated assistant detail object (`AssistantDetailResponseDto`), same structure as the Create response.

### Example

```bash
curl -X PATCH "https://api.devic.ai/api/v1/assistants/a1289b11-fe5a-4c50-8e90-138850651932" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sales Assistant (Updated)",
    "model": "gpt-4.1"
  }'
```

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | Same validation failures as [Create Assistant](#create-assistant) |
| 404 | Assistant specialization not found |
| 500 | The identifier is a built-in specialization, which cannot be edited |

---

## Delete Assistant

Deletes an assistant specialization and performs cleanup (removes RAG memory documents and internal API key).

```
DELETE /api/v1/assistants/:identifier
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |

### Response (200 OK)

```json
{
  "success": true,
  "message": "Assistant deleted successfully",
  "deletedId": "60f7b2a1c3e4d5f6a7b8c9d0"
}
```

This body is returned as is, without a `data` wrapper. Check `success`: a
built-in specialization cannot be deleted and answers `200` with
`{ "success": false, "message": "Assistant with identifier '…' not found" }`.

### Error Responses

| Status | Description |
|--------|-------------|
| 404 | Assistant specialization not found |

---

## Send Message to Assistant

Sends a message to the specified assistant and returns the response. Supports both synchronous (default) and asynchronous processing modes.

```
POST /api/v1/assistants/:identifier/messages
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `async` | boolean | false | Enable async mode (only the exact value `true`). Returns chatUid immediately and processes in background. |
| `language` | string | - | Language code (e.g. `en`, `es`) the assistant should answer in |
| `skipSummarization` | boolean | false | `true` skips the automatic per-message summaries, to save latency |
| `messageTemplate` | string | - | Enables [payload-template mode](#payload-template-mode-webhooks) |
| `chatUidTemplate` | string | - | Template for `chatUid` in payload-template mode (requires `messageTemplate`) |
| `userNameTemplate` | string | - | Template for `userName` in payload-template mode (requires `messageTemplate`) |
| `tz` | string | UTC | IANA timezone used to resolve `{{$date}}` in templates; invalid values fall back to UTC |

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `message` | string | Yes | The message to send to the assistant |
| `chatUid` | string | No | Chat conversation ID (for continuing conversations). Omit it to start a new one; async mode generates it |
| `chatName` | string | No | Initial conversation name; ignored for existing chats. Blank/omitted uses automatic naming. |
| `userName` | string | No | Name of the person writing, for personalization |
| `reasoningEffort` | string \| null | No | Effort for this turn; null/omission inherits defaults. |
| `conversationReasoningEffort` | string \| null | No | Save the conversation default; null restores assistant inheritance. |
| `provider` | string | No | Override the LLM provider: `open-ai`, `deepseek`, `anthropic`, `google-gemini`, `kimi` or `xai`. The account must have it configured |
| `model` | string | No | Override the model (e.g. `gpt-5`, `claude-sonnet-4-6`). Must be a known model and belong to `provider` when both are sent |
| `tags` | string[] | No | Tags to associate with this chat |
| `metadata` | object | No | Custom metadata to store with the chat. `metadata.promptTemplateParams` fills `{{placeholder}}` variables in the assistant's `presets` — see [Prompt Template Parameters](#prompt-template-parameters). |
| `tenantId` | string | No | Tenant the conversation belongs to (multi-tenant environments). Auto-registers the tenant on first use and attributes cost/usage to it. See [tenants.md](tenants.md). |
| `subtenantId` | string | No | End user/entity inside the tenant. When omitted it is derived from `metadata.subtenantMetadata.id` or the legacy `metadata.userId`. Used for per-subtenant cost attribution and usage limits. |
| `files` | object[] | No | Files attached to the user message: `[{ name: string, donwloadUrl?: string, fileType?: "IMAGE" \| "DOCUMENT" \| "VIDEO" \| "AUDIO" \| "ELECTRICITY_BILL" \| "OTHER" }]`. Note the field is spelled `donwloadUrl` |
| `images` | object[] | No | Images sent to the model with the message: `[{ imageUrl: string }]` |
| `previousConversation` | object[] | No | Seeds a **new** conversation with earlier messages: `[{ message: string, role: "user" \| "assistant" }]`. Ignored when `chatUid` names an existing conversation; an entry with another role or a non-string `message` fails the request |
| `enabledTools` | string[] | No | Restrict this message to these tool names of the assistant's tool groups. `[]` means no tools |
| `disabledIntegrations` | string[] | No | Slugs of apps the end user connected (tenant integrations) to leave out of this message only, e.g. `["gmail"]` |
| `tools` | object[] | No | Client-side tools (Model Interface Protocol), OpenAI function format: `[{ type: "function", function: { name, description, parameters } }]`. When the model calls one, the chat waits in `waiting_for_tool_response` until you [submit the result](#submit-tool-responses-model-interface-protocol) |
| `transcriptId` | string | No | Id of the [speech-to-text](whisper.md) transcript the message came from; stored on the message |
| `applicationState` | object | No | Accepted but currently ignored by this endpoint |

In async mode, a message that ends up queued (see [below](#response-async))
loses its `tags` and `images`: the queue does not carry them.

### Payload-template mode (webhooks)

With `?messageTemplate=...` the request body is treated as an opaque payload
(for pointing a third-party webhook straight at this endpoint) and every body
field above is ignored. The message is rendered from the template:
`{{path.to.field}}` reads a dot-path of the body (missing paths render empty,
objects render as JSON), `{{a.b || c.d}}` takes the first non-empty
alternative, and `{{$date}}` (`YYYY-MM-DD`), `{{$week}}` (`YYYY-Www`),
`{{$month}}` (`YYYY-MM`) and `{{$year}}` resolve in `tz`. `chatUidTemplate` and
`userNameTemplate` work the same way; an empty or missing `chatUid` starts a new
conversation.

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/messages?async=true&messageTemplate=%7B%7Bmessage.sender.name%7D%7D%3A%20%7B%7Bmessage.text%7D%7D&chatUidTemplate=wa-%7B%7Bmessage.conversationId%7D%7D-%7B%7B%24date%7D%7D" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"message": {"sender": {"name": "Ana"}, "text": "Hi", "conversationId": "c1"}}'
```

- If the message renders empty, the request is acknowledged with `200` and
  `data: { "message": "Ignored: message template rendered an empty string" }`
  (plus `chatUid` when it rendered), and nothing runs.
- A template that cannot be rendered answers 400. Sending `chatUidTemplate` or
  `userNameTemplate` without `messageTemplate` answers 400.

### Prompt Template Parameters

The assistant's `presets` (system prompt) can contain `{{variableName}}` placeholders. When the message request includes `metadata.promptTemplateParams`, the presets are processed before the LLM call, replacing each `{{variableName}}` placeholder with the matching value:

| Metadata Field | Type | Description |
|----------------|------|-------------|
| `promptTemplateParams` | object (`Record<string, any>`) | Key-value map of template variables. Each key replaces the `{{key}}` placeholder in the presets. |

For example, with an assistant whose presets are:

```
You are a support agent for {{companyName}}. You are talking to {{userName}}.
```

Send the values with the message:

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/messages" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Where is my order?",
    "metadata": {
      "promptTemplateParams": {
        "companyName": "Acme Corp",
        "userName": "Jane Doe"
      }
    }
  }'
```

The assistant answers with the system prompt already personalized: "You are a support agent for Acme Corp. You are talking to Jane Doe."

**Notes:**
- The misspelled legacy key `propmptTemplateParams` is also accepted for backward compatibility (and takes precedence when both are present). Use the correct spelling `promptTemplateParams` in new integrations.
- This keeps a single assistant specialization reusable across customers/users: the per-conversation context travels in the message metadata instead of requiring one specialization per customer.
- The same mechanism is available for agent threads — see [agents.md](agents.md#prompt-template-parameters).

### Conversation options

Read [conversation-options.md](conversation-options.md) for naming, effort
precedence, model discovery, JSON null versus explicit `none`, and response
metadata. Both sync and async modes accept these options. Conversation names
are only assigned on creation; the message request field is `chatName`, while
history returns `name`.

### Synchronous Mode (Default)

When `async` is not set or `false`, the request blocks until the assistant finishes processing and returns the full response.

#### Example Request (Sync)

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/messages" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Explain the concept of recursion in programming",
    "chatUid": "chat-123",
    "tags": ["programming", "education"]
  }'
```

#### Response (Sync)

`data` is the array of messages this turn added to the conversation (the user
message, any tool calls and tool results, and the assistant reply). Text lives
in `content.message`; read the reply from the last `assistant` message.

```json
{
  "success": true,
  "data": [
    {
      "uid": "6f1c…",
      "role": "user",
      "content": { "message": "Explain the concept of recursion in programming" },
      "timestamp": 1705312200000,
      "chatUid": "chat-123"
    },
    {
      "uid": "9a2e…",
      "role": "assistant",
      "content": { "message": "Recursion is a programming concept where a function calls itself..." },
      "timestamp": 1705312203000,
      "chatUid": "chat-123"
    }
  ]
}
```

To continue the conversation, send the same `chatUid`. If you did not send
one, take it from the messages' `chatUid`.

### Asynchronous Mode

When `async=true`, the request returns immediately with a `chatUid`. Use this for long-running requests or when you want to avoid blocking. Then either poll the realtime endpoint or, better, open the [stream endpoint](#stream-real-time-chat-history-sse) and receive every change, including the reply as it is produced, over one connection.

#### Example Request (Async)

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/messages?async=true" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Analyze this complex dataset and provide insights"
  }'
```

#### Response (Async)

```json
{
  "success": true,
  "data": {
    "chatUid": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

When the message cannot start a run right away it is queued on the
conversation instead, and the response says so:

```json
{
  "success": true,
  "data": {
    "chatUid": "550e8400-e29b-41d4-a716-446655440000",
    "queued": true,
    "queuePosition": 2,
    "willProcess": "next_turn"
  }
}
```

| `willProcess` | When the message reaches the model |
|---|---|
| `after_delay` | The conversation is idle and the assistant has `inputDelayMs`: it runs when the delay window closes |
| `next_turn` | A run is in flight and picks it up on its next turn |
| `on_resume` | The conversation waits on a subagent, a timed pause, a tool response or a user action, and the message is handled when it resumes |

`queuePosition` is how many messages are queued, this one included. A
conversation that is busy only queues when the assistant has
`messageQueueEnabled`; otherwise the send fails with 409 `CHAT_BUSY`.

After receiving the `chatUid`, poll the realtime endpoint to get the processing status and results:

```bash
curl -X GET "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/realtime" \
  -H "Authorization: Bearer devic-your-api-key"
```

Or follow it without polling — one connection, one `snapshot` event per change:

```bash
curl -N "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/stream" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Accept: text/event-stream"
```

When an asynchronous subagent finishes, its result is inserted into the parent
conversation as a provider-compatible `role: "user"` message. It is synthetic,
not human input: `source: "subagent"`, `synthetic: true` and
`eventType: "subagent_result"` identify it. In its structured content,
`data.result` is the subagent output and `data.status` is the terminal outcome
of that child thread (`completed`, `failed`, `terminated`,
`approval_rejected`, `guardrail_trigger` or `limit_exceeded`). The status does
not describe the parent assistant conversation. A batched delivery exposes the
same fields on each item in `data.subagentResults`.

Subagent threads keep the parent conversation's tenant, subtenant and user
attribution. Caller-supplied metadata is copied to the child, while resolved
tenant/subtenant runtime metadata is applied only in memory during execution
and is not persisted into the child thread. This prevents decrypted runtime
secrets from being duplicated in execution records.

Before a queued subagent starts, Devic checks user, tenant and subtenant limits
again using the inherited identity and the child agent ID. A blocked child
finishes as `limit_exceeded` and reports that terminal result to the parent.
Successful usage and cost are charged to the parent's tenant/subtenant and
user, but the resource breakdown points to the child agent and its project.
Limits are checked before dispatch and accounted from actual usage; they are
not an atomic upfront reservation, so already-running parallel children can
produce a small concurrent overrun near a limit.

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | Invalid input data, provider unknown or not configured, model unknown or not of the provider, invalid `previousConversation`, or a template that cannot be rendered |
| 402 | `error: "BILLING_BLOCKED"` — the account's billing blocks new runs |
| 404 | Assistant specialization not found |
| 409 | Async only. `error: "CHAT_BUSY"`: the conversation is busy (run in flight, or waiting on a subagent, timed pause, tool response or user action) and the assistant does not have `messageQueueEnabled`. Also returned when the queue already holds `maxQueuedMessages` messages |
| 410 | `error: "MODEL_DEPRECATED"` — the effective model was retired; the body carries `replacement` |
| 429 | Usage limit exceeded — `error` is `TENANT_LIMIT_EXCEEDED`, `USER_LIMIT_EXCEEDED` or `USAGE_LIMIT_EXCEEDED` (see below) |
| 502 / 503 / 504 | Sync only: the model provider failed (`LLM_*` error codes; 503 rate limited, 504 timeout, 502 otherwise; a cancelled call, `LLM_CANCELLED`, answers 409) |

#### 429 — Usage limit exceeded

When the conversation's `tenantId`/`subtenantId` has a configured usage limit that is already consumed, the message is blocked **before** the LLM call and the endpoint returns HTTP `429` with a structured body (`retryAfter`, in seconds, is in the body; no `Retry-After` header is set):

```json
{
  "statusCode": 429,
  "error": "TENANT_LIMIT_EXCEEDED",
  "message": "Usage limit reached: 115K / 100K tokens per month",
  "details": {
    "blockingRule": { "scope": "tenant", "metric": "tokens", "windowUnit": "month", "windowEvery": 1, "limit": 100000 },
    "current": 115000,
    "limit": 100000,
    "resetsAt": 1718668800000
  },
  "retryAfter": 86400
}
```

In **async mode** the request still returns `200` with a `chatUid`; the block surfaces when you poll the realtime endpoint as `status: "limit_exceeded"` with a `limitExceeded` object (same `blockingRule`/`current`/`limit`/`resetsAt` fields). See [tenants.md](tenants.md) for the usage-limit model.

---

## List Chat Histories for Assistant

Retrieves a paginated list of chat histories for the specified assistant.

```
GET /api/v1/assistants/:identifier/chats
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `offset` | number | 0 | Number of items to skip |
| `limit` | number | 10 | Maximum items to return (max: 100) |
| `omitContent` | boolean | false | Exclude `chatContent` from the response (metadata only). Send it only when you want that: the value is not parsed, so `omitContent=false` omits too |
| `tenantId` | string | - | Filter chat histories by tenant ID |
| `subtenantId` | string | - | Filter chat histories by subtenant ID (end user/entity inside a tenant) |

### Response

Newest first (by `creationTimestampMs`). There is no `hasMore`: compare
`offset + histories.length` with `total`.

```json
{
  "success": true,
  "data": {
    "histories": [
      {
        "chatUID": "chat-123",
        "name": "Order status",
        "assistantSpecializationIdentifier": "my-assistant",
        "creationTimestampMs": 1705312200000,
        "lastEditTimestampMs": 1705314000000,
        "llm": "gpt-5",
        "provider": "open-ai",
        "tenantId": "tenant-1",
        "metadata": { "subtenantId": "user-42" },
        "tags": ["support"],
        "chatContent": [...]
      }
    ],
    "total": 25,
    "offset": 0,
    "limit": 10
  }
}
```

Each item has the same fields as [Get Chat History](#get-chat-history).

---

## Get Chat History

Retrieves the chat history for a specific conversation.

```
GET /api/v1/assistants/:identifier/chats/:chatUid
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |
| `chatUid` | string | The unique identifier of the chat conversation |

### Response

```json
{
  "success": true,
  "data": {
    "chatUID": "chat-123",
    "name": "Greeting",
    "assistantSpecializationIdentifier": "my-assistant",
    "creationTimestampMs": 1705312200000,
    "lastEditTimestampMs": 1705314000000,
    "llm": "gpt-5",
    "provider": "open-ai",
    "inputTokens": 1200,
    "outputTokens": 85,
    "tags": ["support"],
    "metadata": {},
    "chatContent": [
      {
        "uid": "6f1c…",
        "role": "user",
        "content": { "message": "Hello" },
        "timestamp": 1705312200000
      },
      {
        "uid": "9a2e…",
        "role": "assistant",
        "content": { "message": "Hi! How can I help you today?" },
        "timestamp": 1705312201000
      }
    ]
  }
}
```

Other fields, present when set: `clientUID`, `userUID`, `contextWindow` (of
the model, in tokens), `reasoningEffort`,
`effectiveReasoningEffort`, `tokenUsage`, `tenantId`, `stopReason`,
`completionError`, `cancelledAt`, `cancelledByUserUID`, `recalledMemories`,
`coreMemories`, `compactions`, `voiceTurns` and `pinnedMessages`. Messages in
`chatContent` have `uid`, `role` (`user`, `assistant`, `developer`, `tool`),
`content` (`{ message?, data?, files? }`), `timestamp`, and when relevant
`tool_calls`, `tool_call_id`, `summary`, `contentSource`, `source`,
`synthetic`, `eventType`, `subagent`, `latencyMs`, `messageTokenUsage`,
`messageCost`.

### Error Responses

| Status | Description |
|--------|-------------|
| 404 | Chat history not found or does not belong to the specified assistant |

---

## Get Real-Time Chat History

Retrieves the real-time chat history from Redis cache. Use this endpoint to poll for results when using async mode.

```
GET /api/v1/assistants/:identifier/chats/:chatUid/realtime
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |
| `chatUid` | string | The unique identifier of the chat conversation |

### Response

```json
{
  "success": true,
  "data": {
    "chatUID": "550e8400-e29b-41d4-a716-446655440000",
    "clientUID": "client-123",
    "chatHistory": [
      {
        "role": "user",
        "content": { "message": "Analyze this data" }
      },
      {
        "role": "assistant",
        "content": { "message": "Based on the analysis..." }
      }
    ],
    "status": "completed",
    "lastUpdatedAt": 1705312200000,
    "queuedMessages": 0
  }
}
```

When the live state has expired (about an hour), the response is rebuilt from
the stored conversation. Other fields, present when relevant:
`streamingMessage`, `pendingToolCalls`, `pendingAsyncToolCalls`,
`pendingToolApprovals`, `pendingMcpElicitations`, `handedOffSubThreadId`,
`pausedUntil`, `pausedReason`, `pendingUserMessages` (the queued messages,
when `queuedMessages` > 0), `stopReason`, `completionError`, `limitExceeded`,
`recalledMemories`, `compactions` and `compaction` (a compaction running now).
A `completed` status with `queuedMessages` > 0 is not the end of the exchange:
the queued messages are still to be answered.

### Status Values

| Status | Description |
|--------|-------------|
| `buffering` | Messages are being collected before processing (see [Message Buffering](#message-buffering-input-delay)) |
| `processing` | Message is currently being processed by the assistant. The response then also carries `streamingMessage`: the assistant's partial reply so far (`{ role: "assistant", content: { message } }`), when the model is one that streams (OpenAI, Anthropic, Gemini) and the assistant has no guardrails enabled |
| `waiting_for_tool_response` | The model called a client-side tool; submit its result with `POST …/chats/:chatUid/tool-response` (Model Interface Protocol). The conversation keeps waiting until it is answered: after the live state expires (about an hour), the endpoint rebuilds it from the stored conversation and still reports this status while the last assistant message has unanswered calls (with `pendingAsyncToolCalls` for the ones an external system answers), and a late `tool-response` that answers one of them resumes the turn |
| `waiting_for_user_action` | Backend tool calls need approval (`pendingToolApprovals`, answer with [tool-approvals](#approve-or-reject-tool-calls)) or an MCP server asked for input (`pendingMcpElicitations`, answer with [mcp-elicitations](#answer-mcp-input-requests)) |
| `handed_off` | The assistant delegated to a subagent; `handedOffSubThreadId` names the thread to watch |
| `paused_for_resume` | The assistant paused itself with `pause_and_resume` until `pausedUntil` (`pausedReason` says why); it resumes on its own, or [early](#resume-a-timed-assistant-pause-early) |
| `limit_exceeded` | A tenant usage limit blocked the message; see `limitExceeded` |
| `completed` | Processing finished successfully |
| `error` | An error occurred during processing |

### Polling Pattern for Async Mode

When using async mode and you cannot hold a connection open, implement a polling pattern (otherwise prefer the [stream endpoint](#stream-real-time-chat-history-sse)):

```javascript
async function waitForResult(identifier, chatUid) {
  const maxAttempts = 60; // 60 seconds timeout
  const pollInterval = 1000; // 1 second

  for (let i = 0; i < maxAttempts; i++) {
    const response = await fetch(
      `https://api.devic.ai/api/v1/assistants/${identifier}/chats/${chatUid}/realtime`,
      { headers: { "Authorization": "Bearer devic-your-api-key" } }
    );
    const result = await response.json();

    if (result.data.status === 'completed' && !result.data.queuedMessages) {
      return result.data.chatHistory;
    }

    if (result.data.status === 'error') {
      throw new Error('Processing failed');
    }

    // 'buffering', 'processing', 'handed_off', 'paused_for_resume' — keep polling.
    // 'waiting_for_tool_response' / 'waiting_for_user_action' need your answer.

    await new Promise(resolve => setTimeout(resolve, pollInterval));
  }

  throw new Error('Timeout waiting for response');
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| 404 | Neither a live state nor a stored conversation exists for this `chatUid` |

---

## Stream Real-Time Chat History (SSE)

Follows the same real-time state as the realtime endpoint over a single **server-sent events** connection: the current state is sent immediately, then a new event every time it changes — the assistant's reply growing in `streamingMessage`, tool calls, status transitions — with no request per check. This is what `@devicai/ui` uses with `streaming` enabled.

```
GET /api/v1/assistants/:identifier/chats/:chatUid/stream
Accept: text/event-stream
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |
| `chatUid` | string | The unique identifier of the chat conversation |

### Response

`200` with `Content-Type: text/event-stream`. Each frame is:

```
event: snapshot
data: {"chatUID":"550e8400-…","status":"processing","chatHistory":[…],"streamingMessage":{"role":"assistant","content":{"message":"Based on the an"}},"lastUpdatedAt":1705312200000}

```

- `data` is exactly the `data` object the realtime endpoint returns (same fields, same status values). Frames are only sent when something changed; the first one arrives right away with the current state.
- Comment frames arrive too: `: keep-alive` after 5 s of silence, so proxies keep the connection and you can tell quiet from dead, and `: flush` a few milliseconds after each burst of frames, so browsers that hold back the end of a streamed response until more bytes arrive (Safari, every iOS browser) hand the frame over at once. Ignore both.
- The server **closes the connection** when the status is terminal (`completed`, `error`, `limit_exceeded`) with nothing queued, or after **60 seconds** in any case. If the last snapshot is not terminal, open it again; nothing is lost because every frame is the full state.
- `?follow=1` (or `true`) keeps the connection open after a terminal snapshot, so later turns (for example asynchronous subagent results) arrive on the same stream; it still rotates after 60 seconds.
- `event: reconnect` (empty data) is sent before closing when the server hit an error: open it again.
- Reads only: opening the stream never runs the model. Send messages with `POST …/messages?async=true` first.

#### Lighter frames: `?partial=1`

A snapshot carries the whole conversation, and one goes out per write of the reply being written (up to 20 a second). Add `?partial=1` and, while only `streamingMessage` changes, the stream sends instead:

```
event: delta
data: {"append":" of the"}

event: partial
data: {"streamingMessage":{"uid":"…","role":"assistant","content":{"message":"Based on the analysis"}}}
```

- `delta` — text appended to `streamingMessage.content.message` since the last frame. Apply it to the message you hold.
- `partial` — the whole `streamingMessage` again, when the text does not simply extend the previous one (another message started, a rewrite). `{"streamingMessage":null}` means the partial text is gone.
- A full `snapshot` still arrives whenever anything else changes (status, tool calls, history), and always first.

Measured on a 500-word reply: about half the bytes of polling once a second, against 6-7 times without the parameter. `@devicai/ui` asks for it since 0.60.0; an API that predates the parameter ignores it and sends full snapshots.

### Errors

| Status | Description |
|--------|-------------|
| 401 | Missing or invalid API key |
| 404 | Chat not found for this assistant, or no real-time state yet |

### Example (browser or Node 18+)

`EventSource` cannot send an `Authorization` header, so use `fetch` and parse the frames:

```javascript
async function followChat(identifier, chatUid, onSnapshot) {
  while (true) {
    const res = await fetch(
      `https://api.devic.ai/api/v1/assistants/${identifier}/chats/${chatUid}/stream?partial=1`,
      { headers: { Authorization: 'Bearer devic-your-api-key', Accept: 'text/event-stream' } },
    );
    if (!res.headers.get('content-type')?.includes('text/event-stream')) {
      throw new Error(`stream unavailable: ${res.status}`);
    }
    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';
    let last;
    for (;;) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      let end;
      while ((end = buffer.indexOf('\n\n')) !== -1) {
        const frame = buffer.slice(0, end);
        buffer = buffer.slice(end + 2);
        const data = frame.split('\n').filter(l => l.startsWith('data:')).map(l => l.slice(5).trim()).join('');
        if (frame.includes('event: snapshot')) last = JSON.parse(data);
        else if (frame.includes('event: partial') && last) last = { ...last, ...JSON.parse(data) };
        else if (frame.includes('event: delta') && last?.streamingMessage) {
          const m = last.streamingMessage;
          last = { ...last, streamingMessage: { ...m, content: { ...m.content, message: (m.content?.message ?? '') + JSON.parse(data).append } } };
        } else continue; // keep-alive, reconnect
        onSnapshot(last);
      }
    }
    if (last && ['completed', 'error', 'limit_exceeded'].includes(last.status)) return last;
    // closed after 60 s or a reconnect: open again
  }
}
```

### When to poll instead

The stream is the cheaper option for anything that shows progress: one connection per minute instead of one request per second, and the reply visible as it is written. Poll `…/realtime` when you cannot keep a connection open (serverless functions with short timeouts, schedulers) or as a fallback when the stream answers with something other than `text/event-stream`.

---

## Stop an In-Progress Async Chat

Requests a graceful stop of an in-progress async chat completion. The current LLM call or tool execution will finish, and the chat will be marked as completed with the history accumulated so far. Use the realtime endpoint to poll until the status changes to `completed`.

```
POST /api/v1/assistants/:identifier/chats/:chatUid/stop
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | string | The unique identifier of the assistant |
| `chatUid` | string | The unique identifier of the chat conversation |

### Request Body (optional)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `scope` | string | `turn` | `turn` stops the current response. `conversation` cancels the whole logical run: terminates the assistant's active subagents, suppresses their late results, closes pending tool/hand-off/pause waits and discards queued messages. Any other value is treated as `turn` |

### Response

```json
{
  "success": true,
  "data": {
    "chatUid": "550e8400-e29b-41d4-a716-446655440000",
    "message": "Stop requested. The chat will finish its current step and complete.",
    "outcome": "stop_requested",
    "cancelledSubagentIds": [],
    "suppressedSubagentResultIds": []
  }
}
```

| `outcome` | Meaning |
|---|---|
| `stop_requested` | A run was in flight; it finishes its current step and completes |
| `tool_wait_closed` | The chat was waiting for tool responses: the pending tool calls were closed and the chat is completed |
| `conversation_cancelled` | `scope: "conversation"`; `cancelledSubagentIds` lists the subagent executions terminated |

`discardedMessages` (the queued messages the stop threw away) is present only
when there were any, so a client can put the text back where the user wrote it.

### Behavior

- The stop is **graceful**: the loop finishes whatever step it is currently executing (LLM call or tool execution) and then exits.
- After stopping, the realtime status is set to `completed` with the chat history accumulated up to that point.
- Continue polling the realtime endpoint — the chat will transition from `processing` to `completed`.

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | `scope: "turn"`: the chat is neither `processing` nor `waiting_for_tool_response`. `scope: "conversation"`: the chat does not exist |

### Example

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/stop" \
  -H "Authorization: Bearer devic-your-api-key"
```

---

## Resume a Timed Assistant Pause Early

When an assistant has the built-in `pause_and_resume` tool enabled, it can park
the current turn until a deadline. This endpoint ends that wait immediately:

```
POST /api/v1/assistants/:identifier/chats/:chatUid/resume
```

The claim is atomic with the scheduled resume, so a scheduler tick and a user
click cannot continue the same turn twice. The pending tool call is closed with
a normal `role: "tool"` result explaining that the user requested the early
resume. That tool response also reports the original pause-call timestamp, the
actual resume timestamp, elapsed time, scheduled deadline, requested duration,
and remaining time, and explicitly asks the model to judge whether enough time
has really passed. Only the response body of the original tool call changes; no
synthetic user message is added. The conversation therefore remains compatible
with model-provider message formats. Model Interface tool schemas saved with
the original turn are restored for the continuation.

The endpoint returns as soon as the continuation starts. Follow `.../stream`
(preferred) or `.../realtime` for the new model output.

### Response

```json
{
  "success": true,
  "data": {
    "chatUid": "550e8400-e29b-41d4-a716-446655440000",
    "outcome": "resume_started",
    "resumedEarly": true,
    "previousPausedUntil": 1790251825000
  }
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | The chat is not paused, its pause tool call is already closed, or another resume already claimed it |
| 404 | The chat does not belong to the selected assistant |

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/resume" \
  -H "Authorization: Bearer devic-your-api-key"
```

---

## Submit Tool Responses (Model Interface Protocol)

When the realtime status is `waiting_for_tool_response`, the model called one
of the client-side `tools` sent with the message. Execute them and send the
results; the turn continues in the background.

```
POST /api/v1/assistants/:identifier/chats/:chatUid/tool-response
```

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `responses` | object[] | Yes | One entry per answered call: `{ tool_call_id: string, role: "tool", content: any, tools?: object[] }`. `tool_call_id` is the `id` of the call in `pendingToolCalls` (or in the last assistant message's `tool_calls`). `tools` optionally replaces the client-side tool schemas for the continuation; omitted, the ones saved with the turn are reused |

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/tool-response" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"responses": [{"tool_call_id": "call_abc123", "role": "tool", "content": {"latitude": 40.71, "longitude": -74.0}}]}'
```

### Response

```json
{
  "success": true,
  "data": {
    "chatUid": "550e8400-e29b-41d4-a716-446655440000",
    "message": "Tool responses received, processing continues"
  }
}
```

Follow the stream or poll realtime for the rest of the turn. A response sent
after the live state expired still resumes the turn, as long as it answers a
call the stored conversation left open.

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | No live state and no response matches an open tool call of the conversation |
| 404 | Assistant specialization not found |

---

## Approve or Reject Tool Calls

When a backend tool requires approval, the run stops with status
`waiting_for_user_action` and lists the calls in `pendingToolApprovals` (each
with `toolCallId`, `toolServerId`, `toolServerName`, `toolName`, `arguments`,
`categoryIds`, `categories`). Decide **every** pending call in one request:
approved calls execute once, rejected calls resume with a rejection result.

```
POST /api/v1/assistants/:identifier/chats/:chatUid/tool-approvals
```

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `decisions` | object[] | Yes | `[{ toolCallId: string, approved: boolean }]`, exactly one per pending call, no duplicates |

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/tool-approvals" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"decisions": [{"toolCallId": "call_abc123", "approved": true}]}'
```

### Response

`{ "success": true, "data": { "chatUid": "…", "message": "Tool approval decisions received" } }`.
The run continues in the background; follow the stream or poll realtime.

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | `decisions` missing or empty, an entry without a string `toolCallId` or a boolean `approved`, or duplicated ids |
| 404 | Assistant specialization not found |
| 409 | No pending approvals, a pending call without a decision (or a decision for an unknown call), or the approvals were already resolved |

---

## Answer MCP Input Requests

An MCP server can ask the user for input in the middle of a tool call
(elicitation). The run stops with status `waiting_for_user_action` and lists
the requests in `pendingMcpElicitations` (each with `id`, `toolCallId`,
`toolName`, `mode` (`form` or `url`), `message`, `requestedSchema` for forms and
`url` for URL mode). Answer **every** pending request in one call.

```
POST /api/v1/assistants/:identifier/chats/:chatUid/mcp-elicitations
```

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `decisions` | object[] | Yes | `[{ id: string, action: "accept" \| "decline" \| "cancel", content?: object }]`, one per pending request. `content` is only read on `accept`: a flat object of `string`, `number`, `boolean` or `string[]` values that must satisfy the request's `requestedSchema` |

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/mcp-elicitations" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"decisions": [{"id": "elicit-1", "action": "accept", "content": {"email": "jane@example.com"}}]}'
```

### Response

`{ "success": true, "data": { "chatUid": "…", "message": "MCP elicitation decisions received" } }`.
The decisions are validated before this answer; the tool call then resumes in
the background.

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | `decisions` missing or empty, an invalid `action`, a non-object `content` on `accept`, duplicated ids, or `content` that does not match `requestedSchema` |
| 404 | Assistant specialization not found |
| 409 | No pending MCP elicitations, or not exactly one decision per pending request |

---

## Compact a Conversation

Folds the older part of an idle conversation into a persisted checkpoint (a
summary plus the identifiers, paths, URLs and keys extracted from it), keeping
the recent turns and the original transcript. Runs even when automatic
compaction (`contextManagement.compaction`) is disabled.

```
POST /api/v1/assistants/:identifier/chats/:chatUid/compact
```

No request body.

### Response

```json
{
  "success": true,
  "data": {
    "compacted": true,
    "checkpoint": { "...": "the new compaction checkpoint" }
  }
}
```

When there is nothing to compact, `compacted` is `false` and `reason` is one of
`disabled`, `empty`, `below-threshold`, `tail-covers-everything`,
`nothing-new`, `not-worth-it` or `failed`.

### Error Responses

| Status | Description |
|--------|-------------|
| 404 | The conversation does not exist, belongs to another assistant, or (tenant session) to another tenant/subtenant |
| 409 | The conversation is not idle: still running or waiting, with queued messages, or already compacting |

---

## Search Messages in a Conversation

Substring search across the messages of one conversation. Returns the matching
messages by `messageUid` with a snippet.

```
GET /api/v1/assistants/:identifier/chats/:chatUid/search?q=invoice
```

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `q` | string | - | Search term (required; an empty `q` returns no results) |
| `tenantId` | string | - | Restrict to this tenant |
| `limit` | number | 20 | 1–100 |
| `offset` | number | 0 | Items to skip |

### Response

```json
{
  "success": true,
  "data": {
    "data": [
      {
        "messageUid": "9a2e…",
        "source": "chat",
        "conversationId": "550e8400-e29b-41d4-a716-446655440000",
        "role": "assistant",
        "partType": "text",
        "snippet": "…the invoice was sent on…",
        "occurredAt": 1705312203000,
        "assistantId": "…"
      }
    ],
    "pagination": { "total": 1, "limit": 20, "offset": 0, "hasMore": false }
  }
}
```

`partType` is `text`, `tool_call` or `tool_call_response`. When message search
is not enabled on the deployment the result is empty.

### Error Responses

| Status | Description |
|--------|-------------|
| 404 | Chat not found, or it belongs to another assistant |

---

## Pinned Messages

Any `user` or `assistant` message of a conversation can be pinned to keep it at
hand in a long chat. The pins are stored **on the conversation**, so every
client that opens it sees the same ones (`@devicai/ui` draws them as a bar above
the chat). A conversation keeps at most **50** pinned messages.

```
GET    /api/v1/assistants/:identifier/chats/:chatUid/pins
POST   /api/v1/assistants/:identifier/chats/:chatUid/pins
DELETE /api/v1/assistants/:identifier/chats/:chatUid/pins/:messageUid
```

### Request Body (POST)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `messageUid` | string | Yes | `uid` of the message in `chatContent`. A message of the run still in flight (only in the realtime history) can be pinned too |

### Response

All three endpoints answer with the whole list after the change, in the order
the messages appear in the conversation — not the order they were pinned — each
with the message attached:

```json
{
  "success": true,
  "data": {
    "chatUid": "550e8400-e29b-41d4-a716-446655440000",
    "maxPinnedMessages": 50,
    "pinnedMessages": [
      {
        "messageUid": "5b1d…",
        "role": "assistant",
        "pinnedAt": 1726650000000,
        "pinnedBy": "user-uid",
        "message": { "uid": "5b1d…", "role": "assistant", "content": { "message": "…" }, "timestamp": 1726649990000 }
      }
    ]
  }
}
```

`message` is `null` when the pinned message is no longer in the conversation;
such a pin comes last and can still be removed.

The chat history (`GET /chats/:chatUid`) also carries `pinnedMessages`, as
stored — `messageUid`, `role`, `pinnedAt`, `pinnedBy`, in the order they were
pinned and without the message.

### Behavior

- Pinning a message that is already pinned succeeds and changes nothing, and so
  does unpinning one that is not pinned — both are safe to retry.
- Pins are written atomically and apart from the message history, so a pin made
  while the assistant is answering is not lost when the run saves the
  conversation.
- With a tenant session, only the session's own conversations can be pinned.

### Error Responses

| Status | Description |
|--------|-------------|
| 400 | `messageUid` missing, the message is not a `user` or `assistant` message, or the conversation already keeps 50 pinned messages |
| 404 | Chat not found for this assistant, or the message is not in it |

### Example

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/pins" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"messageUid": "5b1d…"}'

curl -X DELETE "https://api.devic.ai/api/v1/assistants/my-assistant/chats/550e8400-e29b-41d4-a716-446655440000/pins/5b1d…" \
  -H "Authorization: Bearer devic-your-api-key"
```

---

## Get All Chat Histories with Filters

Retrieves a paginated list of chat histories across all assistants with optional filters.

```
POST /api/v1/assistants/chats
```

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `offset` | number | 0 | Number of items to skip |
| `limit` | number | 10 | Maximum items to return (max: 100) |
| `omitContent` | boolean | false | Exclude `chatContent` from the response. The value is not parsed: `omitContent=false` omits too |

### Request Body (Filters)

Send an empty JSON object `{}` if no filters are needed. All filters combine
with AND. Unknown fields are ignored.

| Field | Type | Description |
|-------|------|-------------|
| `assistantSpecializationIdentifier` | string | Only chats of this assistant |
| `name` | string | Exact conversation name |
| `archived` | boolean | Archived status |
| `llm` | string | Model the chat used |
| `createdAfter` | number | Created at or after this time (epoch **ms**) |
| `createdBefore` | number | Created at or before this time (epoch **ms**) |
| `minInputTokens` | number | At least this many input tokens |
| `minOutputTokens` | number | At least this many output tokens |
| `tenantId` | string | Tenant ID |
| `subtenantId` | string | Subtenant ID (matches `metadata.subtenantId`) |
| `metadata` | object | Each key matches `metadata.<key>` by equality, e.g. `{ "channel": "web" }` |
| `tags` | string[] | Chats having **any** of these tags |

### Example Request

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/chats?limit=20" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["support", "urgent"],
    "createdAfter": 1704067200000
  }'
```

### Response

Same shape as [List Chat Histories for Assistant](#list-chat-histories-for-assistant):
`{ histories, total, offset, limit }`, newest first.

---

## Get Unique Tags

Retrieves a list of all unique tags used across chat histories.

```
GET /api/v1/assistants/tags
```

### Response

```json
{
  "success": true,
  "data": ["support", "sales", "technical", "urgent", "feedback"]
}
```

---

## Provider and Model Options

When sending messages, you can specify custom providers and models:

### Supported Providers

- `open-ai` - OpenAI
- `anthropic` - Anthropic
- `google-gemini` - Google Gemini
- `deepseek` - DeepSeek
- `kimi` - Kimi
- `xai` - xAI

Any other value answers 400.

### Example with Custom Model

```bash
curl -X POST "https://api.devic.ai/api/v1/assistants/my-assistant/messages" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Write a haiku about programming",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6"
  }'
```

**Note:** The provider must be configured in your account settings before use. The model must be a known model (list them with `GET /api/v1/models`, see [conversation-options.md](conversation-options.md)) and belong to the specified provider.

---

## Message Buffering (Input Delay)

When integrating assistants with external chat platforms (WhatsApp, Telegram, etc.), users often send multiple short messages in quick succession. Without buffering, each message triggers an independent LLM call, producing fragmented responses and unnecessary costs.

The `inputDelayMs` field on an assistant configures a **debounce window**. When set, consecutive messages sent in async mode are accumulated in a buffer and merged into a single processing call after the delay expires.

### How It Works

1. A message arrives via `POST /:identifier/messages?async=true`
2. If the assistant has `inputDelayMs` configured, the message is buffered instead of processed immediately
3. The realtime status is set to `buffering`
4. Each new message within the delay window resets the timer
5. Once the timer expires (no new messages for `inputDelayMs` milliseconds), all buffered messages are merged and processed as one
6. Status transitions: `buffering` → `processing` → `completed`

### Merging Behavior

- **Text**: Messages are joined with newline (`\n`) in arrival order
- **Files**: All files from all buffered messages are flattened into a single array
- **Images**: Flattened the same way

### Configuration

Set `inputDelayMs` when creating or updating an assistant:

```bash
curl -X PATCH "https://api.devic.ai/api/v1/assistants/my-whatsapp-bot" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{ "inputDelayMs": 5000 }'
```

To disable buffering, set it to `0` or `null`.

### Constraints

- **Async mode only**: Buffering is ignored in synchronous mode
- **Range**: 500 – 30000 ms (not enforced by the API; stay within it)
- **Sending while a run is in flight**: with `messageQueueEnabled` on the assistant the message is queued (`willProcess: "next_turn"` or `"on_resume"`); without it the send answers `409` with `error: "CHAT_BUSY"`. The delay window itself (`buffering`) always accepts messages
- **Multi-instance safe**: Uses Redis distributed locks so only one instance processes the buffer

## Long-term Memory (`memory`)

The `memory` object on create/update configures the assistant's long-term
memory:

```json
{
  "memory": {
    "enabled": true,
    "mode": "both",
    "scope": "subtenant",
    "core": { "enabled": true, "proactive": false }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | boolean | Master switch |
| `graph` | boolean | `true` (default) distills a knowledge graph (facts + entities and relations); `false` stores standalone facts only |
| `inheritShared` | boolean | Also read memory stored at broader scope levels on recall (default `false`) |
| `mode` | string | `both` (default: automatic recall at conversation start + `search_memory` tool), `tools` (tool only), `inject` (recall only, legacy) |
| `scope` | string | Bucket level for reads and writes: `subtenant` (default), `tenant`, `assistant` or `client` (one workspace bucket shared by every entity at this level). Levels the conversation does not carry fall back to the next broader one |
| `owner` | string | Whose bucket family: `self` (default), `project` (shared by the project's entities that opt in) or `user` (follows the person across entities; runs without a person fall back to `self`). Ignored when `bucket` is set |
| `bucket` | object | Pin reads and writes to one bucket: `{ tenantId?, subtenantId?, entityId? }`, with `entityId` like `assistant:<identifier>`, `agent:<agentId>`, `project:<projectId>` or `user:<userUID>`. `{}` pins the global workspace bucket |
| `core` | object | Always-injected tier: `{ enabled?: boolean, proactive?: boolean }`. Independent of `enabled`; `proactive` gives the assistant the `update_core_memory` tool |

## Context Depth

On long conversations the full message history sent to the model grows on every turn, increasing latency and cost. The `contextManagement` object lets an assistant send only the most recent turns verbatim and replace older ones with a short, AI-generated summary of what happened.

```json
{
  "contextManagement": {
    "fullContextTurnDepth": 4,
    "alwaysIncludeUserMessages": false
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `fullContextTurnDepth` | number | Number of most-recent **turns** sent to the model in full. A turn is a user message and its whole assistant/tool response chain. Older turns are replaced by their summary plus a placeholder that tells the model it is a recap of a previous action. `0` or omitted disables compression (the whole history is sent verbatim — legacy behaviour). |
| `alwaysIncludeUserMessages` | boolean | When `true`, user messages are always sent in full even if their turn is outside the depth window; only assistant replies and tool interactions get summarized. |
| `compaction` | object | Opt-in compaction: when the context crosses a share of the model window, everything but the recent tail is folded once into a persisted checkpoint. `{ enabled?: boolean, triggerRatio?: number (0.1–0.95, default 0.75), triggerTokens?: number (absolute ceiling, replaces triggerRatio), keepRecentTurns?: number (default 3), keepRecentTokens?: number (default 20000), model?: { mode?: "primary" (default) \| "secondary" \| "custom", provider?, model? }, instructions?: string, preserveFacts?: boolean (default true), maxFacts?: number (default 80), maxCheckpointTokens?: number (values below ~400 are raised) }`. Compact on demand with [`POST …/compact`](#compact-a-conversation) |

### How It Works

1. The most recent `fullContextTurnDepth` turns are sent verbatim.
2. Every earlier turn is compacted: each message is replaced by its summary, prefixed to preserve authorship (e.g. *"[Summary of an earlier tool call you (the assistant) made]"*). `system`/`developer` (instruction) messages are **never** compacted.
3. Because the boundary always falls on a user message, tool-call / tool-response pairs are never split.

### Configuration

```bash
curl -X PATCH "https://api.devic.ai/api/v1/assistants/my-assistant" \
  -H "Authorization: Bearer devic-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{ "contextManagement": { "fullContextTurnDepth": 4, "alwaysIncludeUserMessages": true } }'
```

To disable, set `fullContextTurnDepth` to `0` or omit `contextManagement`.

### Notes

- Summarizing older turns changes the prompt prefix, which can reduce the reusable prompt cache on upcoming turns.
- Applies to both assistant conversations and agent threads that use this assistant/specialization.
