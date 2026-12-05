# Folio AI on Claude

**Folio AI can run on Cursor or on Claude through an Anthropic API key. You choose the model in the assistant panel; whoever owns the key pays.** Folio adds no markup and does not resell AI. This page needs Folio 0.4.5 or later. Since 0.4.8 MiniMax and any OpenAI-compatible endpoint (OpenRouter, Ollama, vLLM, LM Studio, the OpenAI API) work too: see [Folio AI Models and Hardened Mode](Folio-AI-Models-and-Hardened-Mode).

## What can be connected

| Provider | You connect | Billing | Models |
|---|---|---|---|
| **Cursor** | A Cursor API key | Your Cursor plan | The Cursor catalogue, or **Auto** |
| **Claude** | An Anthropic API key | Anthropic, by API usage | Claude Opus 5.5, Sonnet 5.5, Haiku 5.5 |

Setups that already use Cursor keep working as before. The model picker groups models by provider.

A Claude subscription (a Claude Pro or Max login) cannot be used. Folio needs an Anthropic API key, which is billed separately by usage.

## Who sets what, and where

Claude keys work the way Cursor keys do. A run uses the first key that exists, in this order:

1. **Personal key**: each person adds their own in **Settings**, section **Folio AI**.
2. **Space key**: a space administrator sets it in the space menu, **Folio AI key**.
3. **Instance key**: an instance administrator sets it on the **Shared key** tab of Assistant analytics, and can turn personal keys off (**Allow members to use their own personal keys**).
4. **Environment**: `ANTHROPIC_API_KEY` in the server `.env`.

Keys are stored encrypted with `FOLIO_SECRET` and are not shown again after saving.

## Public sites

Visitors of a [public site](Publish-a-Public-Website) have no key of their own. Their questions use Cursor when it resolves, otherwise a shared Claude, MiniMax or OpenAI-compatible connection of the space, the instance or the environment. A personal key is never used there.

## Limits

- **Memory between turns.** Claude remembers only the text of earlier messages in a conversation, not the results that tools returned earlier. If a follow-up depends on a page the assistant read in a previous turn, it may need to read it again. Cursor keeps its own checkpoint, as before.
- **Your pages go to the provider.** A reply is produced by the selected provider, so the pages the assistant reads go to that provider.
- Everything else about Folio AI is the same on every provider: Ask and Agent modes, the same tools, and rights that never exceed those of the person asking. See [Set Up Folio AI](Set-Up-Folio-AI).
- Without any key, the rest of Folio works as usual.

## See also

[Set Up Folio AI](Set-Up-Folio-AI) · [Connect AI Agents](Connect-AI-Agents) · [Publish a Public Website](Publish-a-Public-Website) · [Limitations](https://github.com/evergreen-it-dev/folio/blob/main/docs/LIMITATIONS.md)
