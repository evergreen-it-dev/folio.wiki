# Folio Wiki

**Folio is a team wiki whose source of truth is a Git repository.** People write in the browser, together, in real time. AI agents read and write the same pages. Documents, data tables, whiteboards, forms, interactive artifacts from your AI agents and files live in one tree, and every page is a plain file you can open in any editor. Folio is open source (MIT) and self-hosted: one `docker compose up -d` starts it.

This wiki is the practical guide for teams adopting it. For the full reference see the [docs in the repository](https://github.com/evergreen-it-dev/folio/tree/main/docs); for the product overview see [foliowiki.online](https://foliowiki.online/?utm_source=github&utm_medium=wiki).

## What's new in 0.4.6

- **Install as an app and read offline:** save Markdown documents on a trusted device and read them without a connection ([guide](Install-as-an-App-and-Offline-Reading); thanks @HarryJhin, [#27](https://github.com/evergreen-it-dev/folio/pull/27)). `FOLIO_PWA=off` switches it off.
- **Signed images for amd64 and arm64:** each platform builds on a native runner, the image is signed with cosign (keyless) and carries an SBOM and provenance; the arm64 image is published again (thanks @babs, [#25](https://github.com/evergreen-it-dev/folio/pull/25), fixes [#24](https://github.com/evergreen-it-dev/folio/issues/24)). See [Backups, Updates and Monitoring](Backups-Updates-and-Monitoring).
- **Editing:** a link popover (the link button and ⇧⌘K), tall tables that scroll inside their own frame with a sticky header, a status tag button in the table cell format bar, and a pasted Folio page address becomes a link titled with the page.
- **Large spaces:** the page tree renders only the rows in view, so folders with thousands of pages stay responsive ([#20](https://github.com/evergreen-it-dev/folio/issues/20)); the page tree and template list no longer load every page's indexed text ([#19](https://github.com/evergreen-it-dev/folio/issues/19)).
- **Fixes and security:** comments anchor to any selection in reading mode, a page path that is already a file answers 409 instead of a server error, and dependency updates (hono, @hono/node-server, glob) clear the open security advisories. The MCP endpoint also has a stdio bridge ([Connect AI Agents](Connect-AI-Agents)).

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
- [Boards](Boards), [Data Tables and Forms](Data-Tables-and-Forms)
- [Artifacts](Artifacts): publish Claude artifacts and Cursor canvases as interactive pages.
- [Properties, Tags, Search and Bases](Properties-Tags-Search-and-Bases), [Graph](Graph)
- [Publish a Public Website](Publish-a-Public-Website)
- [Install as an App and Offline Reading](Install-as-an-App-and-Offline-Reading): install Folio from the browser, save documents for offline reading.

**AI and agents**
- [Set Up Folio AI](Set-Up-Folio-AI), [Folio AI on Claude](Folio-AI-on-Claude), [Connect AI Agents](Connect-AI-Agents), [Team Skills](Team-Skills), [Set Up Onboarding](Set-Up-Onboarding)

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

## See also

- [README](https://github.com/evergreen-it-dev/folio#readme), [Features](https://github.com/evergreen-it-dev/folio/blob/main/docs/FEATURES.md), [Limitations](https://github.com/evergreen-it-dev/folio/blob/main/docs/LIMITATIONS.md)
- [Folio blog](https://foliowiki.online/blog/?utm_source=github&utm_medium=wiki)
