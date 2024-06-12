Welcome to EasyNetQ. This guide shows you how to get up and running with EasyNetQ in about 10 minutes.

You can find the code for this Quick Start on GitHub here: https://github.com/mikehadlow/EasyNetQTest

EasyNetQ is a simple to use client API for RabbitMQ. So first install RabbitMQ:

1. Install Erlang: https://www.erlang.org/downloads
2. Install the RabbitMQ server: http://www.rabbitmq.com/download.html
3. You'll probably want to enable the RabbitMQ management API too: http://www.rabbitmq.com/management.html
  Note: This requires System Restart here sometimes

Now you should be able to navigate to the RabbitMQ management URL:

    http://localhost:15672/

![RabbitMQ management UI](images/RabbitMQ_Management.png)

Next open your preferred IDE or code editor and create a new solution named EasyNetQTest with three C# projects:

    Messages   (Class Library)
    Publisher  (Console Application)
    Subscriber (Console Application)

Open the terminal and install EasyNetQ in both the Publisher and Subscriber projects by typing:

    dotnet add Publisher package EasyNetQ 
    dotnet add Subscriber package EasyNetQ

Then install EasyNetQ.Serialization.SystemTextJson in both the Publisher and Subscriber projects by typing:

    dotnet add Subscriber package EasyNetQ.Serialization.SystemTextJson
    dotnet add Publisher package EasyNetQ.Serialization.SystemTextJson

In the Messages project create a new class TextMessage.cs:

```c#
    namespace Messages
    {
        public class TextMessage
        {
            public string Text { get; set; } 
        }
    }
```

Add a reference to the Messages project to both the Publisher and Subscriber projects.

Your solution should look like this:

![Solution explorer](images/Quick-start-solution-explorer.png)

Open the Program.cs class in the Publisher project and type in the following code:

```c#
using EasyNetQ;
using Messages;
using Microsoft.Extensions.DependencyInjection;

namespace Publisher;

class Program
{
    static void Main(string[] args)
    {
        var serviceCollection = new ServiceCollection();
        serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJson();

        using var provider = serviceCollection.BuildServiceProvider();
        var bus = provider.GetRequiredService<IBus>();

        var input = String.Empty;
        Console.WriteLine("Enter a message. 'Quit' to quit.");
        while ((input = Console.ReadLine()) != "Quit")
        {
            bus.PubSub.Publish(new TextMessage { Text = input });
            Console.WriteLine("Message published!");
        }
    }
}
```

Open the other Program.cs class in the Subscriber project and type this code:

```c#
using EasyNetQ;
using Messages;
using Microsoft.Extensions.DependencyInjection;

namespace Subscriber;

class Program
{
    static void Main(string[] args)
    {
        var serviceCollection = new ServiceCollection();
        serviceCollection.AddEasyNetQ("host=localhost").UseSystemTextJson();

        using var provider = serviceCollection.BuildServiceProvider();
        var bus = provider.GetRequiredService<IBus>();

        bus.PubSub.Subscribe<TextMessage>("test", HandleTextMessage);
        Console.WriteLine("Listening for messages. Hit <return> to quit.");
        Console.ReadLine();
    }

    static void HandleTextMessage(TextMessage textMessage)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("Got message: {0}", textMessage.Text);
        Console.ResetColor();
    }
}
```

Now right click on the Subscriber project and select 'Set As StartUp project', then hit Ctrl-F5 (start without debugging) to launch the Subscriber console application. Repeat the same steps with the Publish project.

You should now have two console applications running with a lot of debugging information showing that EasyNetQ has successfully connected to your RabbitMQ server. Now type some messages into the publisher console application. You should see the Subscriber application report that it has received them.

![Publisher](images/Quick-start-publisher.png)

![Subscriber](images/Quick-start-subscriber.png)
