# Allocation Benchmarks (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

v9 was built in phases, and every phase measured the hot paths against the 8.x baseline. This page summarizes those
results. Raw BenchmarkDotNet output per phase is in the repository under
[`Source/EasyNetQ.Benchmarks/results/`](https://github.com/EasyNetQ/EasyNetQ/tree/6bc73739/Source/EasyNetQ.Benchmarks/results).

**Allocations are exact and deterministic. Timings are not**: later phases ran on a busy machine, so this page reports
bytes, and quotes timings only where the machine was quiet.

## Summary: 8.x vs 9.0

Bytes allocated per message, from BenchmarkDotNet on .NET 10 (Apple M3 Max, arm64):

| Path | 8.x | 9.0 | Change |
|---|---:|---:|---:|
| Consume, small message | 208 B | 64 B | −69 % |
| Consume, medium message | 1,776 B | 1,632 B | −8 % |
| Consume, large message | 13,664 B | 13,520 B | −1 % |
| Publish (advanced API), small | 408 B | 264 B | −35 % |
| Publish (advanced API), medium / large | 720 B | 576 B | −20 % |
| Publish (`PubSub`), small | 408 B | 264 B | −35 % |
| Publish + consume, real RabbitMQ broker (whole stack incl. RabbitMQ.Client) | 6,992 B | 1.88 KB | −72 % |
| Pipeline plumbing with a no-op handler | n/a | 0 B | |

The pipeline's fixed cost dropped by 144 B per message on each side. What remains on the consume path is the
deserialized message itself: a small message allocates exactly its own object graph (64 B), nothing more. Medium and
large messages are dominated by their payload, so the relative gain is small there.

## What removed the bytes

| Phase | Change | Effect |
|---|---|---|
| 0 | 8.x baseline on .NET 10 | reference point |
| 1 | layered pooled contexts, one pipeline, `AckDecision` | totals unchanged; new plumbing allocation-free (0 B), gated |
| 2 | message type registry, typed dispatch, generic serializer | the per-message `Message<T>` envelope (144 B) gone from both paths; real-broker round trip 6.75 KB → 1.88 KB |
| 3 | source generator, reflection removed from hot paths, `LoggerMessage` logging | allocations unchanged; reflection and uncached type walks removed |
| 4 | Core/RabbitMQ split, RabbitMQ.Client 7 confirm tracking, OpenTelemetry | unchanged; confirmed publishes add ~0 over the raw client |
| 5 | transport abstraction, fluent API, serialization inside the pipeline, lifecycle pipeline | unchanged: the new machinery costs 0 B on the hot paths |

## Allocation gates

The numbers above are enforced, not just measured. `Source/EasyNetQ.AllocationTests` asserts the bytes allocated
per iteration against `Ceilings.cs`. The ceilings are a ratchet: a change may lower them, never raise them.

| Gate | Ceiling |
|---|---:|
| Consume small / medium / large | 64 / 1,632 / 13,520 B |
| Publish, advanced API, small | 264 B |
| Publish, `PubSub`, small | 328 B |
| Pipeline plumbing, no-op terminal | 0 B |
| Property bag get/set, inherited context lookup | 0 B |
| Event bus publish, 0 or 1 subscribers | 0 B |

The `PubSub` gate measures more of the call than the benchmark does (`PublishConfiguration` included). It rose by
8 B in phase 4, when per-request `PublisherConfirms` became `bool?` so that an unset value no longer silently turns
confirms off. That is the only time a ceiling went up, and it was a correctness fix.

## Serializers

| Serializer (small / medium / large message) | Serialize | Deserialize |
|---|---:|---:|
| System.Text.Json (default) | 48 / 360 / 360 B | 64 / 1,632 / 13,520 B |
| Newtonsoft.Json | 2,624 / 2,896 / 11,640 B | 3,648 / 4,856 / 20,424 B |

System.Text.Json is the default and the only AOT-compatible choice. Newtonsoft.Json allocates 1.5–55× more per
message and stays available for compatibility.

## Other measurements

- **Confirmed publishes** (phase 4, real broker): sequential 225 µs and 3.5 KB per publish, dominated by the broker
  round trip. With 16 publishes in flight, 26.8 µs per publish, 8.4× the sequential throughput. EasyNetQ adds no
  measurable overhead over RabbitMQ.Client's own confirm tracking.
- **RPC round trip, in-memory transport** (phase 5): 7.3 µs and 2.45 KB per request/response, including two full
  deliveries.
- **Type-name lookup**: 2.7 ns to serialize and 9.7 ns to resolve, allocation-free. The registry keeps those
  numbers while removing the reflection behind them.

## Running them

```
dotnet run --project Source/EasyNetQ.Benchmarks -c Release -f net10.0 -- --filter '*'
dotnet test Source/EasyNetQ.AllocationTests -c Release
```

The end-to-end suite needs a broker: set `EASYNETQ_BENCH_RABBIT=host=localhost:5673` and use an isolated container,
not a shared broker.
