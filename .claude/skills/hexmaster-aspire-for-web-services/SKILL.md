---
name: hexmaster-aspire-for-web-services
description: Use when starting a web-facing ASP.NET service (HTTP API, Blazor, gRPC), adding a dependency it needs to reach (database, cache, broker, AI service, external HTTP endpoint), or hand-writing telemetry, health checks, resilience policies or endpoint configuration in Program.cs. Directs you to take those from an Aspire AppHost and service defaults first.
license: MIT
metadata:
  author: HexMaster
  version: "1.0"
  source: hexmaster-coding-standards
  sourceDocumentId: adopt-aspire-for-aspnet-web-services
---

# Prefer .NET Aspire for web-facing ASP.NET services

HexMaster ADR 0003 (status: **accepted**) **strongly recommends — but does not mandate** —
.NET Aspire for every ASP.NET-hosted, web-enabled service. The point is that service discovery,
telemetry, structured logging, health checks and resilience policies get written by hand once
per service otherwise, inconsistently, and observability is what gets skipped.

## Applicability

- **Strongly recommended**: HTTP APIs, Web Apps, Blazor frontends, gRPC services — anything
  web-facing or acting as a service boundary.
- **Optional**: console tools, domain-only libraries, test harnesses, and small single-process
  prototypes. These may opt out without an ADR.

## The rule that bites in practice

**Before implementing a cross-cutting concern by hand, take it from Aspire.** If you are about
to hand-write OpenTelemetry wiring, a health-check surface, retry/timeout/circuit-breaker
policies for an outbound `HttpClient`, or a way to find another service's endpoint — that is
what `AddServiceDefaults()` provides, and writing your own is the thing this ADR exists to stop.

## Minimum adoption set

1. An **AppHost** project orchestrating the service and its dependencies.
2. **Telemetry** — logs, metrics, traces — via Aspire + OpenTelemetry exporters
   (see [[hexmaster-opentelemetry-observability]]).
3. A **health-check surface** per service and its dependencies, reachable locally.
4. **Resilience defaults** — retry, timeout, circuit breaker — on outbound calls.
5. **Service discovery variables** instead of hardcoded endpoints. No URL of another service
   appears in code or committed config.

## Structure and wiring

Aspire projects live under `src/Aspire/`:

```
src/Aspire/
  Company.Product.Aspire.AppHost/
  Company.Product.Aspire.ServiceDefaults/
```

Every web project calls `AddServiceDefaults()` before `Build()`, and maps the default endpoints
(`/health`, `/alive`) after:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();   // telemetry, health checks, resilience, service discovery
builder.Services.AddMyModule();

var app = builder.Build();

app.MapDefaultEndpoints();
app.MapMyEndpoints();

app.Run();
```

The AppHost references each API project and declares the infrastructure, wiring references and
startup ordering explicitly:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres");
var ordersDb = postgres.AddDatabase("ordersdb");

builder.AddProject<Projects.Company_Product_Orders_Api>("orders-api")
    .WithReference(ordersDb)
    .WaitFor(ordersDb);

builder.Build().Run();
```

Enable OTLP (or console) exporters early — diagnostics are the reason the AppHost is worth its
weight. Tag the adopting commit `feat: adopt aspire (ADR-0003)`.

## Adopt incrementally

Start with AppHost + service defaults. Add integrations (Redis, PostgreSQL, AI services) when a
dependency actually appears. Extend to production telemetry export only once things are stable.
Unused features stay dormant; defaults are overridable — but **document any deviation in an ADR
that references 0003**, rather than silently diverging.

## When to say no

The recommendation is not a mandate, and the accepted trade-offs are real: an extra project
raises solution complexity, and the opinionated defaults hide configuration that then has to be
learned to fine-tune. A single-process service with no dependencies to orchestrate can
reasonably decline — but say so explicitly, and still satisfy items 2–4 of the minimum adoption
set some other way, because those are about the service being observable and resilient rather
than about Aspire.

## The authoritative standard

The complete ADR — applicability levels, incremental path, alternatives considered, setup steps
and evaluation criteria — can be retrieved from the HexMaster coding standards MCP server with
its `get_document` tool, id **`adopt-aspire-for-aspnet-web-services`**. Fetch it when the rules
above do not settle the question; the document is the standard and this is a summary of it.
