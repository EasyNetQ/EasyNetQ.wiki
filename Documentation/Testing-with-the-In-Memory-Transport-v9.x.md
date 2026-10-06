# Testing with the In-Memory Transport (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

`EasyNetQ.Core` talks to the broker through `ITransport`. `EasyNetQ.RabbitMQ` implements it for RabbitMQ;
`EasyNetQ.Transport.InMemory` implements it in-process, so tests run the real pipelines, serialization and handlers
without a broker or a container.

```
dotnet add package EasyNetQ.Transport.InMemory --version 9.0.0-alpha.3
```

```csharp
using EasyNetQ;
using EasyNetQ.Configuration;
using EasyNetQ.Transport;
using EasyNetQ.Transport.InMemory;

var received = new TaskCompletionSource<OrderPlaced>();

var services = new ServiceCollection();
services.AddLogging();
services.AddSingleton<ITransport>(new InMemoryTransport());
services.AddEasyNetQCore()
    .Publish(p => p.Exchange("orders").Message<OrderPlaced>("order.placed"))
    .Consume(c => c
        .Queue("billing.orders")
        .Bind("orders", "order.*")
        .Handle<OrderPlaced>((order, _) =>
        {
            received.TrySetResult(order);
            return new ValueTask<AckDecision>(AckDecision.Ack);
        }));

await using var provider = services.BuildServiceProvider();
foreach (var hosted in provider.GetServices<IHostedService>())
    await hosted.StartAsync(default);
await provider.GetRequiredService<IConsumerHostStatus>().WaitForStartedAsync();

await provider.GetRequiredService<IMessagePublisher>().PublishAsync(new OrderPlaced(7, "socks"));
var order = await received.Task.WaitAsync(TimeSpan.FromSeconds(5));
```

In an application, keep the configuration in one method and call it with `AddEasyNetQ(connectionString)` in
production and `AddEasyNetQCore()` plus `InMemoryTransport` in tests. Typed RabbitMQ settings under `UseRabbitMq(...)`
need the RabbitMQ transport; the generic `Consume`/`Publish` run on both.

The 8.x `IBus` API (`PubSub`, `Rpc`, `SendReceive`, `Scheduler`, the `AutoSubscriber`) runs in memory too: keep
`AddEasyNetQ(...)` and replace the transport.

```c#
services.AddEasyNetQ("host=localhost").AutoSubscribe("app");
services.RemoveAll<ITransport>();
services.AddSingleton<ITransport>(new InMemoryTransport());
```

## How close to RabbitMQ it is

- Topic, direct and fanout routing with AMQP pattern matching; server-named queues; redelivery on nack-requeue.
- Binding the same key twice binds once; unbinding does not drop messages routed concurrently through other bindings.
- A mandatory publish that reaches no queue throws `UnroutableMessageException`, as a returned message does on RabbitMQ
  (where `PublishReturnedException` derives from it).
- Deleting a queue cancels its consumers (`LifecycleEvent.Cancelled`).
- Request/response works through `TransportRpc`, and `IBus.Rpc` through `DefaultRpc`.
- Message TTL (`x-message-ttl` and the per-message expiration) and dead-lettering of expired messages
  (`x-dead-letter-exchange`, `x-dead-letter-routing-key`): the DLX + TTL scheduler (`FuturePublishAsync`) delivers
  after the delay, and an expired request is never delivered.

Share one `InMemoryBroker` between several `InMemoryTransport`s to simulate several services, or several servers of
one service (the [[SignalR Backplane v9.x]] tests do this).

Not simulated: broker policies, quorum/stream queue semantics, dead-lettering of rejected messages, connection failures.
Integration tests against a real broker are still needed for those.
