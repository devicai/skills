---
name: devic-copilot-onboarding
description: "Add a first Devic copilot to the product in the user's repository: find a real use case in the code, propose how to implement it, configure the assistant with the Devic CLI, integrate it with @devicai/ui on a branch and show it working in the product. Use when the user pastes the onboarding prompt from Devic, or asks you to add an AI assistant or copilot to their product with Devic."
---

# First Devic copilot, inside the user's product

The result is a copilot that the user tries **in their own product**, running on
their machine, doing something real on one of its screens. Everything happens in
your conversation with them; they do not need to follow it in Devic.

## Start

```bash
devic --version || npm install -g @devicai/cli     # needs 0.33.0 or later
devic auth login                                    # opens the browser; skip it if `devic auth status` is fine
devic onboarding start --agent-name "Claude Code"   # your own name
```

If the prompt names an environment (`DEVIC_BASE_URL`, `--frontend-url`), use it
in every command. The user must be an administrator of the account.

`start` prints the whole procedure, with the formats: **those instructions win
over this page** if they differ. `devic onboarding instructions` prints them again.

## The five steps

1. **Find the use case in the code.** You can point at the screen and its file,
   at the function that already does the action, and at where the answers come
   from. Without those three it is not a real one.
2. **Propose it and wait for a yes.** Use case, where it is, what changes in the
   product file by file, what is created in Devic, and the API key they have to
   create. Nothing is created or changed before the yes.
3. **Configure it with the CLI.** Documents, skill, assistant, and a test with a
   question it can answer and one it cannot. Then `devic onboarding finish`.
4. **Put it in the product, on a branch.** Skill `devic-ui`: the chat, one to
   three screen tools that call functions the product already has, and a server
   endpoint that opens a tenant session.
5. **Show it.** The product running, the address to open, the exact words to
   write, what changed and what it does not do yet.

## Finding a good one

| In the code | What the copilot can do |
|---|---|
| A long form with domain vocabulary and many validations | Explain the fields, fill them in from what the user says, say what is missing before sending |
| A list with filters nobody combines | Find the records from a sentence and leave the filter applied |
| A record that goes through states, with rules | Say why it is blocked and move it to the next state |
| An import or an upload that fails often | Read the file or the image and say what to correct |
| Settings spread over several screens | Take the user to the right one and propose the values |

Good signs: error messages that need an explanation, tooltips, support texts,
comments such as "users get this wrong". Bad signs: an action that cannot be
undone, a screen few people open, data the page does not have.

## What never happens

- The API key in the browser, in the repository or in the conversation. The user
  puts it in the server's environment file and you do not open that file.
- Source code, secrets or customer data sent to Devic. Only product documentation
  and texts you write.
- The tenant taken from the request. It comes from the user's session on their server.
- Saying that it works without having seen it work.
- Merging, pushing or deploying without being asked.

The account's free credit pays for the model and includes only Claude Haiku 5.5
and Claude Sonnet 5.5.
