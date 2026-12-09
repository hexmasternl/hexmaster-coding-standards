---
name: hexmaster-dotnet-11-target-framework
description: Use when creating a new project or test project, editing a TargetFramework or Directory.Build.props, bumping the SDK in global.json, choosing a container base image tag, or deciding whether a C# language feature may be used. Fixes net11.0 as the baseline for every project and makes C# 15 features available.
license: MIT
metadata:
  author: HexMaster
  version: "2.0"
  source: hexmaster-coding-standards
  sourceDocumentId: adopt-dotnet-11
---

# .NET 11 is the baseline target framework

HexMaster ADR 0011 (status: **accepted**) fixes `net11.0` as the baseline target framework for
**all** code in repositories governed by these standards: servers, libraries, tools, test
projects, examples and templates. It supersedes ADR 0001 (.NET 10). .NET 11 (released November
2026) is an STS release, supported until **November 2028**, the same month as .NET 10 LTS. So
staying on .NET 10 buys no extra support time.

## Rules

- Every new project targets `net11.0`. Nothing targets `net10.0` or older.
- Do not set `<TargetFramework>` in an individual `.csproj` when the repository declares it
  centrally. In this repository it is declared once in `Directory.Build.props`. A project
  restating it there is duplication that will drift.
- Test projects target `net11.0` too. A test project on an older TFM cannot exercise the code
  it tests.
- Keep runtime, SDK and image aligned: `global.json` pins an 11.0.x SDK, and container base
  images use an `11.0` tag. .NET 11 images are Ubuntu 26.04 "resolute", and there is no
  `11.0-noble` tag. This repository uses `mcr.microsoft.com/dotnet/aspnet:11.0-resolute-chiseled`.
  Changing one without the others produces a build that passes locally and fails in CI.
- **C# 15 language features are in scope** and should be used where they make code clearer:
  union types, closed hierarchies, collection expression arguments, extension indexers, labeled
  `break`/`continue`. Do not avoid a feature because it is new. Preview features that need
  `<LangVersion>preview</LangVersion>`, such as the memory-safety rules, are **not** in scope.
- On .NET 11, `Microsoft.Extensions.Options`, `Logging.Abstractions` and `Hosting.Abstractions`
  come with the framework. Explicit references to them raise NU1510, which is an error under
  warnings-as-errors, so remove them.
- The policy tracks each new .NET release, LTS or STS. Moving off `net11.0` requires a
  **superseding ADR**, not a project-file edit. The next one is expected when .NET 12 ships in
  November 2027.

## Consequences to state when this comes up

Existing `net10.0` code is still supported until November 2028. It should move at its next
maintenance window, not in an emergency. Consumers are limited to environments that run .NET 11,
and an upgrade lands every November. Both are accepted costs, not objections.

## The authoritative standard

The complete ADR can be retrieved from the HexMaster coding standards MCP server with its
`get_document` tool, id **`adopt-dotnet-11`**. Fetch it when the rules above do not settle the
question. Prefer it over this file if the two ever disagree: the document is the standard and
this is a summary of it.
