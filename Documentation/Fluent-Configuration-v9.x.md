# Fluent Configuration (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

v9 lets you declare consumers, queues, exchanges and publish routes once, at startup, next to `AddEasyNetQ(...)`. The
`IBus` API from 8.x keeps working alongside it; use whichever fits.

```csharp
using EasyNetQ;
using EasyNetQ.Configuration;

builder.Services.AddEasyNetQ("host=rabbitmq")
    .UseRabbitMq(r => r
        .ErrorQueue("orders.errors", q => q.Quorum())
        .Publish(p => p
            .Exchange("orders", e => e.Topic())
            .Message<OrderPlaced>(o => $"order.{o.Region}")
            .Message<OrderCancelled>("order.cancelled"))
        .Consume(c => c
            .Queue("billing.orders", q => q.Quorum().DeadLetterExchange("orders.dlx"))
            .Bind("orders", "order.*", e => e.Topic())
            .PrefetchCount(32)
            .Handle<OrderPlaced>(async (order, context) =>
            {
                await billing.ChargeAsync(order, context.CancellationToken);
                return AckDecision.Ack;
            })
            .Handle<OrderCancelled>((order, ct) => billing.RefundAsync(order, ct))));
```

## Publishing

Inject `IMessagePublisher` and publish the message; its route picks the exchange and routing key:

```csharp
await publisher.PublishAsync(new OrderPlaced(id, "eu"), cancellationToken);
```

- A route uses a fixed routing key (`Message<T>("key")`) or derives one per message (`Message<T>(m => ...)`, typed,
  no boxing). `PublishAsync(message, routingKey)` overrides it per call.
- The exchange is declared on first publish. Use `ExistingExchange("name")` for an exchange another application owns.
- A message type publishes through exactly one route. Publishing a type without one throws.
- `Mandatory()`, `PublisherConfirms()` and `Pipeline(...)` apply per publish definition.

## Consuming

- `Queue(name, q => ...)` declares the queue. `ExistingQueue(name)` uses one that is already declared.
- `Bind(exchange, key, e => ...)` declares the exchange and binds to it. `BindExisting(exchange, key)` binds to an
  exchange another application declares.
- Handlers return an `AckDecision` (`Ack`, `NackRequeue`, `NackDiscard`, `Handled`). The
  `(message, cancellationToken) => Task` overload acks on success. An exception goes to the error strategy.
- One consumer can handle several message types; [[Message Types and Interop v9.x]] covers unknown and untyped
  messages.
- `Serializer(...)` sets a serializer for this consumer only. `Message(p => ...)` adds consume middleware
  ([[Pipelines and Lifecycle v9.x]]).
- RabbitMQ-only consumer settings: `ConsumerTag`, `ExclusiveConsumer`, `ConsumerArgument`.

## Typed RabbitMQ settings

| Queue (`q => q...`) | Exchange (`e => e...`) |
|---|---|
| `Quorum()`, `Classic()`, `Stream()` | `Topic()`, `Direct()`, `Fanout()` |
| `Durable()`, `Exclusive()`, `AutoDelete()` | `Durable()`, `AutoDelete()` |
| `DeadLetterExchange()`, `DeadLetterRoutingKey()` | `AlternateExchange()` |
| `MessageTtl()`, `Expires()`, `MaxLength()`, `MaxLengthBytes()`, `MaxPriority()` | `Argument(name, value)` |
| `SingleActiveConsumer()`, `Argument(name, value)` | |

## Error queue

`ErrorQueue(q => q.Quorum())` declares the bus-wide error queue with typed arguments; quorum keeps failed messages
safe if a node is lost. `ErrorQueue("app.errors", q => ...)` also renames the queue and its exchange (default
`EasyNetQ_Default_Error_Queue`), for brokers that scope permissions by name. Message bodies of failed messages are not
logged unless you opt in with `LogFailedMessageBodies()`.

## Startup

Consumers start in a hosted service, in the background. A broker outage or a missing exchange does not block or crash
the host: each consumer retries with backoff until it runs.

```csharp
builder.Services.AddEasyNetQ("host=rabbitmq")
    .ConsumerHost(o =>
    {
        o.RetryDelay = TimeSpan.FromSeconds(1);
        o.MaxRetryDelay = TimeSpan.FromSeconds(30);
        o.WaitForStartup = false;   // true restores blocking startup
    });
```

`IConsumerHostStatus` (`IsStarted`, `PendingConsumers`, `LastError`, `WaitForStartedAsync`) serves readiness checks
and tests. Failures also raise `LifecycleEvent.StartFailed`.

## Transport-agnostic configuration

`Consume(...)` and `Publish(...)` exist on the builder itself, without `UseRabbitMq`, for code that must not depend
on RabbitMQ. With `AddEasyNetQCore()` and another `ITransport`, the same configuration runs on it:
[[Testing with the In-Memory Transport v9.x]].
