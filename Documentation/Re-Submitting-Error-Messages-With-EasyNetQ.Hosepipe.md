The EasyNetQ queue management utility. Use it to grab messages from queues and re-publish them. Also use it to inspect error queue messages and retry them.

### Usage:

    EasyNetQ.Hosepipe.exe <command> [<option:value> ..]

### Commands

	dump	Dump all the messages in a queue to the given directory
			Note: this creates three files for each message:

			The message body:
			<queue_name>.n.message.txt

			The basic properties for the message:
			<queue_name>.n.properties.txt

			The infomation needed to republish the message, including the exchange name
			and routing key:
			<queue_name>.n.info.txt

	insert	Republish all the messages in a given directory

	err		Dump all the EasyNetQ error messages to the given directory

	retry	Retry any EasyNetQ error messages in the given directory
			Note this ignores the *.properties.txt and *.info.txt files
			because the properties and info are contained in the error message
			itself

	?		Output this usage message

### Options

	s	the RabbitMQ broker (server) to connect to. Default is 'localhost'
	v	the virtual host. Default is '/'
	u	the username to connect with. Default is 'guest'
	p	the password to connect with. Default is 'guest'
	q	the queue name to take messages from, or publish them to.
	o	the directory to output messages to. Default is current directory.
	n	the maximum number of messages to retrieve. Default is 1000.

### Examples
	
1. To output all the messages in a queue called 'my_queue' as text files 
   to a directory 'C:\temp\messages':

    `EasyNetQ.Hosepipe.exe dump s:localhost u:guest p:guest q:my_queue o:C:\temp\messages`

2. To insert (re-publish) all the messages in directory 'C:\temp\messages':

    `EasyNetQ.Hosepipe.exe insert s:localhost u:guest p:guest o:C:\temp\messages`

3. Dump all the EasyNetQ messages queued in the broker localhost to a directory
   'C:\temp\messages'

    `EasyNetQ.Hosepipe.exe err s:localhost o:C:\temp\messages`

4. To re-publish all error messages in directory 'C:\temp\messages':

    `EasyNetQ.Hosepipe.exe retry s:localhost u:guest p:guest o:C:\temp\messages`

### Notes

Neither of the commands 'dump' and 'err' remove messages from queues, they simply
iterate the queue and copy the messages to the given directory, leaving the original 
messages on the queue. Take care when retrying error messages that you purge the error 
queue first (using the RabbitMQ management interface), because if the messages fail 
again, they too will result in new error messages being published to the error queue 
and it is possible that	duplicate messages could be created.

### Installing

Currently Hosepipe is only available as source code. You can find the project here:

https://github.com/EasyNetQ/EasyNetQ/tree/master/Source/EasyNetQ.Hosepipe

## EasyNetQ 9

Hosepipe 9 is the same tool against the v9 error format, verified against RabbitMQ 4.3 quorum queues. It needs the
fixes on the `v9/hosepipe-drill` branch: before them `insert`, `err` and `retry` returned before doing their work, and
every command dumped the queue first, so `retry` overwrote the dump directory and republished nothing.

### What v9 writes to the error queue

A failed message is wrapped in an `Error` envelope, serialized with the bus serializer (System.Text.Json by default,
PascalCase), with AMQP `type` `EasyNetQ.SystemMessages.Error, EasyNetQ.RabbitMQ`:

```json
{
  "RoutingKey": "order.placed",
  "Exchange": "orders",
  "Queue": "billing.orders",
  "Exception": "System.InvalidOperationException: ...full stack trace...",
  "Message": "{\"Id\":42}",
  "DateTime": "2026-10-05T15:50:13.4357656Z",
  "BasicProperties": { "DeliveryMode": 2, "CorrelationId": "...", "Type": "orders.placed.v1", "Headers": { } }
}
```

- The exception is in the body, not in the headers. Message bodies are not logged by default in v9 (event 601 is
  opt-in), so the error queue is the place to read them.
- `Message` is the original body as text. For binary bodies, configure `Base64ErrorMessageSerializer` in the app and
  pass `b:true` to Hosepipe.
- `retry` republishes `Message` with `BasicProperties` to the default exchange, routing key `Queue`: straight back to
  the queue whose consumer failed, not to the original exchange.

### Named error queues

v9 apps usually name their error queue, `UseRabbitMq(r => r.ErrorQueue("billing.errors", q => q.Quorum()))`. Pass it
with `q:`; without `q:`, `err` and `retry` use `EasyNetQ_Default_Error_Queue`.

### Quorum error queues and the delivery limit

RabbitMQ 4 gives quorum queues a delivery limit of 20 and counts every message returned to the queue, including the
ones a non-destructive `dump`/`err` returns when its channel closes (the management UI's "Get messages" does the same).
After 20 looks the messages are dropped. Hosepipe 9 prints a warning with the current `x-delivery-count` when that
happens. Either:

- take messages off the queue with `x:true` instead of looking repeatedly, or
- declare the error queue with no limit: `ErrorQueue("billing.errors", q => q.Quorum().DeliveryLimit(-1))` for a new
  queue, or a broker policy `{"delivery-limit": -1}` for an existing one (a redeclare with a changed argument fails).

### Replaying an error queue

```sh
# 1. take the failed messages off the queue (x:true acks them), keep the files as the record
EasyNetQ.Hosepipe err s:rabbitmq v:/ u:billing p:*** q:billing.errors o:./billing-errors x:true
# 2. read the Exception field, fix the cause, deploy
# 3. republish them to the queues they failed on
EasyNetQ.Hosepipe retry s:rabbitmq v:/ u:billing p:*** q:billing.errors o:./billing-errors
```

Check that the error queue stays empty afterwards: a message that fails again lands there again. The connecting user
needs read on the error queue and write on the default exchange for the target queues.

Hosepipe 9 runs on .NET 10 as a regular (JIT) tool; it is not Native AOT yet (Newtonsoft.Json for the dump files).
