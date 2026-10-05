# Native AOT (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

A default v9 application publishes with `PublishAot` and **zero** trim/AOT warnings. CI enforces this for the
sample in the repository and for a consumer project built against the packed NuGet packages.

## Setting up

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
</PropertyGroup>
```

```csharp
builder.Services.AddEasyNetQ("host=rabbitmq")
    .UseSystemTextJson(AppJson.Default)
    .UseRabbitMq(r => r.Consume(c => c.Queue("orders").Handle<OrderPlaced>(...)));

[JsonSerializable(typeof(OrderPlaced))]
internal partial class AppJson : JsonSerializerContext;
```

- **Pass a `JsonSerializerContext`** that covers your message types. Transports register their own contexts (the
  error-queue message, for example), and the default resolver combines all registered contexts.
- **The source generator** ships inside `EasyNetQ.Core`. It registers the message types it sees as type arguments of
  EasyNetQ calls (`Handle<T>`, `Message<T>`, `PublishAsync<T>` and so on) and intercepts `AddEasyNetQ(...)` to add them.
  Register types it cannot see with `MessageType<T>()` or `[MessageType]`.
- Requires .NET SDK 9.0.300 or later. A CS9137 build error means the package's `buildTransitive` props were not
  imported; check `ExcludeAssets`/`IncludeAssets` on the reference.

## What is AOT-safe

- The fluent API (`Consume`, `Publish`, `MessageType<T>`, `Lifecycle`).
- The generic `IBus` API: `PubSub`, `Rpc`, `SendReceive`, `Scheduler` (DLX + TTL and delayed-exchange) and
  `IAdvancedBus`.
- The `AutoSubscriber` through the generator: `AddEasyNetQ(...).AutoSubscribe("prefix")`, or
  `AutoSubscriber.SubscribeAsync(...)` with the generated `AutoSubscriberConsumers.All`. See [[Auto Subscriber]].

`Source/EasyNetQ.Examples.Aot` runs every one of these against a broker in CI.

## What is not AOT-safe

These 8.x-compatible APIs use reflection. They carry `[RequiresUnreferencedCode]` (and `[RequiresDynamicCode]` where
they emit code), so the compiler warns at the call site:

`AutoSubscriber.SubscribeAsync(Type[])`/`(Assembly[])` (the assembly scan), the
`AutoSubscriberConsumerInfo(Type, Type, Type)` constructor and its `ConsumeMethod`, the non-generic (`Type`-based)
`PubSub`/`Rpc`/`SendReceive`/`Scheduler` extensions, `UseLegacyTypeNaming`, `UseLegacyConventions`,
`UseAdvancedMessagePolymorphism`, `UseVersionedMessage`, `SystemTextJsonSerializer`/`SystemTextJsonSerializerV2`,
`LegacyTypeNameSerializer`, and the versioning and multiple-exchange strategies.

Runtime fallbacks (loading a type from its wire name, describing an unregistered type, reflection-based JSON) are
switched off under AOT, or when `EasyNetQ.RuntimeReflection.IsSupported` is `false`. They then throw an
`EasyNetQException` that names the type to register.

## Reference samples

- `Source/EasyNetQ.Examples.Aot`: the fluent API, the `IBus` API and the AutoSubscriber end to end, run against a broker in CI.
- `Source/EasyNetQ.Examples.SignalRAot`: the SignalR backplane across servers.
- `tests/package-consumer`: the AOT sample built against the packed packages.
