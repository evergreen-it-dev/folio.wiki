# Folio Wiki

**Folio is a team wiki whose source of truth is a Git repository.** People write in the browser, together, in real time. AI agents read and write the same pages. Documents, data tables, whiteboards, forms, interactive artifacts from your AI agents and files live in one tree, and every page is a plain file you can open in any editor. Folio is open source (MIT) and self-hosted: one `docker compose up -d` starts it.

This wiki is the practical guide for teams adopting it. For the full reference see the [docs in the repository](https://github.com/evergreen-it-dev/folio/tree/main/docs); for the product overview see [foliowiki.online](https://foliowiki.online/?utm_source=github&utm_medium=wiki).

## What's new in 0.4.14

Security release; two migrations (076 and 077) run on start.

- **Kanban layout for table views:** a view of a data table can be switched from the grid to a Kanban board grouped by a status or single-select column ([Data Tables and Forms](Data-Tables-and-Forms)). By Damien Degois ([@babs](https://github.com/babs), [#85](https://github.com/evergreen-it-dev/folio/pull/85)).
- **Restricted pages stay off Git:** they live only on the Folio server and are never pushed to a space's git remote; only an instance administrator connects a space to git ([Docs as Code](Docs-as-Code)).
- **Space ZIP export is for space administrators**, leaves out pages the exporter cannot read, and is audited ([Sharing and Permissions](Sharing-and-Permissions)).
- Page restrictions now survive a page leaving the index, and git conflict resolution respects page access. Fixes for GHSA-hpw7-245x-2g7p and GHSA-f4q8-h67h-x5r2, reported by Damien Degois.

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md). Release: [v0.4.14](https://github.com/evergreen-it-dev/folio/releases/tag/v0.4.14).

## Earlier: 0.4.13

- **External OIDC tokens on `/mcp` (opt-in):** set `FOLIO_MCP_JWT_ISSUER` and `FOLIO_MCP_JWT_AUDIENCE` and `/mcp` also accepts RFC 9068 JWT access tokens from an external identity provider, for deployments behind an external OAuth 2.1 proxy. Tokens are verified against the issuer's JWKS, work on `/mcp` only (never `/api/*`), map to existing users, and a `read` scope cannot write ([Connect AI Agents](Connect-AI-Agents)). By Damien Degois ([@babs](https://github.com/babs), [#81](https://github.com/evergreen-it-dev/folio/pull/81), closes [#80](https://github.com/evergreen-it-dev/folio/issues/80)).
- **Upgrading:** off by default and no migrations; nothing changes unless you set the `FOLIO_MCP_JWT_*` variables.

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md). Release: [v0.4.13](https://github.com/evergreen-it-dev/folio/releases/tag/v0.4.13).

## Earlier: 0.4.12

- Personal settings moved under **Account** in the user menu; people with no role in a space or on a page get `404` instead of `403` ([Sharing and Permissions](Sharing-and-Permissions)); ordered saves of pages and data tables with a 60-second database query timeout; safer sync; form submit requires access to the form's page. Two migrations (074 and 075).

Release: [v0.4.12](https://github.com/evergreen-it-dev/folio/releases/tag/v0.4.12).

## Earlier: 0.4.11

- **Journal (daily notes):** a space administrator turns it on in the space menu, **Journal…**. The sidebar then shows **Today**, which opens or creates today's page (`<folder>/YYYY-MM-DD.md`, optionally from a template), and a month calendar of the days that have a page. Agents use the new MCP tool `journal_day` ([Journal](Journal), [Connect AI Agents](Connect-AI-Agents)). Requested in [#67](https://github.com/evergreen-it-dev/folio/issues/67).
- **Default mode for new pages:** a page made by hand can open in Reading, Live edit or Source. Set the instance default with `FOLIO_NEW_PAGE_MODE` (`reading`, `live` or `source`; `reading` when unset); a space administrator can override it in the space menu, **Default mode for new pages…**. In Live edit and Source the new page opens with its title selected ([Getting Started](Getting-Started)). Based on [#55](https://github.com/evergreen-it-dev/folio/pull/55) by Marek ([@marekhanzlik](https://github.com/marekhanzlik)).
- **Mermaid diagrams: zoom, pan and full screen.** In Reading mode and Live edit, zoom with Ctrl/⌘ + wheel, pinch or the toolbar, drag to pan, copy the source, open a full-screen viewer (Escape closes it). The toolbar stays on touch screens and is not printed. By Damien Degois ([@babs](https://github.com/babs), [#71](https://github.com/evergreen-it-dev/folio/pull/71)).
- **Four new MCP tools (57 in all):** `delete_page`, `rename_page`, `create_space` and `resolve_comment` ([Connect AI Agents](Connect-AI-Agents)). By Damien Degois ([#74](https://github.com/evergreen-it-dev/folio/pull/74), closes [#73](https://github.com/evergreen-it-dev/folio/issues/73)).
- **Faster start after a scan:** a scan that stamps ids into files records their new mtime and size and commits the ids at once as Folio, found by Damien's benchmark in [#39](https://github.com/evergreen-it-dev/folio/issues/39).
- **One active assistant run per conversation:** two messages sent into one Folio AI conversation at the same moment no longer start two runs; the second is refused as "already processing". A message and its run are saved together, and a run whose server died is released after about two minutes ([Set Up Folio AI](Set-Up-Folio-AI)).
- **Upgrading:** back up first; three new migrations (071 to 073) run on start. A new page keeps opening in Reading unless you set the mode.

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md).

## Earlier: 0.4.10

- **Replace access token (git):** in the space menu, space administrators set a new https token for a space that already has a repository, so an expired token can be rotated and a space restored as `<slug>-restored` can sync with a private remote again. Folio checks with a dry-run push, which writes nothing, that the token can push before it saves it; browser session only ([Docs as Code](Docs-as-Code)). Contributed by Damien Degois ([@babs](https://github.com/babs), [#64](https://github.com/evergreen-it-dev/folio/pull/64)).
- **Safer git authentication:** a remote that redirects to another host no longer receives the token, Git's own credential helpers no longer see Folio's tokens, and a repository URL with a username or password is no longer shown to the space's members or written into errors.
- **Shared and public pages:** the outline panel (table of contents by heading level, Notes and TODO) is there too ([Sharing and Permissions](Sharing-and-Permissions), [Publish a Public Website](Publish-a-Public-Website)). A form's share dialog has an **Accept answers without signing in** switch ([Data Tables and Forms](Data-Tables-and-Forms)).
- **Teams:** a compact link card for share and public links, with the page's preview image ([Slack and Teams Link Previews](Slack-and-Teams-Link-Previews)).
- **Editor and server fixes:** page titles typed in place stay as typed ([#56](https://github.com/evergreen-it-dev/folio/pull/56), Marek, [@marekhanzlik](https://github.com/marekhanzlik)), the outline, sidebar drawer and AI settings work on a narrow screen ([#53](https://github.com/evergreen-it-dev/folio/pull/53), Yuriy Stryzhak, [@yuriy-stryzhak](https://github.com/yuriy-stryzhak)), IME and Markdown-marker fixes, a lost database connection no longer stops the server, reading a form no longer writes to it, and a restored space keeps its agent mode ([#58](https://github.com/evergreen-it-dev/folio/pull/58), [#59](https://github.com/evergreen-it-dev/folio/pull/59), [#60](https://github.com/evergreen-it-dev/folio/pull/60), [#61](https://github.com/evergreen-it-dev/folio/pull/61), [#62](https://github.com/evergreen-it-dev/folio/pull/62), all from [@babs](https://github.com/babs)).
- **Upgrading:** no new migrations. A repository that moved to another address on the same host fails with git's redirect error until its URL is updated in the space.

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md).

## Earlier: 0.4.9

- **Security release:** fixes authorization gaps reported privately by Damien Degois ([@babs](https://github.com/babs)). Details: [GHSA-q7mj-rv5j-pw2m](https://github.com/evergreen-it-dev/folio/security/advisories/GHSA-q7mj-rv5j-pw2m).
- **API tokens and review mode:** in a space set to **Send edits for review**, an API token's REST writes are refused (403), with a few exceptions; a space's agent mode, git connection, reset to the remote, scan settings and export settings change from a browser session only; the trash through a token covers only spaces its owner administers ([Connect AI Agents](Connect-AI-Agents), [Sharing and Permissions](Sharing-and-Permissions)).
- **Pages and spaces:** a space's home page cannot be deleted (delete a space from Administration, Spaces); deleting a page needs an editor role on every subpage it takes along; a deleted space's name stays reserved until its trash is purged.
- **Interface and search:** Spanish, Brazilian Portuguese, French and Japanese interfaces; search finds Japanese, Korean and Chinese words inside a sentence (migrations 068 to 070).

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md).

## Earlier: 0.4.8

- **Folio AI on any OpenAI-compatible model:** OpenRouter, Ollama, vLLM, LM Studio, the OpenAI API and more, next to Cursor, Claude and MiniMax. A base URL, an optional key and a list of models, personal, per space or per instance; instance administrators may use local addresses, a space connection stays inside its space ([Folio AI Models and Hardened Mode](Folio-AI-Models-and-Hardened-Mode)).
- **Hardened mode and approval before deleting:** models without their own safety harness (MiniMax, OpenAI-compatible) get data wrapping, injection flagging, a loop guard and secret masking, and Agent mode asks before a delete tool runs. MiniMax is now on by default.
- **Tables:** cells write as you type, and take pictures, an emoji grid, status badges and link cards; a long list of editor fixes found by a fuzzer.
- **Korean interface**, contributed by [@adsd2004](https://github.com/adsd2004) ([#43](https://github.com/evergreen-it-dev/folio/pull/43)).
- **Teams:** link previews with thumbnails and tables, and a Folio tab with single sign-on. **Dokploy:** Folio is in the official template catalog.
- **Upgrading:** migrations 066 and 067 run at startup; optional `OPENAI_COMPAT_BASE_URL`, `OPENAI_COMPAT_MODELS`, `OPENAI_COMPAT_API_KEY`.

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md).

## Earlier: 0.4.7

- **Access requests for restricted pages:** a member shut out of a page restricted to named people can ask for access; the owner of the restriction grants viewer or editor from the bell. A Folio admin can add themselves, and it is recorded in the space access log ([Sharing and Permissions](Sharing-and-Permissions)).
- **Home-server install kits:** Unraid (container template), Umbrel (app folder) and CasaOS (Compose with app-store metadata) in `deploy/` ([Getting Started](Getting-Started)).
- **Plain `http://` home servers work without `PUBLIC_URL`:** the sign-in cookie is HTTPS-only only for HTTPS requests, and links keep the port. Internet-facing instances and any with single sign-on should still set `PUBLIC_URL`.
- **Sign-in language switcher:** English and Ukrainian on the sign-in and first-run screens.
- **Collapsible blocks and richer callouts:** `> [!toggle]- Title` is a Markdown collapsible block, closed for readers unless written with `+`, and can hold tables, code, diagrams and images. Callouts change type from their icon, take a title in place, and can carry their own emoji and colour (`> [!note|🚀|purple]`) from one 11-colour palette shared with highlights and status badges.
- **Tables:** cells take headings and quotes (`:h1[…]`–`:h3[…]`, `:quote[…]`), images (pasted or uploaded), list start numbers and the pinned toolbar's buttons; selected cells copy as a Markdown table and a pasted table goes in as a block; the table bar is a + menu with a width dropdown.
- **Links:** link cards with Open, Open in new tab and Write (for e-mail); ⌘/Ctrl-click opens any link while editing; page previews in Reading too.
- **Editor:** comments on text inside table cells, a Clear formatting button (⌘\\), a start number for numbered lists (click the number), ⌘D to duplicate lines, a new find and replace panel with a match counter, one Callout menu with distinct icons, and tooltips on every toolbar button. Enter at the start of a heading, list-type switching, blocks inserted from a list item, the column resize line, Tab in the last table cell, the page link preview and double-click on links and the page title all behave as expected now, and a round of randomised click-and-type testing hardened callouts, headings, quotes and tables against stray markup.
- **Fixes:** ordered lists in table cells keep their starting number ([#21](https://github.com/evergreen-it-dev/folio/pull/21)) and the image editor closes on an outside press or scroll ([#22](https://github.com/evergreen-it-dev/folio/pull/22)), both thanks to @adsd2004; data tables follow the dark theme; Folio AI on Cursor no longer fails with "Agent already exists" when a message is sent during the panel warm-up.
- **Dependencies:** 58 minor and patch updates, jsdom 31 and @fastify/multipart 10.

Full list: [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md).

## Who it is for

- Teams leaving Confluence or Notion who want their content as readable files they own.
- Obsidian users who need teammates in the same vault, without Obsidian Sync for everyone.
- Product teams that keep docs in a `docs/` folder and want writers to edit it in a browser.
- Teams that want an assistant and agents working on the wiki, with the rights of the person who asks.

Not a fit if you need LDAP, a hosted cloud service, or serverless hosting. Folio needs a long-running server with PostgreSQL and Redis ([limits](https://github.com/evergreen-it-dev/folio/blob/main/docs/LIMITATIONS.md)).

## Try it in two minutes

[Open the live demo](https://demo.foliowiki.online/?utm_source=github&utm_medium=wiki) and pick Sam on the sign-in screen. The login is shared and the data resets every 24 hours, so enter no personal data. Git, import, tokens and the AI assistant are switched off there.

## Map of this wiki

**Start**
- [Getting Started](Getting-Started): demo, install, first space, invite people, first page.

**Move to Folio**
- [Migrate from Confluence](Migrate-from-Confluence): the built-in importer.
- [Migrate from Notion](Migrate-from-Notion): no importer; the honest path through Git.
- [Migrate from Obsidian](Migrate-from-Obsidian): a vault becomes a space, files untouched.
- [Make Obsidian Multiplayer](Make-Obsidian-Multiplayer): keep Obsidian, add the team in the browser.
- [Docs as Code](Docs-as-Code): a repository's `docs/` folder as a wiki.

**Use**
- [Boards](Boards), [Data Tables and Forms](Data-Tables-and-Forms), [Journal](Journal)
- [Artifacts](Artifacts): publish Claude artifacts and Cursor canvases as interactive pages.
- [Properties, Tags, Search and Bases](Properties-Tags-Search-and-Bases), [Graph](Graph)
- [Publish a Public Website](Publish-a-Public-Website)
- [Install as an App and Offline Reading](Install-as-an-App-and-Offline-Reading): install Folio from the browser, save documents for offline reading.

**AI and agents**
- [Set Up Folio AI](Set-Up-Folio-AI), [Folio AI Models and Hardened Mode](Folio-AI-Models-and-Hardened-Mode), [Folio AI on Claude](Folio-AI-on-Claude), [Connect AI Agents](Connect-AI-Agents), [Team Skills](Team-Skills), [Set Up Onboarding](Set-Up-Onboarding)

**Admin**
- [Sharing and Permissions](Sharing-and-Permissions)
- [Slack and Teams Link Previews](Slack-and-Teams-Link-Previews)
- [Backups, Updates and Monitoring](Backups-Updates-and-Monitoring)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

## Quick links

| | |
|---|---|
| Website | [foliowiki.online](https://foliowiki.online/?utm_source=github&utm_medium=wiki) |
| Install guides | [All platforms](https://foliowiki.online/install/?utm_source=github&utm_medium=wiki) |
| Live demo | [demo.foliowiki.online](https://demo.foliowiki.online/?utm_source=github&utm_medium=wiki) |
| Integrations | [Claude, ChatGPT, Cursor and more](https://foliowiki.online/integrations/?utm_source=github&utm_medium=wiki) |
| Compare | [Confluence](https://foliowiki.online/compare/confluence/?utm_source=github&utm_medium=wiki), [Notion](https://foliowiki.online/compare/notion/?utm_source=github&utm_medium=wiki), [Obsidian](https://foliowiki.online/compare/obsidian/?utm_source=github&utm_medium=wiki) |
| Templates (CC0) | [Meeting notes, runbook, onboarding checklist and more](https://foliowiki.online/templates/?utm_source=github&utm_medium=wiki) |
| Repository | [evergreen-it-dev/folio](https://github.com/evergreen-it-dev/folio) |
| Discussions | [Ask or suggest](https://github.com/evergreen-it-dev/folio/discussions) |
| Telegram | [t.me/foliowiki](https://t.me/foliowiki): the group for quick questions |

## See also

- [README](https://github.com/evergreen-it-dev/folio#readme), [Features](https://github.com/evergreen-it-dev/folio/blob/main/docs/FEATURES.md), [Limitations](https://github.com/evergreen-it-dev/folio/blob/main/docs/LIMITATIONS.md)
- [Folio blog](https://foliowiki.online/blog/?utm_source=github&utm_medium=wiki)
