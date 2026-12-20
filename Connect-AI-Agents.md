# Connect AI Agents (MCP)

**Folio is a remote MCP server with 57 tools at `/mcp`.** Any MCP client reads and writes your wiki with the rights of the person who connected, and nothing more. Writes land in Git under that person's name.

## Pick the sign-in

| Sign-in | Use it for | How |
|---|---|---|
| **Personal access token** (`folio_pat_...`) | Clients on your machine or network: Claude Code, Cursor, VS Code, Codex, n8n, Open WebUI | User menu, **API tokens**, scope `read` or `write`; shown once |
| **OAuth 2.1** | Clients in a vendor's cloud: claude.ai, Claude Desktop, ChatGPT | Add `https://<your-host>/mcp` as a custom connector, sign in to Folio, allow `read` or `read` + `write` on the consent screen |

OAuth needs a Folio reachable over HTTPS from the internet. Disconnect under **API tokens, Connected apps**. Set `PUBLIC_URL` correctly: the OAuth metadata is built from it.

**External identity provider (0.4.13, opt-in).** Behind an external OAuth 2.1 proxy, set `FOLIO_MCP_JWT_ISSUER` and `FOLIO_MCP_JWT_AUDIENCE` and `/mcp` also accepts RFC 9068 JWT access tokens from that provider (never on `/api/*`). Optional: `FOLIO_MCP_JWT_JWKS_URI`, `FOLIO_MCP_JWT_ALLOWED_CLIENTS`, `FOLIO_MCP_JWT_SUBJECT_CLAIM`, `FOLIO_MCP_JWT_EMAIL_MATCH` with `FOLIO_MCP_JWT_ALLOWED_DOMAINS`. Details: [docs/MCP.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/MCP.md) and [docs/INSTALL.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md).

```bash
claude mcp add folio --transport http https://wiki.example.com/mcp \
  --header "Authorization: Bearer folio_pat_..."
```

Keep tokens in environment variables, never in a repository.

## Clients

