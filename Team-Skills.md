# Team Skills

**A skill is a wiki page written as instructions for an agent.** Put your team's rules (how a release is cut, how a support reply is phrased) in a page, and every agent connected over MCP reads the current version when it needs it. Editing the page changes what agents do, with nothing to deploy or reinstall.

## Mark a page as a skill

In the properties under the page title, add `skill` to `tags` and write a one-line `description`. The page title is the skill's name. The description is what `list_skills` shows, so write it for the agent. An agent sets the same two with `set_page_properties`; `create_page` and `update_page` take the page text only.

## How an agent reads it

- `list_skills` returns every skill the caller can read: `name`, `description`, the page `id`, the `space` and `path`, and `updatedAt`.
- `get_skill` takes a name or a page id from that list and returns the page text. If two skills share a name, it answers with their ids.
- Each skill is also offered as an MCP prompt, named after the title in lower case with dashes.

Both tools only read and follow the same access rules as `read_page`. A page closed to the caller does not appear in the list. Public sites refuse the calls. A page tagged a minute ago is already in the list.

## Safety

An agent reads a skill as an instruction, so whoever can edit the page can change what the team's agents do. Keep skills in a space with a small circle of editors. Do not put secrets in them: anyone who can read the page can read the skill, and so can their agents.

## See also

[docs/TEAM-SKILLS.md](https://github.com/evergreen-it-dev/folio/blob/main/docs/TEAM-SKILLS.md) (setup, a sample page, a local pointer skill) · [Connect AI Agents](Connect-AI-Agents) · [Properties, Tags, Search and Bases](Properties-Tags-Search-and-Bases)
