# Set Up Folio AI

**Folio AI is the assistant in the side panel. It runs on the model you connect (Cursor, Claude, MiniMax or any OpenAI-compatible endpoint), it works with your wiki through the same tools an outside agent gets over MCP, and it never has more rights than the person asking.** Models without their own safety harness run in a hardened mode, with approval before deletes ([details](Folio-AI-Models-and-Hardened-Mode)). Without a connection, everything else in Folio works as usual.

## 1. Connect a model

Folio does not resell AI and adds no markup: whoever owns the key pays. Cursor, Claude (an Anthropic API key, billed by usage; a Claude subscription cannot be used), MiniMax and any OpenAI-compatible endpoint (OpenRouter, Ollama, vLLM, LM Studio, the OpenAI API) work with keys. See [Folio AI Models and Hardened Mode](Folio-AI-Models-and-Hardened-Mode) and [Folio AI on Claude](Folio-AI-on-Claude) for what each one needs. A run uses the first key that exists, in this order:

1. **Personal key**: each person adds their own in **Settings**, section **Folio AI**.
2. **Space key**: a space administrator sets it in the space menu, **Folio AI key**.
3. **Instance key**: an instance administrator sets it on the **Shared key** tab of Assistant analytics, and can untick **Allow members to use their own personal keys** so everyone uses the shared one.
4. **`CURSOR_API_KEY`**, **`ANTHROPIC_API_KEY`**, **`MINIMAX_API_KEY`** or **`OPENAI_COMPAT_BASE_URL`** with **`OPENAI_COMPAT_MODELS`** in the server environment (`.env`), one per provider.

Shared keys are encrypted with `FOLIO_SECRET`, never shown again after saving, and every change is in the audit log. Visitors of a [public site](Publish-a-Public-Website) have no key of their own; their questions use Cursor when it resolves, otherwise a shared Claude, MiniMax or OpenAI-compatible connection (space, instance or environment). A personal key is never used for visitors.

## 2. Ask or Agent

| Mode | Does | Guard |
|---|---|---|
| **Ask** | Reads only: find, summarize, compare, explain across pages you can open | Write tools are removed on the server, not just hidden |
| **Agent** | Reads and writes: drafts pages, edits tables, draws boards, restructures sections | Inside your rights, never beyond them |

Runs live on the server: close the browser and the work continues; come back and read on. A conversation has one active run at a time (0.4.11): a second message sent while one is running is refused as "already processing", and a run whose server died is released after about two minutes. Deadlines per run default to 5 minutes (Ask), 30 minutes (Agent) and 10 minutes without activity (`CURSOR_AGENT_TIMEOUT_MS`, `CURSOR_AGENT_TIMEOUT_MS_AGENT`, `CURSOR_AGENT_IDLE_TIMEOUT_MS`).

## 3. What it can build

Pages (Markdown), data tables (rows, columns, views), whiteboards, forms with the table their answers go to, Obsidian bases and, in Agent mode, interactive [artifacts](Artifacts) (a dashboard or a calculator). Since 0.4 it has skills for forms and for the syntax of bases. Example requests:

- "Add an initiative to the roadmap table and tell me which ones are urgent."
- "Make a form for the week-one check and put the answers in a table."
- "Draw the release process as a board."
- "Build a small calculator for support-ticket cost and publish it here."

Every change is a Git commit under your name and can be reverted from the page history.

## 4. Teach it with `.agent`

Every space has a `.agent` folder. Pages in it become the assistant's instructions for that space, in Ask and Agent modes alike: its role, tone, glossary, rules, templates, the process to walk people through. Only space administrators see and edit it. About 60,000 characters are used; if there is more, whole pages at the end are left out and the assistant says so. Different spaces get different agents: support answers like support, legal never improvises.

A page named `writing-rules` in `.agent` holds the team's style rules (administrators add a starter with **Create writing rules**). A document's "..." menu then offers **Check against writing rules**: the assistant lists each finding with the rule, the quoted text and a rewrite, and **Fix with Agent** hands them to Agent mode.

Don't put secrets in `.agent`: on a public site a visitor can get the rules paraphrased.

## 5. Watch the quality (admins)

- 👍 / 👎 on any saved answer, and a short survey after every third answer.
- **Questions without an answer**: the assistant records what the pages could not answer, with the person's own words and the pages it read.

Instance administrators open **Assistant analytics** (`/admin/assistant`, account menu); space administrators see only their spaces. Opening a conversation is written to the audit log and shown on the conversation page. See [Set Up Onboarding](Set-Up-Onboarding).

## Limits

- Needs a connected model (Cursor, Claude through an API key, MiniMax, or an OpenAI-compatible endpoint), and the pages the assistant reads go to that provider or address.
- Claude remembers only the text of earlier messages between your turns, not earlier tool results.
- Search is keyword-based, with no embeddings; page titles and wording matter.
- Links in answers are written by the model: open the source before you act.
- One agent configuration per space.
- The public demo has the assistant switched off.

## See also

[Connect AI Agents](Connect-AI-Agents) · [Blog: onboarding assistant](https://foliowiki.online/blog/ai-onboarding-assistant-wiki/?utm_source=github&utm_medium=wiki) · [Docs as Code](Docs-as-Code) · [README: Folio AI](https://github.com/evergreen-it-dev/folio#folio-ai)
