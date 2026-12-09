---
description: Connect to the HexMaster coding standards MCP server and bootstrap the standards that apply to this repository as durable agent skills.
argument-hint: "[--force] [--dry-run]"
---

# Bootstrap this workspace against the HexMaster coding standards

Arguments: `$ARGUMENTS`

- `--force` — regenerate skills that already exist instead of leaving them alone.
- `--dry-run` — report what you would write, and write nothing.

This is a **once-per-workspace bootstrap**, not something to repeat every session. Work through
the steps in order and stop at the first one that cannot be satisfied.

## 1. Confirm the server is reachable

The `hexmaster-coding-standards` MCP server is configured by this plugin, so its tools are
present as `recommend_skills`, `list_documents`, `find_documents_by_tag` and `get_document`
(fully qualified: `mcp__plugin_hexmaster-standards_hexmaster-coding-standards__<tool>`).

If those tools are not available, the plugin is installed but the server has not connected.
Say so, and tell the user to check `/mcp` and that `https://standards-mcp.hexmaster.nl` is
reachable from this machine. Do not fall back to reading standards out of a local clone, and do
not invent standards from memory — stop instead.

## 2. Find out what has already been bootstrapped

Look for skills already sourced from this server: `SKILL.md` files under the workspace skills
directory whose frontmatter carries `metadata.source: hexmaster-coding-standards`.

Record each one's `metadata.sourceDocumentId`. Those document ids are already covered.

Unless `--force` was passed, do not rewrite them; the point of recording them is to leave them
out of the plan. With `--force`, treat all of them as candidates for regeneration and refresh
them from the current document text.

## 3. Ask the server what the candidates are

Call `recommend_skills`. It takes no arguments and returns every current standard — id, title,
description, category, status, tags — followed by the authoring instructions.

**Follow the authoring instructions it returns.** They are the authority on how a skill is
written, what its frontmatter holds, and how it must point back to the document it came from.
Nothing in this command overrides them.

## 4. Judge every candidate against *this* repository

The server deliberately returns everything eligible and does not know what this repository is.
That judgement is yours, and it is the step that makes the result useful.

Before deciding, get your bearings — read `CLAUDE.md` or `AGENTS.md` if present, the README, the
solution and project files, and enough of the tree to know what this codebase actually is.

Then keep a candidate only when the repository could plausibly hit the situation the standard
governs. A frontend styling standard is not relevant to a repository with no frontend; an
ASP.NET API standard is not relevant to a library with no HTTP surface. Skip a candidate whose
`status` is `superseded` or `deprecated`, and skip the authoring templates unless this
repository is where standards themselves are written.

Err towards fewer, sharper skills. A skill that never applies is noise in every future session.

## 5. Say what you are about to do — once

Before writing anything, state in one short block which skills you are generating, which
document each comes from, which candidates you are skipping and why, and the directory you are
writing to. Do not ask for approval skill by skill.

If `--dry-run` was passed, stop here.

## 6. Write them

For each skill you kept — and only those — call `get_document` with its id to get the full
text, then write the skill from that text.

Write only inside this client's conventional skills location: `.claude/skills/<name>/SKILL.md`
relative to the workspace root. Nowhere else in the repository. The server returns content only;
every file is written by you.

## 7. Report

Close with the list of files written and one line on how the skills are meant to be used from
here — they load on their own when a task touches what they govern, and the MCP server stays
available for the full text of anything a skill only summarises.
