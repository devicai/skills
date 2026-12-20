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

## The steps

0. **See whether `@devicai/ui` fits**, before proposing: React 17 or later, and
   compile it with the product's own tools in a temporary copy: the version of
   React does not say it all. If it does not fit, the chat is built with what the
   product uses, against the API, replicating the library: `without-react.md` in
   the `devic-ui` skill. No framework is added or upgraded for this.
1. **Find the use case in the code.** You can point at the screen and its file,
   at the function that already does the action, and at where the answers come
   from. Without those three it is not a real one.
   Look also at whether the API of the product (a tool server that uses the
   credential of the signed-in user, sent as metadata) or up to 3 connected apps
   (`tenantIntegrations`) would help. Propose them as optional, or say why not.
2. **Propose it and wait for a yes.** Use case, where it is, what changes in the
   product file by file, what is created in Devic, and the API key they have to
   create. Nothing is created or changed before the yes.
3. **Configure it with the CLI.** Documents, skill, assistant, and a test with a
   question it can answer and one it cannot. Then `devic onboarding finish`.
4. **Put it in the product, on a branch.** The chat (skill `devic-ui`) and one to
   three screen tools that call functions the product already has. Only the front
   changes: no endpoint and no server.
5. **Show it.** The product running, the address to open, the exact words to
   write, what changed and what is left before production.

## The key

For this demonstration the chat uses an API key in the browser: type **Devic UI
(Frontend)**, mode **Open**, with the local address of the product as its only
allowed domain. The user creates it and puts it in the front's local environment
file, the one git ignores. Without that variable the chat is not shown.

It is not for production: whoever opens the page could say they are another
customer. Before that, their server opens a signed tenant session and
`getTenantSession` replaces `apiKey` (`tenant-sessions.md` in `devic-ui`).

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

- The API key in the repository, in the conversation or in a build that other
  people open. You do not open the file that holds it.
- A credential written in a tool server. It says `{{userToken}}`, and the chat
  sends the one of each user. In the demonstration, only development users: the
  metadata is saved with the conversation.
- Source code, secrets or customer data sent to Devic. Only product documentation
  and texts you write.
- Saying that it works without having seen it work.
- Merging, pushing or deploying without being asked.

The account's free credit pays for the model and includes only Claude Haiku 5.5
and Claude Sonnet 5.5.
