# Sharing and Permissions

**Access is decided in Folio, not in Git: roles per space, narrower rights per page, and links for people outside.** The instance administrator manages people and access but does not read spaces they are not a member of.

## Roles

| Role | Can |
|---|---|
| **Viewer** | Read (Reading mode only) |
| **Editor** | Read and edit pages, tables, boards and forms |
| **Admin** | Edit, plus manage the space's access, settings, keys and publishing |

Roles belong to the space, and a person can also hold one through a group (see Groups below). An instance administrator creates people and invitations; they can grant themselves access to a private space, but that is written to the audit log and marked for everyone to see.

## Space visibility

- **Private:** explicit members only.
- **Instance:** every signed-in person can read; edit rights still have to be granted.
- **Public:** also readable by anyone as a website ([Publish a Public Website](Publish-a-Public-Website)).

## The access matrix

People down the side, spaces across the top, a role in every cell. Change one cell or many at once. Every grant, revoke and visibility change goes to the audit log with who and when.

## Page access

Any page can be narrower than its space: open to all members, to you only, or to chosen people with view or edit rights. Tree, search, quick switcher, backlinks, graph, bases, artifacts, export, copy, live editing, MCP and the assistant all filter out pages a person cannot open.

**A restriction is inherited by child pages**, as view restrictions are in Confluence: a page is readable only by whoever passes its own restriction and those of all its restricted ancestors, so a child can narrow its parent's audience but never widen it. The page access dialog shows "Restricted by parent page ..." and who can open the page, and the sidebar marks restricted pages with a lock. A file in the repository is hidden from a member only while every page linking to it is closed to them.

**Requesting access to a restricted page (0.4.7).** A member who is shut out of a page restricted to named people can request access to that page. The request goes to the owner of the restriction (to the space admins only when no owner is active), who grants **viewer** or **editor** from the notification bell. A Folio admin can give themselves access from the share banner or the "no access" screen: it creates a recorded grant (and a viewer membership if they have no role), shown as `access.self_grant` in the space access log. A share link to such a page no longer offers an admin "Add me to the space", because a space role does not open it; the banner says only its owner can let them in.

**Space export (0.4.14).** The ZIP export of a space is for space administrators. An instance administrator without a role in the space must first give themselves access, which is audited. The archive leaves out pages the exporter cannot read, with the attachments only those pages use, and each export is logged as `space.export`.

## Getting people in

1. **Invitation link** with a preset space and role, an expiry date and a use limit; optionally pinned to an email.
2. **Access requests:** someone who opens a space they cannot see asks for access; admins are notified and pick the role. Since 0.4.12 a person with no role in a space or on a page gets "not found" (`404`), the same as for an id that does not exist, so a hidden space or page is not revealed; the request is accepted without confirming the target exists (limited to 10 requests per user in 15 minutes). `403` stays for a role that is too low for the action.
3. **Sign in with Google**, limited to the email domains you list; a new person gets an account and no access until someone grants it ([setup](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md#sign-in-with-google)).
4. **Single sign-on** (below).
5. **Deactivate** an account without deleting what the person wrote. Its sessions, personal API tokens and connected apps stop working at once.

## Groups

A group is a named set of people that holds a role in a space or a grant on a restricted page, like a single person. A person's role is the highest of their own and their active groups'. Instance administrators create groups; a group's managers edit its members; a space administrator grants or revokes a group's role in their own space. Groups appear in the **Groups** tab of the Access page, in the access matrix, the members dialog, page access and invitations. They do not nest, and there are no group @mentions.

## Single sign-on and SCIM

People can sign in through any OpenID Connect provider (Keycloak, Authentik, Entra ID, Okta, Google) or a SAML 2.0 IdP. An instance administrator sets providers up under **Single sign-on** in the account menu (or with `FOLIO_OIDC_<SLUG>_*` and `FOLIO_SAML_<SLUG>_*` variables), with a "Test connection". Password sign-in can be switched off for your domains. Groups can be filled from the provider's groups at each sign-in, and SCIM 2.0 (`/scim/v2`) can create, update and deactivate people and groups. There is no LDAP. Setup: [INSTALL.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/INSTALL.md#single-sign-on-openid-connect).

## Sessions and audit log

Everyone sees their sessions in **Settings** and can sign out their other devices; an instance administrator can end one or all sessions of a person. Instance administrators read the **Audit log** (account menu): filter by actor, action, target and dates, and export CSV (up to 100,000 rows). Space administrators keep the access log of their own space, which names the person for every grant and removal.

## Share links

A link to a page for people without an account (a signed-in person who opens it is sent to the page in their own account, with their own rights): **view or edit**, one page or "with child pages" (pages with their own restrictions, and everything below them, are left out). Add `.md` to get plain Markdown, handy for external agents. Edits by guests reach Git with matching authorship. Restricting a page later also removes it from existing links. Links are created and revoked only in the browser, never with an API token. A page opened through a share link has the same outline panel as in the app (0.4.10): the table of contents, indented by heading level, and the Notes and TODO sections of the page.

A form can also take answers without an account: it needs both the public flag and a valid share link; the form's share dialog has an **Accept answers without signing in** switch for the flag ([Data Tables and Forms](Data-Tables-and-Forms)).

## Agents and tokens

A token or OAuth grant never has more rights than its owner, and `read` tokens cannot write ([Connect AI Agents](Connect-AI-Agents)). `.agent` is visible to space admins only.

## Review of agent edits

Per space: space menu, **AI agents**, **Edit at once** (the default) or **Send edits for review**. Only a space admin can change it. In review mode, writes from an API token (`update_page`, `create_page`, `PUT /api/pages/:id`) become proposals that an editor or admin accepts in the **On review** list, with line-by-line differences. If the page changed after the proposal, the differences against the current text are shown before it can be accepted. Other REST writes by a token to such a space are refused (403), apart from comments and a few harmless exceptions listed in [Connect AI Agents](Connect-AI-Agents). Only a space admin sets the mode, from a browser session. People editing in the browser do not go through the queue, and `git push` is not intercepted ([Connect AI Agents](Connect-AI-Agents)).

## The public demo

[The demo](https://demo.foliowiki.online/?utm_source=github&utm_medium=wiki) uses one shared login, resets daily and turns off tokens, invitations, share links, Git, import and the assistant. Fixed read-only copies of the [templates](https://foliowiki.online/templates/?utm_source=github&utm_medium=wiki) are shared there by link.

## Limits

- No LDAP, no nested groups. Sign-in is email and password, Google, or single sign-on (OpenID Connect, SAML 2.0).
- No end-to-end encryption of content.
- Someone with edit rights on the Git repository can change files outside Folio's rules; the repository's own access is separate.
- A Chat preview shows a restricted page's title to the whole channel ([Slack and Teams Link Previews](Slack-and-Teams-Link-Previews)).

## See also

[README: access management](https://github.com/evergreen-it-dev/folio#access-management) · [Getting Started](Getting-Started) · [LIMITATIONS.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/LIMITATIONS.md#platform) · [Folio vs. Confluence](https://foliowiki.online/compare/confluence/?utm_source=github&utm_medium=wiki)
