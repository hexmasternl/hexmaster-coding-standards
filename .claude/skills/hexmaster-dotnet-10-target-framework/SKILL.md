---
name: hexmaster-dotnet-10-target-framework
description: Use when creating a new project or test project, editing a TargetFramework or Directory.Build.props, bumping the SDK in global.json, choosing a container base image tag, or deciding whether a C# language feature may be used. Fixes net10.0 as the baseline for every project and makes C# 14 features available.
license: MIT
metadata:
  author: HexMaster
  version: "1.0"
  source: hexmaster-coding-standards
  sourceDocumentId: adopt-dotnet-10
---

# .NET 10 is the baseline target framework

HexMaster ADR 0001 (status: **accepted**) fixes `net10.0` as the baseline target framework for
**all** code in repositories governed by these standards — servers, libraries, tools, examples
and templates alike. .NET 10 (released 11 November 2025) is the current LTS release, with three
years of support.

## Rules

- Every new project targets `net10.0`. Nothing targets an older TFM, and nothing targets an
  STS release such as `net11.0` — the baseline is LTS.
- Do not set `<TargetFramework>` in an individual `.csproj` when the repository declares it
  centrally. In this repository it is declared once in `Directory.Build.props`; a project
  restating it there is duplication that will drift.
- Test projects target `net10.0` too. A test project on an older TFM cannot exercise the code
  it tests.
- Keep runtime and SDK aligned: `global.json` pins a 10.0.x SDK, and container base images use
  a `10.0` tag (this repository uses `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled`).
  Changing one without the other produces a build that passes locally and fails in CI.
- **C# 14 language features are in scope** and should be used where they make code clearer.
  Do not avoid a language feature on the grounds that it is new.
- Moving off `net10.0` — up or down — requires a **superseding ADR**, not a project-file edit.
  The ADR itself defers reassessment until .NET 12 LTS ships.

## Consequences to state when this comes up

Consumers of this code are limited to environments that support .NET 10, and existing
codebases on .NET 9 or earlier need migrating. Both are accepted costs, not objections.

## The authoritative standard

The complete ADR can be retrieved from the HexMaster coding standards MCP server with its
`get_document` tool, id **`adopt-dotnet-10`**. Fetch it when the distilled rules above do not
settle the question — and prefer it over this file if the two ever disagree, because the
document is the standard and this is a summary of it.
