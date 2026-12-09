---
title: "ADR 0011: Adopt .NET 11 as Target Framework"
date: 2026-12-09
status: Accepted
tags: [dotnet, adr, framework, sts, runtime, csharp]
---
# ADR 0011: Adopt .NET 11 as Target Framework

**Status:** accepted
**Date:** 2026-12-09
**Supersedes:** ADR 0001 (Adopt .NET 10 as Target Framework)

## Context

ADR 0001 fixed `net10.0` as the baseline target framework and deferred reassessment until
.NET 12 LTS. Its reasoning rested on one property of LTS releases: a longer support window
than the STS release that follows.

That property no longer holds for this pair of releases. Since .NET 9, Microsoft supports
Standard Term Support releases for 24 months instead of 18. .NET 11 was released in
November 2026 as an STS release, so it is supported until **November 2028**. That is the
same month .NET 10 LTS reaches end of support. Choosing .NET 10 over .NET 11 therefore buys
no extra support time. It only gives up a year of runtime, library and language improvements.

Microsoft's own guidance says the same thing: for a service that is updated regularly, use
the latest release, LTS or STS. Most code governed by these standards is like that: hosted
ASP.NET services and the libraries and tools around them, rebuilt and redeployed
continuously. It is not shipped to customers who cannot upgrade it.

What .NET 11 brings that is relevant to these standards:

- **C# 15**, the default language version for `net11.0`: collection expression arguments,
  union types, closed hierarchies, extension indexers, and labeled `break`/`continue`.
  Union types and closed hierarchies remove the hand-rolled result and discriminated-union
  types that command and query handlers (ADR 0004) currently need.
- **System.Text.Json** support for C# unions, JSON Lines output, and expanded polymorphism
  and source generation.
- **LINQ** `FullJoin` and tuple-returning `Join`/`GroupJoin` overloads.
- Built-in OpenTelemetry metrics for `MemoryCache` (relevant to ADR 0008).
- **SDK container publishing** with reproducible image digests and no redundant layer
  uploads. This is the build path this repository uses.

## Decision

> We adopt .NET 11 as the baseline target framework for all code in and governed by this
> repository. New projects specify `<TargetFramework>net11.0</TargetFramework>`.

- Every project targets `net11.0`: servers, libraries, tools, test projects, examples and
  templates. Where a repository declares the target framework centrally
  (`Directory.Build.props`), it is declared there once and not repeated per project.
- `global.json` pins an 11.0.x SDK, and container base images use an `11.0` tag. Runtime,
  SDK and base image move together.
- C# 15 features are in scope and should be used where they make code clearer. Preview
  features that need `<LangVersion>preview</LangVersion>`, such as the C# 15 memory-safety
  rules, are **not** in scope.
- Existing `net10.0` code is supported until November 2028 and does not need an emergency
  migration. It should move to `net11.0` in its next normal maintenance window, and before
  November 2028 at the latest.

**This repository's policy is to track the current .NET release, LTS or STS, instead of
waiting for LTS.** So .NET 12 (November 2027) gets a superseding ADR when it ships, not a
deferral. Under the current support policy every release, LTS or STS, is supported for at
least two years. That leaves enough room for an upgrade each year, and a yearly upgrade is
smaller than one every two years.

## Alternatives considered

**Stay on .NET 10 until .NET 12 LTS, as ADR 0001 planned.** This saves one upgrade. It lost
because the reason for it is gone: .NET 10 support ends in the same month as .NET 11
support, so staying buys no extra time and costs a year without C# 15 and the .NET 11
libraries. It would also turn the .NET 12 move into a two-version jump.

**Allow either `net10.0` or `net11.0` at each team's discretion.** This avoids forcing
anyone's hand. It lost because a baseline that allows two values is not a baseline. Shared
libraries would have to multi-target or settle on the lower version, and examples and
templates would differ from the code built from them.

**Multi-target `net10.0;net11.0` for shared libraries.** This was rejected as the default
because it doubles build and test time and needs conditional code for every C# 15 or
.NET 11 API, for consumers who all have to reach .NET 11 within two years anyway. A library
with a real external consumer on .NET 10 can still multi-target, and should say why.

## Consequences

Positive:

- C# 15 union types and closed hierarchies, plus the .NET 11 library and SDK improvements,
  are available to all code.
- No support window is lost compared with .NET 10. Both end in November 2028.
- Yearly upgrades keep each migration small and stop the next one from becoming a two-version
  jump.

Negative, and accepted knowingly:

- Existing `net10.0` code has to be migrated, including the server in this repository
  (`Directory.Build.props`, `global.json`, and the container base image tag in the `Mcp`
  project file).
- STS releases expire on a fixed date. Tracking the current release means a superseding ADR
  and an upgrade **every** November. Missing one leaves code on an unsupported runtime two
  years later, which is a shorter margin than LTS would give.
- Consumers are limited to environments that run .NET 11.
- The .NET 11 breaking changes have to be checked during migration. The one most likely to
  affect this repository: the SDK now prefers platform-native local container runtimes
  (`wslc` on Windows) over Docker when loading an image locally. Set `LocalRegistry=Docker`
  explicitly if that matters. Pushing to a remote registry, which is what CD does, is not
  affected.

## Status history

- `accepted` — 2026-12-09, adopted, superseding ADR 0001.

## References

- ADR 0001: Adopt .NET 10 as Target Framework (superseded by this ADR)
- What's new in .NET 11 (Microsoft Learn)
- What's new in C# 15 (Microsoft Learn)
- Releases and support for .NET: STS releases are supported for 24 months (Microsoft Learn)
- Breaking changes in .NET 11 (Microsoft Learn)
