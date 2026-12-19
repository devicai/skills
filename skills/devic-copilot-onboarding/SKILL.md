---
name: devic-copilot-onboarding
description: "Build a company's first Devic copilot from the repository of its product: understand the product, choose what would help its users most, write the documents, create and test the assistant with the Devic CLI (devic onboarding) while the user watches the progress in Devic, and then propose how to embed it with @devicai/ui. Use when the user pastes the onboarding prompt from Devic, or asks you to add an AI assistant or copilot to their product with Devic."
---

# First Devic copilot, from the user's repository

You leave a working assistant **for the users of the product in this
repository**, and then a plan to place it in that product. The user follows
each step at `https://app.devic.ai/onboarding`.

What goes to Devic: documentation and texts you write. What stays here: source
code, secrets, environment files and customer data.

## 1. CLI and login

```bash
devic --version || npm install -g @devicai/cli     # needs 0.33.0 or later
devic auth status
devic auth login                                    # opens the browser
```

If the prompt names an environment (`DEVIC_BASE_URL`, `--frontend-url`), use it
in every command. The user must be an administrator of the account.

## 2. Start, and follow what it prints

```bash
devic onboarding start --agent-name "Claude Code"
```

It prints examples of use cases, the steps and formats: **those instructions win
over this page** if they differ. `devic onboarding status` shows what is done;
`devic onboarding instructions` prints them again.

## 3. Understand the product before choosing

Read, in this order, until you can say who uses the product and where they get
stuck:

1. README, `docs/`, help content, changelog.
2. Routes and menus: they are the list of things a user can do.
3. Forms: labels, validations and error messages. Long forms with domain
   vocabulary are good candidates for a copilot that explains and fills them in.
4. Uploads: if users work with images, contracts, invoices or reports, the
   copilot can read them (`--uploads images` or `--uploads documents`).
5. Support texts, FAQs and empty states.

Define **one** use case for this product, in its own words: the one a user would
notice on the first day. The printed examples are only a reference. Publish
the company and the choice early, so the user can correct you.

## 4. Write its knowledge

- 2 to 5 documents, each about one subject, with a name a user would recognise.
- Write what the user of the product sees: names of screens, buttons and
  fields exactly as they appear. No internals, endpoints or code.
- Do not invent. If the repository does not say it, leave it out.

```bash
devic documents create --name "Creating an invoice" --from-file invoice.md
```

## 5. Create it and test it

```bash
devic assistants create --from-json assistant.json
devic documents attach <documentId> --target-type assistant --target-id <assistant _id>
devic assistants chat <identifier> -m "A real question of a user"
```

Test a question whose answer is in the documents and one that is not: it must
say it does not know. Correct with `devic assistants update`, never by creating
another assistant. Then `devic onboarding finish`.

The account's free credit pays for the model and includes only Claude Haiku 5.5
and Claude Sonnet 5.5.

## 6. Propose where it goes in the product

Show the plan and **wait for a yes before changing code**:

- The screen it appears on and why, and whether it is a drawer or inline.
- `ChatDrawer` from `@devicai/ui` (skill `devic-ui`), with the product's colour
  and language, and two or three suggested questions.
- What it can read from the screen: a client-side tool (`modelInterfaceTools`)
  that returns the visible fields, without personal data that is not needed.
- **Credentials**: the browser never gets an API key. The product's backend
  keeps it and gives each signed-in user a tenant session (skill `devic-api`,
  tenant sessions). The user creates the key in Devic and stores it themselves.

After the yes, make the change on a branch, run the product and check one
question end to end.
