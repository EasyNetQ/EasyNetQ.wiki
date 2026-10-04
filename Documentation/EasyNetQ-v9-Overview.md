# EasyNetQ v9 Overview

> **Pre-release.** `9.0.0-alpha.1` is on NuGet ([release notes](https://github.com/EasyNetQ/EasyNetQ/releases/tag/9.0.0-alpha.1)).
> Not for production yet; APIs may change before 9.0.

v9 rewrites EasyNetQ's internals around one middleware pipeline, a transport abstraction and a source generator,
and keeps the `IBus` API that 8.x applications use. Upgrading: [[EasyNetQ v9 Migration Guide]].

## Highlights

- **Drop-in for `IBus` users.** `PubSub`, `Rpc`, `SendReceive` and `Scheduler` keep their shape. Most apps
  recompile with few or no changes and stay wire-compatible with 8.x, so rolling upgrades work.
- **One middleware pipeline** for publishing, consuming and connection lifecycle: [[Pipelines and Lifecycle v9.x]].
- **Fluent configuration** of consumers, queues, exchanges and publish routes: [[Fluent Configuration v9.x]].
- **Interop** with other stacks: wire names, aliases, unknown and untyped messages: [[Message Types and Interop v9.x]].
- **Transport abstraction**: `EasyNetQ.Core` has no RabbitMQ dependency, and an in-memory transport runs the same
  code in tests: [[Testing with the In-Memory Transport v9.x]].
- **Native AOT**: a source generator replaces runtime reflection, with zero trim/AOT warnings: [[Native AOT v9.x]].
- **OpenTelemetry** traces and metrics: [[Observability v9.x]].
- **SignalR scale-out over RabbitMQ** instead of Redis: [[SignalR Backplane v9.x]].
- **Fewer allocations**: about 7 KB → 1.9 KB per message round trip through a real broker: [[Allocation Benchmarks v9.x]].

## Packages

| Package | Contents |
|---|---|
| `EasyNetQ` | bundle: `EasyNetQ.Core` + `EasyNetQ.RabbitMQ` + the 8.x compatibility APIs. Reference this one. |
| `EasyNetQ.Core` | transport-agnostic core; ships the source generator |
| `EasyNetQ.RabbitMQ` | RabbitMQ transport on RabbitMQ.Client 7 |
| `EasyNetQ.Transport.InMemory` | in-process broker for tests |
| `EasyNetQ.Serialization.NewtonsoftJson` | Newtonsoft.Json serializer |
| `EasyNetQ.AspNetCore.SignalR` | SignalR backplane |

Targets `netstandard2.0`, `net8.0`, `net9.0` and `net10.0`. Requires an SDK-style project and .NET SDK 9.0.300 or later.

```
dotnet add package EasyNetQ --version 9.0.0-alpha.1
```

## Design direction

v9 is built on a few rules. Each one is enforced by tests, not by review.

- **Everything is a pipeline step.** Connection, channel, consumer and handler are layers. Each feature
  (serialization, error handling, interceptors, confirms) is a step you can insert before or after, replace or
  remove. Lower layers cannot modify higher ones.
- **No reflection in Core.** A Roslyn source generator discovers message types and wires `AddEasyNetQ(...)` at
  compile time. The 8.x reflection APIs live on in the `EasyNetQ` bundle for compatibility, annotated so that AOT
  apps get a warning at the call site. Native AOT follows from this rule; it is not bolted on.
- **The transport is a library.** Core never references RabbitMQ.Client. Typed broker settings live under
  `UseRabbitMq(...)`; the generic top-level configuration exists for portable code and for back-compat.
- **Don't rebuild what RabbitMQ.Client 7 already does.** Publisher-confirm tracking, recovery and callbacks belong
  to the client; EasyNetQ adds the semantic layer. Tracing works the same way: the client emits wire spans, and
  EasyNetQ adds message-level spans and metrics.
- **Lifecycle pipelines replace the event bus** for connection and consumer events.
- **Allocation budgets only go down.** Every hot path has an allocation ceiling that tests enforce, and every
  development phase records its benchmark deltas.
- **Compatibility is best effort.** The API shape stays; signatures may break. A migration guide covers the
  difference, instead of an 8.x snapshot frozen alongside.
- **Reach stays.** `netstandard2.0` remains a target, built from the same assemblies, so .NET Framework 4.7.2+
  SDK-style projects keep working.
- **Dogfooded.** v9 runs in production consumers. Gaps found there are fixed in the library, not worked around in
  the apps.

## Known gaps before 9.0

- `IEventBus` becomes internal; move connection-event subscribers to `Lifecycle(...)` now.
- RabbitMQ hosts still use `DefaultRpc`. `TransportRpc` replaces it once it copies faulted requests to the error
  queue and resets non-durable reply subscriptions on reconnect.
- `PubSub`, `SendReceive` and the scheduler are not yet fluent definitions.
- The `netstandard2.0` build emits nullable-reference warnings; they have no functional impact.
- Timings will be re-baselined on a quiet machine. So far, only the allocation numbers are authoritative.

## v9 pages

1. [[EasyNetQ v9 Migration Guide]]
1. [[Fluent Configuration v9.x]]
1. [[Pipelines and Lifecycle v9.x]]
1. [[Message Types and Interop v9.x]]
1. [[Testing with the In-Memory Transport v9.x]]
1. [[Native AOT v9.x]]
1. [[Observability v9.x]]
1. [[SignalR Backplane v9.x]]
1. [[Allocation Benchmarks v9.x]]
