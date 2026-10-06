# EasyNetQ v9 Migration Guide

> **Pre-release.** v9 is available as `9.0.0-alpha.3`; details may change before 9.0. The canonical copy of this
> guide lives in the repository: [docs/MIGRATION-9.md](https://github.com/EasyNetQ/EasyNetQ/blob/132ffc09/docs/MIGRATION-9.md).

This guide helps you migrate from EasyNetQ 8.x to 9.x. For what changed and why, see [[EasyNetQ v9 Overview]].

## Table of Contents

1. [Upgrade in five steps](#upgrade-in-five-steps)
2. [Wire compatibility](#wire-compatibility-running-8x-and-9x-side-by-side)
3. [Source changes](#source-changes)
4. [Behavior changes](#behavior-changes)

**The short version:** most applications that use `IBus` (`PubSub`, `Rpc`, `SendReceive`, `Scheduler`) recompile with
few or no source changes, and keep talking to 8.x services on the wire. Code that touches the internals (custom
pipelines, ack strategies, the event bus, publisher-confirmation types) needs editing, and a handful of defaults
changed behavior. Everything new in v9 is opt-in; see [[EasyNetQ v9 Overview]].

## Upgrade in five steps

1. **Check the toolchain.** An SDK-style project and **.NET SDK 9.0.300 or later** (the source generator targets
   Roslyn 4.14). `packages.config` projects cannot run the generator: stay on 8.x there.
2. **Update the packages.** Every EasyNetQ package moves to the same 9.x version:

   ```xml
   <PackageReference Include="EasyNetQ" Version="9.0.0-alpha.3" />
   <!-- only if you used it in 8.x -->
   <PackageReference Include="EasyNetQ.Serialization.NewtonsoftJson" Version="9.0.0-alpha.3" />
   ```

   `EasyNetQ` now bundles `EasyNetQ.Core` (transport-agnostic) and `EasyNetQ.RabbitMQ`; keep referencing `EasyNetQ`.
   The source generator ships inside `EasyNetQ.Core`, so nothing else is needed.
3. **Rebuild everything that references EasyNetQ.** Types moved between assemblies: binary compatibility is gone even
   where source compatibility stays. A library compiled against 8.x will not load under 9.x.
4. **Fix the compile errors** with [source changes](#source-changes).
5. **Go through [behavior changes](#behavior-changes)** before deploying. Two of them change semantics silently:
   consumer concurrency and publishes interrupted by a reconnect.

## Wire compatibility: running 8.x and 9.x side by side

A rolling upgrade works: by default, 9.x names, routes and serializes messages the way 8.x does.

| | 8.x and 9.x |
|---|---|
| `type` property (wire name) | `Namespace.Type, Assembly`: the same `DefaultTypeNameSerializer` output |
| Exchange and queue names | same conventions (`Conventions` falls back to the type name, as in 8.x) |
| JSON written | System.Text.Json, `JsonSerializerDefaults.General` (PascalCase): same as 8.x's default `SystemTextJsonSerializerV2` |
| `UseNewtonsoftJson()`, `UseLegacyConventions()` | still available, same output |

Differences a peer can notice:

- 9.x no longer adds the `EasyNetQ.Confirmation.Id` header.
- 9.x **reads** JSON property names case-insensitively, so a camelCase body from another stack now populates the
  message instead of silently yielding default values. Writing is unchanged.
- A `byte[]` (or `ReadOnlyMemory<byte>`, `Memory<byte>`, `ArraySegment<byte>`) passed to `IAdvancedBus.PublishAsync`
  is sent as-is. In 8.x a `byte[]` bound to the typed overload and was published as a base64 JSON string.
- A wire name or alias you set with `MessageType<T>(m => m.WireName(...))` or `[MessageType("...")]` replaces the
  default `type`. Only use one once every consumer of that type runs 9.x, or give the 9.x consumers the old name as
  an alias.

## Source changes

### Removed types

| 8.x | 9.0 replacement |
|---|---|
| `AckStrategyAsync`, `AckStrategies`, `AckResult` | `AckDecision` (`Ack`, `NackRequeue`, `NackDiscard`, `Handled`) |
| `ConsumePipelineBuilder`, `ProducePipelineBuilder`, `ProduceContext` | `PipelineBuilder<ConsumeContext>` / `PipelineBuilder<PublishContext>`, steps are `IMiddleware<TContext>` |
| `DeliveredMessageEvent`, `AckEvent`, `PublishedMessageEvent` | a pipeline step (see [[Pipelines and Lifecycle v9.x]]) |
| `MessageConfirmationEvent`, `ChannelRecoveredEvent`, `ChannelShutdownEvent` | removed with the confirmation listener; connection events via `Lifecycle(...)` |
| `IPublishConfirmationListener`, `IPublishPendingConfirmation`, `PublishConfirmationListener`, `PublishInterruptedException` | RabbitMQ.Client tracks confirms (see [behavior changes](#behavior-changes)) |
| `MessageFactory` | `MessageTypeDescriptor<T>.CreateMessage` (legacy `IMessage` paths only) |
| `new MessageProperties(IReadOnlyBasicProperties)` | `BasicPropertiesMapper.FromBasicProperties` |
| `ReflectionHelpers`, the vendored `Sprache` parser | none (internal) |

No namespace was removed. One type moved: `ConsumeContext` is now in `EasyNetQ.Pipeline` (was `EasyNetQ.Consumer`).
New code needs `using EasyNetQ.Pipeline;` for `IMiddleware<T>`, the contexts and `LifecycleEvent`, and
`using EasyNetQ.Configuration;` for the fluent builder extensions (`Consume`, `Publish`, `UseRabbitMq`, `Lifecycle`).

### Ack strategies → `AckDecision`

Advanced-bus handlers and error strategies return a `ValueTask<AckDecision>` instead of a `Task<AckStrategyAsync>`.

```csharp
// 8.x
await bus.Advanced.ConsumeAsync(queue, async (body, properties, info) =>
{
    await HandleAsync(body);
    return AckStrategies.Ack;
});

// 9.0
await bus.Advanced.ConsumeAsync(queue, async (body, properties, info) =>
{
    await HandleAsync(body);
    return AckDecision.Ack;
});
```

`AckStrategies.NackWithRequeue` becomes `AckDecision.NackRequeue`; `NackWithoutRequeue` becomes `NackDiscard`.
`Handled` means the step already settled the delivery itself.

### Custom `IConsumeErrorStrategy`

Both methods return `ValueTask<AckDecision>`, take `EasyNetQ.Pipeline.ConsumeContext`, and receive the consumer's
cancellation token.

```csharp
public sealed class MyErrorStrategy : IConsumeErrorStrategy
{
    public ValueTask<AckDecision> HandleErrorAsync(ConsumeContext context, Exception exception, CancellationToken ct = default)
        => new(AckDecision.NackDiscard);

    public ValueTask<AckDecision> HandleCancelledAsync(ConsumeContext context, CancellationToken ct = default)
        => new(AckDecision.NackRequeue);
}
```

`DefaultConsumeErrorStrategy` lost its confirmation-listener constructor parameter.

### Pipelines and per-message events

8.x's `Func<ConsumeDelegate, ConsumeDelegate>` pipelines and its per-message events are replaced by one middleware
model for publishing, consuming and connection lifecycle:

```csharp
public sealed class TimingStep : IMiddleware<ConsumeContext>
{
    public async ValueTask InvokeAsync(ConsumeContext context, PipelineStep<ConsumeContext> next)
    {
        var started = Stopwatch.GetTimestamp();
        await next(context);
        Log(context.ReceivedInfo.Queue, context.Ack, Stopwatch.GetElapsedTime(started));
    }
}
```

- Consume side: `Consume(c => c.Message(p => p.Use<TimingStep>()))` per consumer. `context.Ack` holds the decision
  (what `AckEvent` reported); `context.Message` holds the deserialized message (what `DeliveredMessageEvent` reported).
- Publish side: `Publish(p => p.Pipeline(b => b.InsertAfter<SerializeStep, MyStep>()))`. Steps after `SerializeStep`
  see the serialized body, which is where compression or encryption belong (what `PublishedMessageEvent` reported).
- Inline: `Use("name", async (context, next) => { ...; await next(context); })`.
- `Use<T>()`, `InsertBefore<TMarker, T>()`, `InsertAfter<TMarker, T>()` and `Replace<TMarker, T>()` resolve the
  step from DI; the overloads taking `Func<IServiceProvider, T>` use a factory.
- `IProduceConsumeInterceptor` (`GZipInterceptor`, `TripleDESInterceptor`) still works:
  `UseConsumeInterceptors()` / `UseProduceInterceptors()` are now extensions on `PipelineBuilder<T>`.

### Connection events → lifecycle pipeline

Subscribing to `IEventBus` for connection events still compiles, but `IEventBus` becomes internal before 9.0 ships.
Move to the lifecycle pipeline, which works on every transport:

```csharp
services.AddEasyNetQ("host=rabbitmq")
    .Lifecycle(l => l.Use("log", (context, next) =>
    {
        if (context.Event == LifecycleEvent.Disconnected)
            logger.LogWarning("broker connection lost: {Reason}", context.Reason);
        return next(context);
    }));
```

Events: `Connected`, `Recovered`, `Disconnected`, `Blocked`, `Unblocked`, `RecoveryError`, `CallbackError`, and for
consumers `Started`, `Stopped`, `StartFailed`, `Cancelled`. `LifecycleContext` carries `Layer`, `Event`, `Reason`
and `Error`. With no steps registered, notifications cost nothing.

### Constructors of DI-built types

These only matter if you construct them yourself (tests, fakes, custom registrations):

- `Conventions` and `MessageDeliveryModeStrategy` take an `IMessageTypeRegistry`.
- `RabbitAdvancedBus` takes an `ITransport`; the confirmation-listener, dispatcher and consumer-factory parameters are gone.
- `ConsumerHostedService` takes `ConsumerHostOptions`, `ConsumerHostStatus` and a logger.

### Nullable annotations

The public API now says where `null` is possible; nothing was renamed or removed, so code compiles, but projects
with `<Nullable>enable</Nullable>` see new warnings where they dereference these without a check:

- `MessageProperties`: the string properties and `Headers`, whose values are `object?` (AMQP allows void field
  values); `HeadersPresent` guarantees `Headers` is non-null.
- `ISerializer.BytesToMessage` returns `object?` (a JSON `null` body, which 8.x publishers send for a null message), and
  the non-generic `RequestAsync`/`SubscribeAsync` pass `object?` (a responder or publisher may send null).
- Topology `arguments` (`Queue`, `Exchange`, `Binding` and the `IAdvancedBus` declare methods) and `.Arguments`.
- Optional parameters defaulting to `null` (the `exchangeType`/`type` of `ExchangeAttribute`/`QueueAttribute`,
  `AdvancedBusEventHandlers`, `CreateChannelAsync(options)`), unset `ConnectionConfiguration` properties and events,
  and members that can return `null` (`IMessage.GetBody()`, `QueueTypeConvention`, `ErrorQueueTypeConvention`).
- `ExchangeAttribute.Name`/`QueueAttribute.Name` are `null` only when set through the parameterless constructor (the
  convention picks the name); the `name` constructor parameter itself is non-nullable.
- `Try*` methods (`AsyncQueue<T>.TryDequeue`, `IMessageTypeRegistry.TryGetByWireName`/`TryResolveWireName`, property bag
  `TryGet`) carry `[MaybeNullWhen(false)]`.

### Serializers

- `IMessageSerializer` (generic, descriptor-based) is the primary interface. Existing `ISerializer` implementations,
  Newtonsoft included, keep working: they are wrapped in `LegacyMessageSerializerAdapter`.
- `QueueStats` moved from the RabbitMQ assembly to `EasyNetQ.Core` (same namespace).

## Behavior changes

Review each one; the right-hand column restores 8.x behavior where that is possible.

| Change | 8.x | 9.0 | Restore 8.x behavior |
|---|---|---|---|
| Consumer dispatch concurrency | `PrefetchCount` (concurrent, unordered) | **1** (ordered) | `consumerDispatcherConcurrency=<n>` in the connection string, or `ConnectionConfiguration.ConsumerDispatcherConcurrency` |
| Publish interrupted by a reconnect | silently republished | **fails to the caller** | retry in your code (`PublishInterruptedException` and the retry loop are gone) |
| Publisher confirms | EasyNetQ's listener | RabbitMQ.Client: `PublishAsync` completes on confirm, at most 128 outstanding confirms per channel | none needed |
| Per-request `PublisherConfirms` | `bool` (default silently disabled confirms on every high-level publish) | `bool?`; unset uses the connection setting | set it explicitly per request |
| Consumer restart after a channel error | polled every 5 s | immediate, event-driven; 60 s safety-net timer | none needed |
| Connection string | unknown keys ignored | **unknown keys throw** `EasyNetQException`; keys are case-insensitive | remove typos and obsolete keys |
| Fluent consumers' startup | n/a | in the background, retrying with backoff; host startup never blocks or crashes on a broker outage or a missing exchange | `ConsumerHost(o => o.WaitForStartup = true)` |
| JSON property names when reading | case-sensitive | case-insensitive | pass your own `JsonSerializerOptions` |
| `byte[]` body on `IAdvancedBus.PublishAsync` | serialized as a base64 JSON string | sent as-is | serialize it yourself |
| Failed message bodies in logs (event 601) | logged | not logged (error queues often hold personal data); event 600 still logs the failure | `UseRabbitMq(r => r.LogFailedMessageBodies())` |
| Unknown message type on a consumer | plain `EasyNetQException` before handler matching | `UnknownMessageTypeException` (subclass), logged once per queue and type; or handled by `HandleUnknown` | catch the base type |
| `[DeliveryMode]` on direct advanced publishes | ignored | stamped | remove the attribute |
| Topology operations | only channel acquisition honored the timeout | the whole operation honors it | none needed |
| Lifecycle steps during container shutdown | could see `Disconnected` and hit `ObjectDisposedException` | the host releases its connection first | none needed |

Code that publishes right after starting the host should `await IConsumerHostStatus.WaitForStartedAsync()` first,
because fluent consumers now start in the background.

Next: [[Fluent Configuration v9.x]], [[Pipelines and Lifecycle v9.x]], [[Native AOT v9.x]].