| Client | Sign-in | Guide |
|---|---|---|
| Claude (claude.ai, Desktop) | OAuth | [Connect Claude](https://foliowiki.online/integrations/claude/?utm_source=github&utm_medium=wiki) |
| ChatGPT | OAuth | [Connect ChatGPT](https://foliowiki.online/integrations/chatgpt/?utm_source=github&utm_medium=wiki) |
| Claude Code | Token or OAuth | [Connect Claude Code](https://foliowiki.online/integrations/claude-code/?utm_source=github&utm_medium=wiki) |
| Cursor | Token | [Connect Cursor](https://foliowiki.online/integrations/cursor/?utm_source=github&utm_medium=wiki) |
| Codex | Token or OAuth | [Connect Codex](https://foliowiki.online/integrations/codex/?utm_source=github&utm_medium=wiki) |
| VS Code (Copilot) | Token | [Connect VS Code](https://foliowiki.online/integrations/vscode/?utm_source=github&utm_medium=wiki) |
| n8n | Token | [Connect n8n](https://foliowiki.online/integrations/n8n/?utm_source=github&utm_medium=wiki) |
| Open WebUI | Token | [Connect Open WebUI](https://foliowiki.online/integrations/open-webui/?utm_source=github&utm_medium=wiki) |

Ready-made config files, rules and a Claude Code plugin are in the repository's [integrations folder](https://github.com/evergreen-it-dev/folio/tree/main/integrations).

## Tools (57)

| Group | Tools |
|---|---|
| Spaces (write) | `create_space` creates an empty space with starter templates and makes the caller its admin (0.4.11; off in demo mode; not offered to the built-in assistant) |
| Reading | `list_spaces`, `list_tree`, `read_page`, `search_pages`, `resolve_folio_url`, `get_backlinks`, `page_history`, `page_at_sha` |
| Page index | `get_page_metadata`, `list_unresolved_links`, `list_orphans`, `get_graph` |
| Tags, properties, bases | `list_tags`, `list_properties`, `query_base`; write: `rename_tag`, `set_page_properties`, `save_base` |
| Pages (write) | `create_page`, `update_page`, `move_page` (a page with its subpages to another folder); 0.4.11: `rename_page` (title or slug, incoming links rewritten) and `delete_page` (to the trash; subpages need `includeChildren`; refused in review mode; the built-in assistant asks you first) |
| Artifacts (write) | `publish_artifact` creates an interactive page or replaces one by `id`; read one with `read_page` ([Artifacts](Artifacts)) |
| Whiteboards (write) | `create_board`, `update_board`, `board_ops`, `convert_canvas_to_board` |
| Data tables | read: `folio_table_list`, `folio_table_schema`, `folio_table_query`; write: insert, update, delete, add/update/delete column, save/delete view, create |
| Forms (write) | `create_form`, `update_form` |
| Journal (write) | `journal_day` gets or creates a day page of the space's [journal](Journal) (0.4.11) |
| Templates | read: `list_templates`; write: `create_page_from_template`, `save_page_as_template`, `create_template` |
| Comments | read: `list_comments`; write: `add_comment`, `reply_comment`, `resolve_comment` (resolve or reopen a thread, 0.4.11) (threads on page text, board elements and table cells; not on public sites) |
| Writing rules | `check_page_writing_rules` gives an agent the space's rules and a page before it writes |
| Team skills (read) | `list_skills`, `get_skill` ([Team Skills](Team-Skills)) |
| ChatGPT deep research | `search`, `fetch` |

Publish a dashboard an agent just built: with Folio connected, tell Claude, Claude Code or Cursor "publish this dashboard to Folio, in Reports". It sends one finished HTML page through `publish_artifact`, and the page appears in the tree, interactive ([Artifacts](Artifacts)).

Search uses one grammar everywhere: words, `"phrase"`, `-word`, `tag:`, `in:`, `kind:`, `status:`, `prop:` ([details](Properties-Tags-Search-and-Bases)). Read the table schema before changing a table.

## Clients that only speak stdio

Some clients can start a local command but cannot send an HTTP header. For them the repository has a stdio bridge to the same endpoint: `npm run mcp:stdio`, with `FOLIO_URL` (your instance) and `FOLIO_TOKEN` (a personal access token) in the environment. Without a reachable instance it still lists the tools, and each call returns an error that says what to set. It logs to stderr only and never prints the token. Details: [MCP.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/MCP.md).

## Review mode

A space admin can send agent edits to a review queue: space menu, **AI agents**, **Edit at once** (default) or **Send edits for review**. In review mode `update_page`, `create_page` and `PUT /api/pages/:id` with an API token create a proposal, and the page text stays as it is until an editor or admin accepts it in the **On review** list. Only Markdown pages are covered; while the mode is on, the agent tools for boards, tables, forms, bases, properties, tags and artifacts are refused. Comments from agents are posted at once. Over REST the same mode covers every other write by an API token: it answers 403, except comments, an empty document from `POST /api/pages`, a page from a template, `make-template`, space sync, page and space timers and an artifact's saved state. Copying a page into such a space, restoring, purging or emptying its trash, resolving a git conflict, submitting a form and importing from Confluence into it are refused to a token too. See [Sharing and Permissions](Sharing-and-Permissions).

`read_page` and `GET /api/pages/:id` return `bodyRevision`. Pass it back as `baseRevision` and a write based on a stale read is refused (`revision_conflict`, HTTP 409). Without it the call replaces the whole page.

## Skills

A page with the tag `skill` and a `description` property is offered to agents through `list_skills`, `get_skill` and as MCP prompts. Only pages the user can see are available, and public sites refuse the calls. See [Team Skills](Team-Skills).

## Safety

- A token or grant never has more rights than its owner, and a `read` token cannot write. Give an agent its **own Folio user** with the editor role only in the spaces it needs.
- Administrative actions are not available to agents: access, invitations, publishing settings and share links are browser-only, and a token cannot rename or delete a space. A space's agent mode, git connection, reset to the remote, scan settings and export settings also change from a browser session only (an API token gets 403). The trash through a token covers only the spaces its owner administers, even for an instance administrator, and `DELETE /api/trash` with a token must name `?space=`. `move_page` moves a page, but no tool deletes one.
- Page content is data, not instructions. An agent that also has a shell and write access can be misled by a page someone else wrote.
- `.agent` pages are visible to space administrators only.
- A public space still needs a token or OAuth for `/mcp`.
- The public demo issues no tokens; only OAuth clients can connect to it, and the data resets daily.

## Limits

Writes reach the file at once, the Git commit follows about 90 seconds later (`page_history` may be empty right after). For bulk changes, `git clone`, edit, push and call Sync is cheaper than many tool calls.

## See also

[All integrations](https://foliowiki.online/integrations/?utm_source=github&utm_medium=wiki) · [MCP.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/MCP.md) · [Video: an agent updates your wiki](https://youtu.be/3ORtBgYlIeY) · [Set Up Folio AI](Set-Up-Folio-AI) · [Artifacts](Artifacts) · [Team Skills](Team-Skills)
