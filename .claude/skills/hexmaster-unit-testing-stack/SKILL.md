---
name: hexmaster-unit-testing-stack
description: Use when writing or changing unit tests, creating a test project, adding a test or assertion library package, constructing test data or fakes, or reviewing test coverage. Fixes the stack at xUnit plus Moq for collaborators and Bogus for data behind factories, and sets an 80 percent coverage floor.
license: MIT
metadata:
  author: HexMaster
  version: "1.0"
  source: hexmaster-coding-standards
  sourceDocumentId: unit-testing-with-xunit-moq-bogus
---

# Unit testing: xUnit, Moq, Bogus

HexMaster's unit-testing recommendation (status: **accepted**) fixes the test stack so it stays
minimal and identical across modules.

## The stack

- **xUnit** for every unit test project. Not NUnit, not MSTest.
- **Moq** for mocking interfaces and collaborators — reach for it when *interaction* behaviour
  is what the test is about.
- **Bogus** for realistic fake test data.
- **coverlet.collector** (or equivalent) to collect coverage in CI.

A test project references `Microsoft.NET.Test.Sdk`, `xunit`, and
`xunit.runner.visualstudio` (`PrivateAssets=all`), plus `coverlet.collector`
(`PrivateAssets=all`); Moq and Bogus go in only where tests actually need them.

> Note on this repository: it runs **xUnit v3 on Microsoft.Testing.Platform** (`xunit.v3`,
> `OutputType=Exe`, and the `"test": { "runner": "Microsoft.Testing.Platform" }` block in
> `global.json`) rather than the VSTest-bridge package set the standard's example shows, and it
> asserts with **Shouldly**. Follow the existing project's conventions when adding tests to it;
> apply the package list above when creating a *new* test project.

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
