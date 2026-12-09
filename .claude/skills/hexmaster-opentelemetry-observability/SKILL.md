---
name: hexmaster-opentelemetry-observability
description: Use when adding or changing a backend service's telemetry — wiring traces, metrics or logs in Program.cs, adding an ActivitySource or Meter, instrumenting a handler, tool or background service, choosing span and metric names or tag values, or reviewing whether new code is observable. Required for all backend services; forbids per-pillar vendor SDKs.
license: MIT
metadata:
  author: HexMaster
  version: "1.0"
  source: hexmaster-coding-standards
  sourceDocumentId: adopt-opentelemetry-for-observability
---

# OpenTelemetry is the observability framework

HexMaster ADR 0008 (status: **accepted**) **requires** every backend service — APIs, workers,
background services, microservices — to instrument all three pillars (traces, metrics, logs)
through OpenTelemetry. Not Jaeger's client for traces plus Prometheus for metrics plus a
logging vendor SDK: one framework, vendor-neutral exporters, so the backend can be swapped
without touching code.

## What must be instrumented

Automatically, via instrumentation packages: **inbound HTTP** (ASP.NET Core), **outbound HTTP**
(HttpClient), **database** (EF Core / ADO.NET), and **message queue** operations.

By hand: **application-level operations** and **key metrics**.

## Wiring it up

Standalone service (no Aspire):

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("ProjectName.Area")
        .AddOtlpExporter())
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddMeter("ProjectName.Area")
        .AddOtlpExporter());

builder.Logging.AddOpenTelemetry(logging => logging.AddOtlpExporter());
```

Under Aspire, `builder.AddServiceDefaults()` supplies all of this — see
[[hexmaster-aspire-for-web-services]]; do not hand-roll it alongside.

Exporter endpoints and service identity come from **environment variables**, never from code
or committed config: `OTEL_EXPORTER_OTLP_ENDPOINT` (or the per-signal
`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `..._METRICS_ENDPOINT`, `..._LOGS_ENDPOINT`),
`OTEL_SERVICE_NAME`, `OTEL_SERVICE_VERSION`.

## Activities (spans)

Hold the `ActivitySource` as a `private static readonly` field named for the area
(`new("ProjectName.Orders")`), start the activity in a `using`, tag it, and set status:

```csharp
using var activity = ActivitySource.StartActivity("CreateOrder", ActivityKind.Internal);
activity?.SetTag("order.customer_id", command.CustomerId);
try
{
    // ...
    activity?.SetStatus(ActivityStatusCode.Ok);
}
catch (Exception ex)
{
    activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
    activity?.RecordException(ex);
    throw;
}
```

**Do** create activities for: command/query handlers and use cases, operations with three or
more internal steps, external calls that no library instruments, background jobs and batch
processing, and complex domain operations.

**Do not** create activities for: trivial getters and property access, anything already
auto-instrumented (HTTP requests, EF queries), inner-loop iterations in a hot path, or pure
stateless calculations with no I/O.

## Metrics

Create them once in a dedicated metrics class from an injected `IMeterFactory`, with a name,
`unit`, and `description`:

```csharp
var meter = meterFactory.Create("ProjectName.Orders", "1.0.0");
_ordersCreated = meter.CreateCounter<long>("orders.created", unit: "{order}",
    description: "Total number of orders successfully created");
```

Counters for operation counts, histograms for duration and value distributions, gauges for
point-in-time values (queue depth, pool size, active requests).

**Do** emit metrics for: business KPIs, error rates, handler/query latency, cache hit rate,
resource usage, and SLIs. **Do not** emit a metric per log statement (metrics are aggregates,
not events), on a high-cardinality dimension, or for internal debug counters.

## Naming, tags, and cardinality

- Follow OpenTelemetry **semantic conventions** for anything standard: `http.method`,
  `http.status_code`, `http.route`, `db.system`, `db.operation`, `db.name`,
  `messaging.system`, `messaging.destination`.
- Prefix custom tags with the domain: `order.`, `payment.`, `customer.`.
- **Keep tag cardinality low and bounded.** `customer.tier=premium|standard|free` is a tag;
  `customer.id=<uuid>` is not — put per-entity identifiers on a span, never on a metric
  dimension.
- Names are descriptive, not abbreviated: `payment.method=credit_card`, not `pm=cc`.
- **Never** put PII, passwords, or tokens in a tag or a log message.

## Logs

Use structured logging with message templates so trace context (TraceId, SpanId) correlates
automatically:

```csharp
_logger.LogInformation("Order {OrderId} created for customer {CustomerId}", order.Id, command.CustomerId);
```

Configure the OTel logging provider with `IncludeFormattedMessage`, `IncludeScopes`, and
`ParseStateValues` enabled.

## Boilerplate and cost

Where handlers share a shape, wrap them in a decorator that opens the activity, sets status,
and records the exception, rather than repeating the block in each handler. Control data
volume with sampling per environment (100 % in dev, ~10 % in prod, and always sample errors)
— the overhead is typically under 5 % with sampling.

## Review expectations

A PR adding a handler is expected to create an activity with relevant tags; a PR adding a
business operation is expected to emit success/failure metrics. Reviewers check semantic
convention use and tag cardinality. Tests *should* verify activities are created — attach an
`ActivityListener` for the source under test and assert on the recorded activity's
`DisplayName` and `Tags`.

## The authoritative standard

The complete ADR — full worked handler, metrics class, decorator, worker-service wiring, and
the activity-assertion test — can be retrieved from the HexMaster coding standards MCP server
with its `get_document` tool, id **`adopt-opentelemetry-for-observability`**. Fetch it when the
rules above do not settle the question; the document is the standard and this is a summary of it.
