# Observability (v9.x)

> v9 pre-release. Overview: [[EasyNetQ v9 Overview]].

EasyNetQ emits OpenTelemetry traces and metrics from an `ActivitySource` and a `Meter`, both named `EasyNetQ`. They
follow the OpenTelemetry messaging semantic conventions.

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddSource("EasyNetQ").AddSource("RabbitMQ.Client.*"))
    .WithMetrics(m => m.AddMeter("EasyNetQ"));
```

RabbitMQ.Client emits the wire-level spans; EasyNetQ adds the message-level layer: message type, ack decision and
error queue. Keep both sources enabled for a complete trace. Trace context travels in message headers, so a consumer's
span continues the publisher's trace.

## Metrics

| Instrument | Meaning |
|---|---|
| `messaging.client.sent.messages` | messages published |
| `messaging.client.consumed.messages` | messages delivered to consumers |
| `messaging.client.operation.duration` | duration of client operations (publish, settle) |
| `messaging.process.duration` | handler duration |
| `easynetq.consumer.messages`, `easynetq.consumer.in_flight` | per-consumer throughput and concurrency |

Attributes include `messaging.destination.name`, `easynetq.message.type` and `easynetq.ack.decision`.

## Options

Register a `TelemetryOptions` to change the defaults:

| Option | Default | |
|---|---|---|
| `RecordMessageType` | `true` | `easynetq.message.type` on spans and metrics |
| `RecordRoutingKey` | `false` | routing keys can have high cardinality |
| `RecordBodySize` | `false` | `messaging.message.body.size` on publish spans |
| `PropagateContext` | `Auto` | inject trace context into outgoing headers (`Auto`, `Always`, `Never`) |

The [[SignalR Backplane v9.x]] adds its own instruments to the same meter.
