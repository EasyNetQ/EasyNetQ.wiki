## Logging v8.x

`EasyNetQ` v8.x leverages the [Microsoft Logging abstraction](https://docs.microsoft.com/en-us/dotnet/core/extensions/logging), enabling seamless integration with a variety of logging frameworks such as Serilog, Log4Net, NLog, and others via the `Microsoft.Extensions.Logging` package.

The simplest way to integrate logging into a modern [.NET Generic Host](https://docs.microsoft.com/en-us/dotnet/core/extensions/generic-host) project is by installing the [Microsoft.Extensions.Logging](https://www.nuget.org/packages/Microsoft.Extensions.Logging) and [Microsoft.Extensions.Logging.Console](https://www.nuget.org/packages/Microsoft.Extensions.Logging.Console) packages. You can then set up the host services as follows:

```csharp
using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((hostContext, services) =>
    {
        services.AddLogging(logging =>
        {
            logging.AddConsole();
        });

        services.AddEasyNetQ("host=localhost");
    })
    .Build();

await host.RunAsync();
```

Additionally, you can manually configure logging using `Microsoft.Extensions.Logging` with `EasyNetQ` for more control and detailed setup as follows:

```csharp
ServiceCollection serviceCollection = new ServiceCollection();
serviceCollection.AddLogging(builder => builder.AddConsole());
serviceCollection.AddEasyNetQ("host=localhost");

using var provider = serviceCollection.BuildServiceProvider();

var loggerFactory = provider.GetRequiredService<ILoggerFactory>();
var logger = loggerFactory.CreateLogger<Program>();

// Use the logger methods obtained from the LoggerExtensions as needed
```

Moreover, you can register a custom `Logger` by following the instructions from the standard Microsoft Logging [custom-logging-provider](https://learn.microsoft.com/en-us/dotnet/core/extensions/custom-logging-provider).