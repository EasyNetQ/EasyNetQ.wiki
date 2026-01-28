# EasyNetQ v8 Migration Guide

This guide will help you migrate your applications from EasyNetQ v7.x to v8.x. Version 8 represents a significant change in how EasyNetQ is configured and used, moving from a custom service container approach to the standard Microsoft.Extensions.DependencyInjection abstractions.

## Table of Contents

1. [Key Changes Overview](#key-changes-overview)
2. [Bus Creation](#bus-creation)
3. [Logging](#logging)
4. [Serialization](#serialization)
5. [Component Replacement](#component-replacement)
6. [AutoSubscriber](#autosubscriber)
7. [Configuration Options](#configuration-options)
8. [Consumer Error Strategies](#consumer-error-strategies)
9. [Breaking Changes](#breaking-changes)

## Key Changes Overview

The main changes in v8 are:

| Feature | v7.x | v8.x |
|---------|------|------|
| Bus Creation | `RabbitHutch.CreateBus()` | `services.AddEasyNetQ()` with DI |
| Logging | `EasyNetQ.Logging.ILogger` | `Microsoft.Extensions.Logging.ILogger` |
| Serialization | `EnableSystemTextJson()` | `UseSystemTextJson()` |
| Component Registration | `IServiceRegister` | `IServiceCollection` |
| DI Container | Custom LightInject wrapper | Standard Microsoft DI abstractions |

## Bus Creation

### v7.x Approach

```csharp
using var bus = RabbitHutch.CreateBus("host=localhost");
```

### v8.x Approach

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost");

using var provider = serviceCollection.BuildServiceProvider();
var bus = provider.GetRequiredService<IBus>();
```

### With .NET Generic Host

```csharp
using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((hostContext, services) =>
    {
        services.AddEasyNetQ("host=localhost");
    })
    .Build();

await host.RunAsync();
```

## Logging

### v7.x Approach

```csharp
var bus = RabbitHutch.CreateBus("host=localhost", register => register.EnableConsoleLogger());
```

Or with Microsoft logging:

```csharp
services.RegisterEasyNetQ("host=localhost", register => register.EnableMicrosoftLogging());
```

### v8.x Approach

v8.x uses standard Microsoft.Extensions.Logging:

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddLogging(builder => builder.AddConsole());
serviceCollection.AddEasyNetQ("host=localhost");

using var provider = serviceCollection.BuildServiceProvider();
```

Or with .NET Generic Host:

```csharp
using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((hostContext, services) =>
    {
        services.AddLogging(logging =>
        {
            logging.AddConsole();
            logging.AddDebug();
        });

        services.AddEasyNetQ("host=localhost");
    })
    .Build();
```

## Serialization

### v7.x Approach

System.Text.Json was an optional package:

```bash
dotnet add package EasyNetQ.Serialization.SystemTextJson
```

```csharp
var bus = RabbitHutch.CreateBus("host=localhost", s => s.EnableSystemTextJson());
```

### v8.x Approach

System.Text.Json is built-in and used by default:

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJson();

using var provider = serviceCollection.BuildServiceProvider();
var bus = provider.GetRequiredService<IBus>();
```

Available serialization options in v8:

```csharp
// Use System.Text.Json (v1 serializer)
serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJson();

// Use System.Text.Json with custom options
var options = new JsonSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase };
serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJson(options);

// Use System.Text.Json v2 serializer
serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJsonV2();

// Use System.Text.Json v2 with custom options
serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJsonV2(options);
```

## Component Replacement

### v7.x Approach

```csharp
var bus = RabbitHutch.CreateBus(
    "host=localhost", 
    services => services.Register<IConventions>(c => new MyCustomConventions(c.Resolve<ITypeNameSerializer>()))
);
```

### v8.x Approach

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost");
serviceCollection.AddSingleton<IConventions, MyCustomConventions>();

using var provider = serviceCollection.BuildServiceProvider();
var bus = provider.GetRequiredService<IBus>();
```

## AutoSubscriber

### v7.x Approach

```csharp
var bus = RabbitHutch.CreateBus("host=localhost");
var autoSubscriber = new AutoSubscriber(bus, "subscription_id_prefix");
autoSubscriber.Subscribe(Assembly.GetExecutingAssembly().GetTypes());
```

### v8.x Approach

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost");

using var provider = serviceCollection.BuildServiceProvider();
var bus = provider.GetRequiredService<IBus>();

var autoSubscriber = new AutoSubscriber(bus, provider, "subscription_id_prefix");
autoSubscriber.Subscribe(Assembly.GetExecutingAssembly().GetTypes());
```

Note that in v8, the `AutoSubscriber` constructor requires an `IServiceProvider` as the second parameter.

## Configuration Options

### Legacy Conventions

#### v7.x

```csharp
var bus = RabbitHutch.CreateBus("host=localhost", x => x.EnableLegacyTypeNaming());
var bus = RabbitHutch.CreateBus("host=localhost", x => x.EnableLegacyRpcConventions());
var bus = RabbitHutch.CreateBus("host=localhost", x => x.EnableLegacyConventions());
```

#### v8.x

```csharp
serviceCollection.AddEasyNetQ("host=localhost").UseLegacyTypeNaming();
serviceCollection.AddEasyNetQ("host=localhost").UseLegacyRpcConventions();
serviceCollection.AddEasyNetQ("host=localhost").UseLegacyConventions();
```

### Delayed Exchange Scheduler

#### v7.x

```csharp
var bus = RabbitHutch.CreateBus("host=localhost", x => x.EnableDelayedExchangeScheduler());
```

#### v8.x

```csharp
serviceCollection.AddEasyNetQ("host=localhost").UseDelayedExchangeScheduler();
```

### Versioned Messages

#### v7.x

```csharp
var bus = RabbitHutch.CreateBus("host=localhost", x => x.EnableMessageVersioning());
```

#### v8.x

```csharp
serviceCollection.AddEasyNetQ("host=localhost").UseVersionedMessage();
```

### Advanced Message Polymorphism

#### v7.x

```csharp
var bus = RabbitHutch.CreateBus("host=localhost", x => x.EnableAdvancedMessagePolymorphism());
```

#### v8.x

```csharp
serviceCollection.AddEasyNetQ("host=localhost").UseAdvancedMessagePolymorphism();
```

### Multi-Channel Dispatcher

In v8.x, you can configure EasyNetQ to use multiple channels for dispatching commands:

```csharp
serviceCollection.AddEasyNetQ("host=localhost")
    .UseMultiChannelClientCommandDispatcher(channelsCount: 10);
```

### Consumer Error Strategies

In v8.x, you can configure different error handling strategies:

```csharp
// Always acknowledge messages, even on error
serviceCollection.AddEasyNetQ("host=localhost")
    .UseAlwaysAckConsumerErrorStrategy();

// Always negative acknowledge with requeue on error
serviceCollection.AddEasyNetQ("host=localhost")
    .UseAlwaysNackWithRequeueConsumerErrorStrategy();

// Always negative acknowledge without requeue on error
serviceCollection.AddEasyNetQ("host=localhost")
    .UseAlwaysNackWithoutRequeueConsumerErrorStrategy();
```

## Breaking Changes

### 1. Removal of `RabbitHutch.CreateBus` Overloads

The static `RabbitHutch.CreateBus` methods have been replaced with extension methods on `IServiceCollection`.

**Migration:** Use `services.AddEasyNetQ(connectionString)` instead.

### 2. Logging Abstraction Changed

`EasyNetQ.Logging.ILogger` has been replaced with `Microsoft.Extensions.Logging.ILogger<T>`.

**Migration:** Use standard Microsoft logging packages and configuration.

### 3. Newtonsoft.Json Removed

Newtonsoft.Json is no longer a dependency. System.Text.Json is used by default.

**Migration:** Use `UseSystemTextJson()` or `UseSystemTextJsonV2()` extension methods.

### 4. AutoSubscriber Constructor Changed

The `AutoSubscriber` constructor now requires an `IServiceProvider` parameter.

**Migration:** Pass the service provider when creating the AutoSubscriber instance.

### 5. Configuration Method Names Changed

- `EnableLegacyTypeNaming()` → `UseLegacyTypeNaming()`
- `EnableLegacyRpcConventions()` → `UseLegacyRpcConventions()`
- `EnableLegacyConventions()` → `UseLegacyConventions()`
- `EnableDelayedExchangeScheduler()` → `UseDelayedExchangeScheduler()`
- `EnableMessageVersioning()` → `UseVersionedMessage()`
- `EnableAdvancedMessagePolymorphism()` → `UseAdvancedMessagePolymorphism()`

### 6. No More `IServiceRegister`

The custom `IServiceRegister` interface has been replaced with standard `IServiceCollection`.

**Migration:** Use standard DI registration methods like `services.AddSingleton<T>()`.

## Quick Reference: Common Scenarios

### Basic Setup

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost");
using var provider = serviceCollection.BuildServiceProvider();
var bus = provider.GetRequiredService<IBus>();
```

### With Logging

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddLogging(b => b.AddConsole());
serviceCollection.AddEasyNetQ("host=localhost");
using var provider = serviceCollection.BuildServiceProvider();
```

### With System.Text.Json

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJson();
using var provider = serviceCollection.BuildServiceProvider();
```

### With Legacy Conventions

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost").UseLegacyConventions();
using var provider = serviceCollection.BuildServiceProvider();
```

### With Custom Component

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddEasyNetQ("host=localhost");
serviceCollection.AddSingleton<ISerializer, MySerializer>();
using var provider = serviceCollection.BuildServiceProvider();
```

## Additional Resources

- [[Connecting to RabbitMQ|Connecting-to-RabbitMQ]]
- [[Logging v8.x|Logging-v8.x]]
- [[Auto Subscriber v8.x|Auto-Subscriber-v8.x]]
- [[Using Alternative DI Containers|Using-Alternative-DI-Containers]]

For more details, see the individual documentation pages linked above.
