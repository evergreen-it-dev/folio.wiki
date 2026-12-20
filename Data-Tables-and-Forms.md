# Data Tables and Forms

**A data table is a small database inside the wiki: typed columns, saved views, filters, edited live by several people and stored as one readable Markdown file.** A form turns a table into a questionnaire where every answer becomes a row.

## Data tables

A table is a `*.table.md` file: the column types and saved views sit in the front matter, the rows are a Markdown table you can read in Git.

**Column types:** text, long text, number, date, checkbox, select, status, user, link.

**Views** are tabs. Each has its own columns, order and widths, sorting by several columns, pinned columns and a filter tree with `and` / `or`. Filters understand "me", "today", "this week" and "last N days".

**Kanban layout (0.4.14).** A view can be switched from the grid to a Kanban board grouped by a status or single-select column: one board column per option, plus one for empty values and one for values no longer in the list. Drag a card to another column to set its cell, use the card's action menu as a keyboard alternative, or add a card in a column with the quick-add; every change has Undo. Each view keeps its own layout, stored in the table's front matter (`layout: kanban`, `groupBy`). Contributed by Damien Degois ([@babs](https://github.com/babs), [#85](https://github.com/evergreen-it-dev/folio/pull/85)).

### Create and fill

1. `+` in the tree, **Data table**. Add columns and set their types.
2. Type, or paste from a spreadsheet: copy the cells and paste. The paste dialog lets you mark the first row as a header, pick each column's type and either append or replace rows.
3. Add views for the people who use the table: "My open items", "Due this week".
4. **Export** the current view or the whole dataset as CSV, TSV, Markdown, YAML or JSON.

Link a table from any page. Tables have a separate mobile mode and show live and read-only on [public sites](Publish-a-Public-Website). Tags and properties work on tables too ([Properties, Tags, Search and Bases](Properties-Tags-Search-and-Bases)).

## Forms

A form and its table are linked one to one: a field is a column.

1. Create a form from a table (or let an agent create both at once).
2. Add fields: label, help text, required, type (any column type), options for select and status.
3. Open **sharing** for the form. Making it **public** needs both the public flag and a valid share link; then people answer **without an account**. The share dialog has an **Accept answers without signing in** switch for the flag (0.4.10), and creating the first link on a closed form turns it on. A guest who opens a form that cannot take anonymous answers sees a notice and a disabled Submit button before filling anything in. Anonymous answers are rate limited.
4. Read the answers in the table. The submission time and submitter columns are filled by Folio.

Removing a field from a form removes it from the form only; its column and the collected answers stay.

### Drafts are kept

While you edit a form's definition, a draft is kept in your browser; after a reload you get **Restore** or **Discard**. People filling in a form get their answers back after a reload too, until the response is sent. Drafts stay in the browser only; file contents and sensitive field types are never stored.

## Agents build them

Folio AI in Agent mode, or any [MCP client](Connect-AI-Agents) with a `write` token, can create tables, insert and update rows, add, change and delete columns, save and delete views (`folio_table_save_view` takes `layout`, `table` or `kanban`, and `groupBy`), and create or update forms with their paired table. Ask the agent to read the table schema first.

## Comments

Comment on a cell of a data table: the thread is attached to the row and column. An @mention in a comment, or a reply in a thread you took part in, shows in the bell for people who can see the page; there is no email. The link in a notification opens the thread and shows the cell. The thread of a deleted row or column stays in the list with a note. Agents comment through `add_comment` (`rowId` and `columnId`).

## Limits

- Up to **20,000 rows**, 80 columns, 50,000 characters in a cell, 500 options in a list and 50 views per table. A table above the row limit **opens read-only** instead of breaking.
- Tables, forms and uploads need a connection; they do not work offline, and saved offline copies cover Markdown documents only ([Install as an App and Offline Reading](Install-as-an-App-and-Offline-Reading)).
- A form on a public site is view-only; submitting needs a Folio account or a form share link.
- A table under a restricted page is restricted too; to keep answers private, restrict the table or its parent page.
- Changing a column's type converts the values and can clear some of them.

## See also

[README: data tables](https://github.com/evergreen-it-dev/folio#data-tables) · [Set Up Onboarding](Set-Up-Onboarding) · [Sharing and Permissions](Sharing-and-Permissions) · [Folio vs. Notion](https://foliowiki.online/compare/notion/?utm_source=github&utm_medium=wiki) · [Templates](https://foliowiki.online/templates/?utm_source=github&utm_medium=wiki)
