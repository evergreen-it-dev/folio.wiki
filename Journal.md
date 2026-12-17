# Journal (Daily Notes)

**A space can keep a daily journal: one page per day, opened from a Today row in the sidebar.** The journal is off by default and is set up per space. It is in `main` and arrives in the next release (0.4.11).

## Turn it on

A space administrator opens the space menu, **Journal…**, and chooses:

- **The folder** for the day pages. The default is `journal`. It cannot be under `assets`, a folder in the space's `scan_ignore`, a dot folder or `_templates`.
- **A template** (optional): one of the space's page templates. New days are made from it, with `{{date}}` (the day opened), `{{author}}` and `{{title}}` filled in. Without a template a new day starts as the date heading.

The page of a day is `<folder>/YYYY-MM-DD.md`, titled with the date, so the files sort by date. Journal pages are ordinary pages: they show in the tree and in search, are committed to Git, and follow the page access rules.

## Use it

- **Today** in the sidebar opens today's page and creates it when it is missing. The date is the one on your own clock.
- The arrow next to it opens a **month calendar**. Days that have a page are marked and today is ringed. Click a day to open it. An editor creates a missing day; a viewer opens only days that already have a page. The grid works from the keyboard: arrow keys move by a day or a week, Home and End go to the ends of the week, Page Up and Page Down change the month, Enter opens the day.
- **Right-click** the Today row, or press its **⋯** button, for **Open today**, **Calendar** and, for space administrators, **Journal settings…** and **Turn off journal**. Turning it off asks first and removes the row; the day pages stay as ordinary pages. Turn it on again under **Journal…**.

If a day's page is in the trash, restore it from there; Folio does not create the day again until you do.

## Agents

The MCP tool `journal_day` gets, or creates, the day page: `journal_day {space, date?, create?}`. `date` is `YYYY-MM-DD` and defaults to today; Folio AI passes the user's local date. The same date always gives the same page, also when several agents ask at once. The agent then adds to the page with `read_page` and `update_page`. In a space set to **Send edits for review**, a missing day becomes a proposal like any page an agent creates, and an accepted proposal for a day that already exists is appended to it. See [Connect AI Agents](Connect-AI-Agents).

Reference: [Features](https://github.com/evergreen-it-dev/folio/blob/main/docs/FEATURES.md), [MCP](https://github.com/evergreen-it-dev/folio/blob/main/docs/MCP.md).
