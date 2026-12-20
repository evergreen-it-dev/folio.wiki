# Backups, Updates and Monitoring

**Your pages are in Git, but a full backup needs two things: the data volume and the database.** Git alone restores the content, not accounts, access rights or the search index.

## Backups

| Where | What | Why |
|---|---|---|
| **Data volume** (`/app/data`) | Git repositories of the spaces, uploads, the generated secret | The content |
| **PostgreSQL** | Accounts, access rights, the search index, live-editing state | Everything around the content |
| **Remote Git repository** | Pages of spaces connected to a remote, after each sync | A second copy that needs no Folio |

```bash
docker compose exec -T postgres pg_dump -U folio folio > folio-db.sql
docker compose exec -T app tar czf - -C /app/data . > folio-data.tgz
```

On the VPS install, `cd /opt/folio && ./install.sh backup` writes both files into `backups/`. Copy them off the server. The volume includes `/app/data/.folio-secret` (it encrypts saved Git tokens and AI keys); if you set `FOLIO_SECRET` yourself, keep it and never change it.

Restore onto a fresh installation (no accounts yet) is in [INSTALL.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md#backup-and-restore). Inside Folio: the trash restores deleted pages (a space's home page is not deleted as a page: delete a space from Administration, Spaces; a deleted space's name stays reserved until its trash is purged, and a new space of that name gets `<slug>-2` meanwhile), page history restores any revision (a restore adds a commit), and **Take the version from git** saves the current state to a `folio-backup/<timestamp>` branch before resetting.

## Updates

```bash
cd folio && git pull && docker compose up -d --build
```

Published-image installs: `docker compose pull && docker compose up -d`, or `./install.sh update` on the VPS kit (it backs up first). **Back up before every upgrade.**

- **Migrations run at start and move forward only.** The project ships forward SQL migrations and no downgrade scripts, so going back means restoring the backup.
- **The first start after some upgrades re-reads every document.** The page index is rebuilt once; the server starts listening first, but a very large space can answer slowly for a few minutes, and tags, links and graph data are incomplete until the scan passes it.
- **Images are signed (0.4.6 and later).** `ghcr.io/evergreen-it-dev/folio` is built for amd64 and arm64, each on a native runner (the arm64 image is published again), signed with cosign keyless, and carries an SBOM and build provenance. To verify a tag with cosign v3:

  ```bash
  cosign verify ghcr.io/evergreen-it-dev/folio:<tag> \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    --certificate-identity-regexp '^https://github\.com/evergreen-it-dev/folio/\.github/workflows/publish-image\.yml@'
  ```

  Thanks to @babs ([#25](https://github.com/evergreen-it-dev/folio/pull/25), fixes [#24](https://github.com/evergreen-it-dev/folio/issues/24)).
- **New in 0.4.6: `FOLIO_PWA`.** It is on by default; `FOLIO_PWA=off` switches off the installable app and offline reader. Before rolling back to an older version, set it first and wait a day ([Install as an App and Offline Reading](Install-as-an-App-and-Offline-Reading)).
- **`FOLIO_NEW_PAGE_MODE` (0.4.11).** `reading` (default), `live` or `source`: the mode a page made by hand opens in. Space administrators can override it per space ([Getting Started](Getting-Started)).
- **`DB_STATEMENT_TIMEOUT_MS` (0.4.12).** Database queries time out after 60 seconds by default; `0` turns the limit off. Migrations are exempt. A stuck query then no longer leaves a page that cannot be opened or a sync that never ends.
- **`FOLIO_MCP_JWT_*` (0.4.13).** Off unless `FOLIO_MCP_JWT_ISSUER` and `FOLIO_MCP_JWT_AUDIENCE` are set; then `/mcp` accepts JWT access tokens from an external identity provider ([Connect AI Agents](Connect-AI-Agents), [docs/INSTALL.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md)).
- New settings are optional; an unset one keeps its default or leaves its feature off. Read the [changelog](https://github.com/evergreen-it-dev/folio/blob/main/CHANGELOG.md) for the version you jump to (0.4.0 adds migrations 045 to 048; 0.4.4 adds 061 to 063, 0.4.5 adds 064, 0.4.11 adds 071 to 073, 0.4.12 adds 074 and 075; 0.4.13 adds none; 0.4.14 adds 076 and 077).

## Monitoring

- **Containers:** `docker compose ps` and `docker compose logs app --tail 100`. The app has a health check on `/api/health`.
- **After an install or upgrade:** `node deploy/smoke.mjs https://wiki.example.com` signs up, makes a space and a page and tests real-time editing on a fresh instance.
- **Sync state** is visible per space (clean, ahead, behind, conflict, error); conflicts are listed for the whole space.
- **Rate limits and caches** live in one server process: a restart resets them.

### Optional error reporting (Sentry), off by default

Set `SENTRY_DSN` to a Sentry project **you own** and Folio reports unhandled errors, 5xx answers and sampled traces, and the user menu gets **Report a problem**. Nothing goes to the Folio authors. Never sent: page content or titles, search words, text typed in forms and editors, request bodies, cookies, `Authorization` headers, query strings. A recording of recent actions with all text, fields and images masked (Session Replay) is sent only on an error, for sampled visits, or when a person attaches it to a report; `SENTRY_REPLAY=0` turns it off. The user is the internal id only. With no DSN, no library loads and nothing connects. Enable "Prevent Storing of IP Addresses" in Sentry if you do not want a country derived from IPs.

### Optional analytics hook (PostHog), off by default

For people running a public demo: set `FOLIO_POSTHOG_KEY` to a PostHog project of your own and Folio sends anonymous events (page kinds, space slugs, whether a search found anything, never content, titles, names or emails). Do Not Track turns it off. A default install sends no telemetry.

## Limits

- Rate limit counters reset on restart; a second process counts on its own.
- Emptying the trash may leave a folder with nested pages inside the service trash folder (known defect).
- Serverless hosting and DigitalOcean App Platform (no persistent volumes) cannot run Folio.

## See also

[Install guides](https://foliowiki.online/install/?utm_source=github&utm_medium=wiki) · [INSTALL.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md#updating) · [Error reporting](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md#optional-error-reporting-off-by-default) · [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
