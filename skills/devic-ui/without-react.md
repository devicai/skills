# The same chat without `@devicai/ui`

For products the library does not fit: Vue, Angular, Svelte, pages made on the
server, React before 17, or a bundler that does not compile the library (webpack 4,
Create React App 4) and cannot be adjusted without touching the rest. Build the chat with what the product already uses and
talk to the API directly. Do not add or upgrade a framework only for this.

The library is the model to copy. Its published code is readable:

```bash
cd "$(mktemp -d)" && npm pack @devicai/ui && tar xzf devicai-ui-*.tgz && ls package/dist/esm
```

| Look at | For |
|---|---|
| `api/client.js`, `api/types.d.ts` | Endpoints and the shape of every message |
| `hooks/useDevicChat.js` | The life of a conversation: sending, following, stopping, errors |
| `hooks/useModelInterface.js` | Which tool calls the client owes an answer to |
| `components/ChatDrawer/`, `styles.css` | What it looks like, and its states |

## The protocol

Base `https://api.devic.ai`, header `Authorization: Bearer <token>`. Every answer
is `{ success, data }`.

1. **Send.** `POST /api/v1/assistants/:identifier/messages?async=true`

   ```json
   { "message": "…", "chatUid": "…", "tenantId": "…", "subtenantId": "…",
     "tools": [{ "type": "function", "function": { "name": "…", "description": "…", "parameters": {} } }] }
   ```

   `metadata` is optional: what the tool servers of the assistant read as
   `{{field}}`, for instance the credential of the signed-in user. It is saved
   with the conversation.

   Leave `chatUid` out of the first message and keep the one that comes back.
   Send `tools` with every message: they are the ones of the current screen.

2. **Follow.** `GET …/chats/:chatUid/realtime` every second, never faster than
   250 ms, or the `…/stream` endpoint (SSE). Each snapshot is the whole state:
   paint it, do not add to what there was.

   | `status` | What to do |
   |---|---|
   | `buffering`, `processing` | Go on. `streamingMessage` is the answer so far |
   | `waiting_for_tool_response` | Step 3 |
   | `handed_off`, `paused_for_resume` | Go on; it resumes on its own |
   | `waiting_for_user_action` | Show `pendingToolApprovals` and answer them |
   | `completed` | Stop, unless `queuedMessages` is more than 0 |
   | `limit_exceeded`, `error` | Stop and say it, with a way to try again |

3. **Screen tools.** Answer **every** call in `pendingToolCalls`. Often the field is
   not there: then they are the `tool_calls` of the last assistant message that
   have no answer yet, except those in `pendingAsyncToolCalls`. `function.arguments` may be a JSON
   string.

   `POST …/chats/:chatUid/tool-response`

   ```json
   { "responses": [{ "tool_call_id": "call_…", "role": "tool", "content": { "applied": true } }] }
   ```

   A tool that fails, or that this screen no longer has, is answered with
   `{ "error": "…" }`. Without an answer the conversation stays blocked. Run each
   call once, by its id: the same snapshot comes back several times. Then go on
   following.

4. **Stop.** `POST …/chats/:chatUid/stop`.

## What it has to have

- A drawer that opens and closes without losing the conversation, and that does
  not unmount as the user changes screen.
- The answer as it is written, the tool in progress with a name people
  understand, and one sign of activity at a time.
- Markdown, with the HTML it may bring escaped or sanitised.
- Suggested questions, new conversation, stop, and errors that can be read.
- Keyboard, focus, screen reader labels and small screens.
- Not shown: messages of role `tool`, the arguments of the calls, or the
  instructions of the assistant.

## Credentials

The same as with the library: a tenant session minted by the server of the
product ([tenant-sessions.md](tenant-sessions.md)). When it expires, ask for
another and repeat the request. A key in the browser (type *Devic UI (Frontend)*,
with allowed domains) is only for a demonstration on your own machine.
