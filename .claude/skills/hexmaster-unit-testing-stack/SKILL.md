---
name: hexmaster-unit-testing-stack
description: Use when writing or changing unit tests, creating a test project, adding a test or assertion library package, constructing test data or fakes, or reviewing test coverage. Fixes the stack at xUnit v3 on Microsoft.Testing.Platform plus Moq for collaborators and Bogus for data behind factories, and sets an 80 percent coverage floor.
license: MIT
metadata:
  author: HexMaster
  version: "1.0"
  source: hexmaster-coding-standards
  sourceDocumentId: unit-testing-with-xunit-moq-bogus
---

# Unit testing: xUnit v3, Moq, Bogus

HexMaster's unit-testing recommendation (status: **accepted**) fixes the test stack so it stays
minimal and identical across modules.

## The stack

- **xUnit v3** (`xunit.v3`) for every unit test project, running on Microsoft.Testing.Platform.
  Not NUnit, not MSTest, and not xUnit v2 (`xunit`).
- **Moq** for mocking interfaces and collaborators — reach for it when *interaction* behaviour
  is what the test is about.
- **Bogus** for realistic fake test data.
- **Microsoft.Testing.Extensions.CodeCoverage** (or `coverlet.MTP`) to collect coverage in CI.
  `coverlet.collector` is a VSTest data collector and does not work here.

A test project sets `<OutputType>Exe</OutputType>` and references `xunit.v3`,
`Microsoft.Testing.Extensions.CodeCoverage`, and `xunit.runner.visualstudio` only for IDEs that
still discover tests through VSTest. It does **not** reference `Microsoft.NET.Test.Sdk`, `xunit`
or `coverlet.collector`. Moq and Bogus go in only where tests actually need them. The repository
root's `global.json` carries `"test": { "runner": "Microsoft.Testing.Platform" }`; without it
`dotnet test` runs in VSTest mode, which v3 does not support.

Run and filter with Microsoft.Testing.Platform options, not VSTest's `--filter` syntax:

```powershell
dotnet test -- --coverage --coverage-output-format cobertura
dotnet test -- --filter-method "*<TestMethodName>"
```

> Note on this repository: its tests also assert with **Shouldly**. Follow the existing
> projects' conventions when adding tests to them.

## Rules

- **Build test objects through factories or builders**, not inline in each test. Put them under
  `Tests/Factories` or similar, and let the factory use Bogus internally for object graphs and
  random-but-plausible defaults. Factory methods take optional parameters so a test overrides
  only the field it cares about.
- **Seed Bogus whenever you assert on a generated value** — `Randomizer.Seed = new Random(1234);`.
  A test that asserts on unseeded random data is a flake waiting to happen.
- **Keep ≥80 % unit-test coverage for Core and Server projects**, enforced in CI.
- **Do not add another test or assertion library without approval** via an ADR or an explicit
  issue/PR discussion that records the justification and impact. This includes snapshot-testing
  libraries and specialised generators.

## Anti-patterns

- Ad-hoc object construction scattered across test methods instead of a factory.
- Asserting on non-deterministic data.
- Over-mocking logic that a concrete object would exercise better — prefer pure domain tests
  with real objects where feasible, and save Moq for ports and external collaborators.
- Quietly introducing a fourth test dependency.

## The authoritative standard

The complete design document — including the worked `OrderFactory`, the seeding example, and
the Moq port setup — can be retrieved from the HexMaster coding standards MCP server with its
`get_document` tool, id **`unit-testing-with-xunit-moq-bogus`**. Fetch it when the rules above
do not settle the question; the document is the standard and this is a summary of it.
