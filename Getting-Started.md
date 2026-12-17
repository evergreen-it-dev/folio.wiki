# Getting Started

**Fastest path: try the demo, then run Folio with one command, create a space and invite your team.** Plan about 15 minutes for the install and a first page.

## 1. Try the demo (no install)

Open [demo.foliowiki.online](https://demo.foliowiki.online/?utm_source=github&utm_medium=wiki) and pick Sam on the sign-in screen. Look at the tree, a data table with a form, a whiteboard and the published Folio Handbook. The login is shared and data resets every 24 hours. Git, import, API tokens, share links, invitations and the AI assistant are turned off on the demo, so those need your own installation.

## 2. Install

You need Docker and Git. Folio runs as three containers: the app, PostgreSQL and Redis.

```bash
git clone https://github.com/evergreen-it-dev/folio.git
cd folio
docker compose up -d
```

The first start builds the app and takes a few minutes (about 1 GB). Open <http://localhost:4870>; **the first account you create becomes the instance administrator**. The sign-in and first-run screens have an English/Ukrainian language switcher in the corner.

For a team, use a server. Minimum sizing everywhere: 2 GB RAM, 1 vCPU, 10 GB disk.

| Where | How |
|---|---|
| Any Linux server | `curl -fsSL https://raw.githubusercontent.com/evergreen-it-dev/folio/main/deploy/vps/install.sh \| bash` ([guide](https://foliowiki.online/install/vps/?utm_source=github&utm_medium=wiki)) |
| Render | Blueprint, paid plan because of the disk ([guide](https://foliowiki.online/install/render/?utm_source=github&utm_medium=wiki)) |
| Railway | [one-click template](https://railway.com/deploy/folio) ([guide](https://foliowiki.online/install/railway/?utm_source=github&utm_medium=wiki)) |
| Home server: Unraid, Umbrel, CasaOS | Kits in the repository's [`deploy/`](https://github.com/evergreen-it-dev/folio/tree/main/deploy): an Unraid container template, an Umbrel app folder, a CasaOS Compose file with app-store metadata |
| Coolify, DigitalOcean, Dokploy, CapRover, Easypanel, Portainer, Fly.io | [all install guides](https://foliowiki.online/install/?utm_source=github&utm_medium=wiki) |

Set `PUBLIC_URL` to the exact address people type (invitation and share links are built from it). On a home server opened over plain `http://` you can leave it unset: the sign-in cookie is HTTPS-only only for requests that arrive over HTTPS, and links use the address the request came to, port included. Instances reachable from the internet, and any with single sign-on, should still set it. Serverless hosting (Vercel, Netlify) cannot run Folio. Details: [INSTALL.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md).

## 3. Create the first space

After the sign-up a short welcome asks what to create first: a document, a whiteboard or a data table. Name the space, or choose **From a git repository** to connect a repository you already have (a vault, a `docs/` folder, a notes repo). Skip creates an empty space at once. A space is a Git repository, or a folder inside one.

## 4. Invite people and set roles

Roles are per space: **admin**, **editor**, **viewer**. A space is private (members only), open to the instance (everyone signed in can read) or public (readable on the internet).

1. Create an invitation link with a preset space and role, an expiry date and a use limit.
2. Send it. The person creates an account and lands in the space.
3. Narrow a single page when needed: open to all members, to you only, or to chosen people.

Optional: [Sign in with Google](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md#sign-in-with-google) for listed email domains, or single sign-on through your identity provider (OpenID Connect or SAML 2.0). Groups can hold roles too. See [Sharing and Permissions](Sharing-and-Permissions).

## 5. Write the first page, board and table

Press `+` in the tree or use `/` in a page.

- **Page:** Reading, Live edit or Source (plain Markdown). `[[` links a page, `@` mentions a person.
- **Default mode for new pages** (in `main`, coming in 0.4.11): a page made with `+`, from a template or from quick search's "Create a page" opens in Reading unless you change it. Set `FOLIO_NEW_PAGE_MODE=live` or `source` in `.env` for the whole instance; a space administrator can override it in the space menu, **Default mode for new pages…** (Instance default, Reading, Live edit or Source). In Live edit and Source the new page opens with its title selected, so typing replaces it. Onboarding pages, duplicates, copies, imports and pages made by agents are not affected.
- **Journal:** a space can keep one page per day, opened from **Today** in the sidebar ([Journal](Journal)).
- **Board:** a whiteboard, drawn together ([Boards](Boards)).
- **Table:** typed columns and views, with an optional form ([Data Tables and Forms](Data-Tables-and-Forms)).
- **Comments:** select text and press **Comment** to start a thread. An @mention or a reply shows in the bell (there is no email). Every line with the word TODO is collected in the **TODO** section of the right panel.

Start from a [free template](https://foliowiki.online/templates/?utm_source=github&utm_medium=wiki): meeting notes, runbook, onboarding checklist.

## What to do next

- Bring content over: [Confluence](Migrate-from-Confluence), [Notion](Migrate-from-Notion), [Obsidian](Migrate-from-Obsidian).
- Add the assistant: [Set Up Folio AI](Set-Up-Folio-AI).
- Plan backups: [Backups, Updates and Monitoring](Backups-Updates-and-Monitoring).

## Limits

- Editing in a browser commits to Git about 90 seconds after the space goes quiet; **Sync** commits at once.
- File names of new pages are Latin only (the title can be in any language).
- Data tables, forms and uploads need a connection; documents and boards you opened before work offline. You can also install Folio as an app and save documents for offline reading ([Install as an App and Offline Reading](Install-as-an-App-and-Offline-Reading)).

## See also

[Install guides](https://foliowiki.online/install/?utm_source=github&utm_medium=wiki) · [Demo](https://demo.foliowiki.online/?utm_source=github&utm_medium=wiki) · [Templates](https://foliowiki.online/templates/?utm_source=github&utm_medium=wiki) · [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
