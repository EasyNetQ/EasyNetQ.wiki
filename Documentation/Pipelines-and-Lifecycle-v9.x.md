# Pipelines and Lifecycle (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

Everything in v9 runs through one middleware model. Publishing, consuming and connection lifecycle are pipelines
of steps, and every built-in feature (serialization, error handling, interceptors) is a step you can insert
around, replace or remove. This replaces 8.x's `ConsumePipelineBuilder`/`ProducePipelineBuilder`, the ack
strategies and the per-message events.

## Writing a step

```csharp
using EasyNetQ.Pipeline;

public sealed class TimingStep(ILogger<TimingStep> logger) : IMiddleware<ConsumeContext>
{
    public async ValueTask InvokeAsync(ConsumeContext context, PipelineStep<ConsumeContext> next)
    {
        var started = Stopwatch.GetTimestamp();
        await next(context);
        logger.LogInformation("{Queue} {Ack} in {Elapsed}", context.ReceivedInfo.Queue, context.Ack,
            Stopwatch.GetElapsedTime(started));
    }
}
```

Inline steps take a name: `Use("name", async (context, next) => { ...; await next(context); })`.

## Contexts

| Context | Carries |
|---|---|
| `ConsumeContext` | `Body`, `Properties`, `ReceivedInfo`, `MessageType`, `Message` (after deserialization), `Handler`, `Ack`, `Error`, `CancellationToken` |
| `PublishContext` | `Exchange`, `RoutingKey`, `Mandatory`, `PublisherConfirms`, `Properties`, `Message`, `MessageType`, `Body` (after serialization) |
| `LifecycleContext` | `Layer`, `Event`, `Reason`, `Error` |

Contexts are layered (connection → channel → consumer → message), so values set on an outer layer are visible to
inner ones but not the other way round. They are pooled: do not keep a reference after `next` returns.

## Adding steps

```csharp
// per consumer
.Consume(c => c.Queue("orders").Message(p => p.Use<TimingStep>()).Handle<OrderPlaced>(...))

// per publish definition: after SerializeStep, steps see the serialized body (compression, encryption)
.Publish(p => p.Exchange("orders").Message<OrderPlaced>("order.placed")
    .Pipeline(b => b.InsertAfter<SerializeStep, CompressStep>()))
```

| Method | Effect |
|---|---|
| `Use(step)`, `Use<T>()`, `Use<T>(sp => ...)` | append |
| `Prepend(step)` | run first |
| `InsertBefore<TMarker, T>()`, `InsertAfter<TMarker, T>()` | position relative to an existing step |
| `Replace<TMarker, T>()` | swap a built-in step |
| `Remove<TMarker>()`, `Remove(name)` | drop a step |

The generic overloads resolve the step from DI when the pipeline is built, and the step is then addressable by its own
type. The `Func<IServiceProvider, T>` overloads take a factory.

8.x `IProduceConsumeInterceptor`s (`GZipInterceptor`, `TripleDESInterceptor`) still work through
`UseConsumeInterceptors()` / `UseProduceInterceptors()`.

## Ack decisions

The pipeline settles each delivery from `context.Ack`:

| `AckDecision` | 8.x equivalent |
|---|---|
| `Ack` | `AckStrategies.Ack` |
| `NackRequeue` | `AckStrategies.NackWithRequeue` |
| `NackDiscard` | `AckStrategies.NackWithoutRequeue` |
| `Handled` | none: a step already settled the delivery itself |

## Lifecycle

Connection and consumer events run through their own pipeline, on every transport:

```csharp
builder.Services.AddEasyNetQ("host=rabbitmq")
    .Lifecycle(l => l.Use("alert", (context, next) =>
    {
        if (context.Event == LifecycleEvent.Blocked)
            logger.LogWarning("broker blocked publishing: {Reason}", context.Reason);
        return next(context);
    }));
```

| Layer | Events |
|---|---|
| Connection | `Connected`, `Recovered`, `Disconnected`, `Blocked`, `Unblocked`, `RecoveryError`, `CallbackError` |
| Consumer | `Started`, `Stopped`, `StartFailed`, `Cancelled` (the broker cancelled it: queue deleted, node lost, policy change) |

With no steps registered, notifications cost nothing. This replaces subscribing to `IEventBus`, which becomes internal
before 9.0.
