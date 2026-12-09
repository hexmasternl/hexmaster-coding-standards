# HexMaster Coding Standards — Claude Code plugin

Configures a workspace to follow the HexMaster coding standards: it connects the standards MCP
server, adds a command that bootstraps the standards that apply to the repository as durable
skills, and ships two agents that consult the server rather than guessing.

## Install

```bash
/plugin marketplace add hexmasternl/hexmaster-coding-standards
/plugin install hexmaster-standards@hexmaster
```

Then, once per repository:

```
/hexmaster-standards:init
```

## What it adds

### The MCP server

`.mcp.json` configures the hosted server at `https://standards-mcp.hexmaster.nl` over HTTP
transport, giving the session four tools:

| Tool | What it does |
| --- | --- |
| `recommend_skills` | Every current standard as a skill candidate, plus the rules for writing skills from them. |
| `list_documents` | The whole catalog, metadata only. |
| `find_documents_by_tag` | The catalog filtered by tag — the fastest route to a topic. |
| `get_document` | The full markdown of one document, by id. |

Fully qualified, these are
`mcp__plugin_hexmaster-standards_hexmaster-coding-standards__<tool>`. Nothing needs installing or
running locally, and the server writes nothing to your filesystem — every file is written by the
agent, with its own tools.

### `/hexmaster-standards:init`

A once-per-workspace bootstrap. It confirms the server is reachable, works out which standards
have already been turned into skills here, calls `recommend_skills`, judges each candidate against
this repository, says up front what it is going to write, then fetches the full text of the ones it
kept and writes them to `.claude/skills/<name>/SKILL.md`.

Takes `--force` to regenerate skills that already exist, and `--dry-run` to report the plan
without writing.

### Agents

- **`csharp-expert`** — modern C# 14 on `net10.0`, eager about neat and efficient code and about
  tests shipping with the change. Consults the standards before architectural, structural or
  procedural decisions, and gates every new `PackageReference` on whether a standard sanctions it
  — reporting a rejected package instead of adding it quietly.
- **`standards-reviewer`** — read-only. Reviews a change against the standards and reports
  deviations with the document that governs each one. It cannot edit files.

## Self-hosting or a private fork

Point `.mcp.json` at your own deployment. Everything else is unchanged; the tool names and the
command depend on the server name (`hexmaster-coding-standards`), not the URL.
