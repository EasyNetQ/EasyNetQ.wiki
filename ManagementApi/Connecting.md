Create a new instance of **EasyNetQ.Management.Client.ManagementClient**:

```csharp
var client = new ManagementClient(new Uri("http://localhost:15672"), "guest", "guest");
```

This doesn't actually connect to RabbitMQ, an HTTP request (or two) is made for each method that you call on the managementClient instance.