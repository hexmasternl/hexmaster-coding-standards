---
title: "ADR 0001: Adopt .NET 10 as Target Framework"
date: 2025-11-12
status: Superseded
tags: [dotnet, adr, framework, lts, runtime, csharp]
---
# ADR 0001: Adopt .NET 10 as Target Framework

> **Superseded by [ADR 0011: Adopt .NET 11 as Target Framework](0011-adopt-dotnet-11.md).**
> Do not use this ADR for new work. It is kept for the reasoning behind the original decision.

## Context
The project requires a modern, stable and forward-looking runtime for implementing the MCP server and offering guidance for consumer projects. .NET 10, released on November 11, 2025, is the latest LTS (Long-Term Support) release providing performance improvements, language enhancements (C# 14 features), and updated base libraries with 3 years of support.

## Decision
We adopt .NET 10 as the baseline target framework for all code in this repository (server, examples, templates). New projects must specify `<TargetFramework>net10.0</TargetFramework>`. As an LTS release, this provides stability and extended support. When .NET 12 LTS becomes available, reassess via a superseding ADR.

## Consequences
Positive:
- Access to latest performance, GC and library improvements.
- LTS release with 3 years of support and security updates.
- Enables use of modern C# 14 language features improving clarity and safety.
- Future-proof foundation for upcoming ecosystem tooling.
- Production-ready stability for enterprise deployments.

Negative:
- Consumers limited to environments supporting .NET 10.
- Migration required for existing codebases (e.g., from .NET 9 to .NET 10).

## References
- .NET 10 release notes (Microsoft docs)
- .NET 10 LTS support policy
- C# 14 language features documentation

## Status history
- `accepted` — 2025-11-12, adopted .NET 10 as the baseline.
- `superseded` — 2026-12-09, replaced by ADR 0011. Since .NET 9, STS releases have 24 months of support, so .NET 11 STS is supported until November 2028, the same as .NET 10 LTS. Waiting for .NET 12 LTS therefore no longer bought any extra support time.
