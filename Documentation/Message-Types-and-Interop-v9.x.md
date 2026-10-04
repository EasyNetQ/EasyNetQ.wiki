# Message Types and Interop (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

Every message carries a **wire name** in the AMQP `type` property; consumers use it to pick a handler. By default
it is the 8.x name (`Namespace.Type, Assembly`), so v8 and v9 services interoperate unchanged.

## Stable wire names

A CLR name ties the contract to your namespace and assembly. Give a type a name of its own:

```csharp
[MessageType("orders.placed.v1", Aliases = new[] { "MyCompany.Orders.OrderPlaced, MyCompany.Orders" })]
public sealed record OrderPlaced(Guid Id, string Region);
```

or in configuration:

```csharp
.MessageType<OrderPlaced>(m => m.WireName("orders.placed.v1").Alias("MyCompany.Orders.OrderPlaced, MyCompany.Orders"))
```

- The **wire name** is what publishes stamp and consumers match.
- **Aliases** are additional names accepted on the way in. Use them to rename a type without breaking older
  publishers, or to accept the `Type.FullName` that a Wolverine or MassTransit peer sends.
- A wire name that would resolve to two types fails at startup.
- The source generator reads `[MessageType]`, so this is AOT-safe.

To keep a type's own name while publishing one route under a contract name:

```csharp
.Publish(p => p.Exchange("x").Message<OrderPlaced>("key", r => r.WireName("partner.order.v2")))
```

Roll a new wire name out in two steps: give consumers the new name as an alias first, then switch the publishers.

## Unknown messages

A queue shared with other systems receives types this process cannot load. Without a fallback they fail with
`UnknownMessageTypeException`, logged once per queue and type name. `HandleUnknown` receives them as raw bytes instead:

```csharp
.Consume(c => c
    .Queue("audit")
    .Handle<OrderPlaced>(...)
    .HandleUnknown((body, context) =>
    {
        archive.Store(context.Properties.Type, body);
        return new ValueTask<AckDecision>(AckDecision.Ack);
    }))
```

`HandleUnknown` also catches known types the consumer has no handler for. Their body is not deserialized.

## Untyped messages

Plain AMQP clients, shovels and non-.NET peers often send no `type` at all. Such a message goes to the consumer's
only handler. If the consumer has several handlers, `DefaultMessageType<T>()` picks one; otherwise the message goes
to `HandleUnknown`.

## JSON from other stacks

The default System.Text.Json options read property names case-insensitively, so `{"orderId": 1}` from a camelCase
producer binds to `OrderId`. Writing is unchanged (PascalCase). Options you pass yourself are used as given.
