---
title: "Unit testing with xUnit, Moq and Bogus"
date: 2025-11-12
status: Accepted
tags: [testing, xunit, moq, bogus, unit-testing]
---
# Recommendation: Unit Testing with xUnit, Moq, and Bogus
---
## Purpose
Provide consistent, lightweight, and capable unit testing guidance for .NET 11 C# projects in this repository and projects following these guidelines.

## Recommendation
- Test framework: Use **xUnit v3** (the `xunit.v3` package) for all unit test projects, running on Microsoft.Testing.Platform. Do not start new test projects on xUnit v2 (the `xunit` package).
- Mocking: You may depend on Moq for mocking interfaces and collaborators.
- Test data: Use Bogus to generate realistic fake data. Prefer deterministic seeds in tests that assert on generated values.
- Data factories: Encapsulate test object creation behind factory methods or builder classes. Configure factories to use Bogus internally for object graphs and random-but-plausible defaults.
- Coverage: Maintain ≥80% unit test coverage for Core and Server (as per Testing Strategy). Enforce it in CI with the Microsoft.Testing.Platform coverage extension, `Microsoft.Testing.Extensions.CodeCoverage`, or with `coverlet.MTP`. `coverlet.collector` is a VSTest data collector and does not work on Microsoft.Testing.Platform.
- Dependency hygiene: Avoid adding other test libraries without explicit approval via an ADR or issue/PR discussion. Keep the test stack minimal and standard across modules.

## Rationale
- xUnit integrates well with .NET tooling, offers parallelization controls, and a simple attribute model.
- xUnit v3 is the actively developed line. Its test projects are standalone executables on Microsoft.Testing.Platform, which the .NET 10 SDK and later run natively from `dotnet test`. This removes the VSTest host and the `Microsoft.NET.Test.Sdk` dependency. v3 also adds `TestContext.Current` and its `CancellationToken`, and dynamically skippable tests.
- Moq is widely used, ergonomic for interface mocking, and reduces brittle hand-written fakes when interaction behavior matters.
- Bogus produces realistic values and can reduce duplication in test data setup. Centralized factories improve readability and encourage reuse.

## Usage Patterns

### Project setup (example)
- Test project targets net11.0 and sets `<OutputType>Exe</OutputType>`. xUnit v3 test projects are executables.
- References: `xunit.v3`, `Microsoft.Testing.Extensions.CodeCoverage` for coverage, and `xunit.runner.visualstudio` only where an IDE still discovers tests through VSTest. Do **not** reference `Microsoft.NET.Test.Sdk`, `xunit` (v2) or `coverlet.collector`.
- Optionally reference Moq and Bogus as needed by the tests.
- `global.json` at the repository root opts `dotnet test` into Microsoft.Testing.Platform. Without it, the .NET 10+ SDK runs `dotnet test` in VSTest mode, which v3 test projects do not support, and `--coverage` is not recognised.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="xunit.runner.visualstudio" />
    <PackageReference Include="Microsoft.Testing.Extensions.CodeCoverage" />
    <PackageReference Include="Moq" />
    <PackageReference Include="Bogus" />
  </ItemGroup>
  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

Versions are left out above. Pin them, either on each reference or centrally in `Directory.Packages.props`, and never use floating versions. Use `xunit.v3` 4.x or later.

```json
{
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

Run with coverage, and filter with xUnit's own options, not VSTest's `--filter` syntax:

```powershell
dotnet test -- --coverage --coverage-output-format cobertura
dotnet test -- --filter-class "*OrderFactoryTests"
dotnet test -- --filter-method "*CreateOrder_UsesDeterministicData_WhenSeeded"
```

### Migrating an existing xUnit v2 project
1. Replace `xunit` with `xunit.v3`, and remove `Microsoft.NET.Test.Sdk` and `coverlet.collector`.
2. Add `<OutputType>Exe</OutputType>` and the `global.json` test-runner block.
3. Replace `ITestOutputHelper` imports from `Xunit.Abstractions` with `Xunit`, and make async lifetime methods (`IAsyncLifetime`) return `ValueTask`.
4. Rewrite CI filter and coverage arguments as shown above.

### Factory pattern (recommended)
Place factories under `Tests/Factories` or similar.

```csharp
public static class OrderFactory
{
    private static readonly Faker faker = new();

    public static Order Create(
        Guid? id = null,
        Customer? customer = null,
        IReadOnlyList<OrderLine>? lines = null)
    {
        var cust = customer ?? new Customer(faker.Random.Guid(), faker.Person.FullName);
        var orderLines = lines ?? Enumerable.Range(0, faker.Random.Int(1, 3))
            .Select(_ => new OrderLine(faker.Commerce.Ean13(), faker.Random.Int(1,5)))
            .ToList();
        return Order.Create(id ?? Guid.NewGuid(), cust, orderLines);
    }
}
```

Configure a deterministic seed when asserting on specific values:

```csharp
[Fact]
public void CreateOrder_UsesDeterministicData_WhenSeeded()
{
    Randomizer.Seed = new Random(1234); // Bogus deterministic seed
    var order = OrderFactory.Create();
    Assert.NotNull(order);
}
```

### Using Moq for ports

```csharp
var repo = new Mock<IOrderRepository>();
repo.Setup(r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()))
    .Returns(Task.CompletedTask);
```

## Anti-patterns to avoid
- Spreading ad-hoc object construction across tests; use factories/builders.
- Relying on random non-deterministic data for assertions; seed when asserting values.
- Over-mocking behavior that’s better validated via domain logic; prefer pure domain tests with concrete objects where feasible.
- Introducing additional test frameworks or assertion libraries without prior approval.

## Approval for additional dependencies
If you need additional test libraries (snapshot testing, specialized generators, etc.), open an ADR or GitHub issue to request approval before adding the dependency. Include justification and impact.

## References
- ADR 0011: Adopt .NET 11
- Testing Strategy in `.github/copilot-instructions.md`
- Moq: https://github.com/moq/moq
- Bogus: https://github.com/bchavez/Bogus
- xUnit: https://xunit.net/
- xUnit v3 on Microsoft.Testing.Platform: https://xunit.net/docs/getting-started/v3/microsoft-testing-platform
- Code coverage with Microsoft.Testing.Platform (Microsoft Learn)
