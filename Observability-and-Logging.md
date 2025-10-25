# Observability and Logging
FastPubSub is designed for production environments, where just `running` code isn't enough—you need to understand what it's doing. To support this, the framework includes a powerful, "batteries-included" system for logging and Application Performance Monitoring (APM) that requires minimal setup.

These systems are built to work together to provide **automatic distributed tracing** and **log correlation**.

## Logging

You don't need to configure your own logger. The framework provides a pre-configured logger that you can import and use immediately.

```python
from fastpubsub.logger import logger

@broker.subscriber(...)
async def handle_task(message: Message):
    logger.info("This is a log message!")
```

The key feature of this logger is that it's context-aware. It uses Python's `ContextVars` to safely add and remove metadata from your logs in an asynchronous environment.

You don't have to do anything to get the most important context. The framework automatically adds a log context to every message it processes, including:

* The message id
* The topic name
* The function handler name

Any log you write inside a subscriber will be automatically tagged when a message arrive.

### Custom Logger Contextualization

You can add your own custom context using the logger.contextualize() method. This is perfect for tagging logs with data specific to a single task.

```python
from fastpubsub.logger import logger

@broker.subscriber(topic_name="in_topic")
async def handle_task(message: Message):
    user_id = message.attributes.get("user_id")

    # All logs inside this 'with' block will be tagged
    with logger.contextualize(user_id=user_id):
        logger.info("Processing task for user.")
        # ... some other work ...
        logger.warn("User processing had a minor issue.")

    logger.info("This log will NOT have the user_id tag.")
```

**Output (Text):**

```shell
2025-10-25 13:30:00,123 | INFO     ... | Processing task for user. | message_id=12345 topic_name=in_topic user_id=123
2025-10-25 13:30:00,124 | WARN     ... | User processing had a minor issue. | message_id=12345 topic_name=in_topic user_id=123
2025-10-25 13:30:00,125 | INFO     ... | This log will NOT have the user_id tag. | message_id=12345 topic_name=in_topic
```


### Structured JSON Logging

For production, you can switch the logger's output to structured JSON by setting a single environment variable. This is ideal for log aggregation platforms like Datadog, Splunk, or Google Cloud Logging.

For that you can either set a environment variable or user a flag on `fastpubsub` CLI.

```shell
export FASTPUBSUB_ENABLE_LOG_SERIALIZE=1
# OR
fastpubsub run ... --log-serialize
```

Output (JSON)

```json
{
  "timestamp": "2025-10-25 13:30:00,123",
  "level": "INFO",
  "name": "fastpubsub",
  "message": "Processing task for user.",
  "module": "my_app",
  "function": "handle_task",
  "line": 15,
  "message_id": "12345",
  "topic_name": "in_topic",
  "user_id": "u_abc"
}
```

## Application Performance Monitoring (APM)

Gaining insight into your message-based application is critical. For that `fastpubsub` includes built-in support for Application Performance Monitoring (APM) providers to trace the journey of each message through your system.  

Use the `--apm` flag (or enviroment variable `FASTPUBSUB_APM_PROVIDER`) to enable an APM provider. When enabled, `fastpubsub` will automatically start and end a trace for each message processed by a subscriber, making it easy to monitor processing times and track down errors.


**Example: Running with New Relic**

To run your application with New Relic tracing enabled, first install the optional package for compatibility.

```shell
pip install fastpubsub[newrelic]
```

After that you simply has to pass the provider to the run command:

```shell
fastpubsub run ... --apm newrelic
```

With this command `fastpubsub` will then automatically create a transaction for each message, linking it to upstream traces if context is provided in the message attributes. Also the framework will add the trace context to the message attribute for other application to consume downstream. This is specially useful for linking different consumers on the same trace but on different projects. 


## Automatic Log Correlation (The Best Part)

The real power of this system is how it enables Distributed Tracing right out of the box, which in turn provides automatic log correlation.

The framework propagates the trace context (e.g., `traceparent` and `tracestate`) by automatically reading and writing them to the Pub/Sub message's attributes. This process is fully automatic and links your entire microservices architecture together:

* **Subscriber Receives Message:** When a subscriber receives a message, it first checks the attributes for an existing trace context.
  * **If found:** It continues the trace from the upstream service.
  * **If not found:** It starts a brand new trace for this task.

* **Publisher Sends Message:** When your handler publishes a new message downstream (using `broker.publish()`), the framework automatically takes the current trace context and injects it into the new message's attributes.

This is what enables true end-to-end observability. A single request can now be followed as it jumps from an API, to a Pub/Sub topic, to a consumer, and then to another Pub/Sub topic.

### Log Correlation as a Side-Effect

The framework automatically extracts the trace_id and span_id from the current trace (whether it's new or continued) and injects them into the logger's context.

This means every log message is automatically tagged, linking your logs directly to your APM traces. When you view a slow trace in your APM platform, you can instantly find all the logs for that exact event.

**Output (JSON with New Relic enabled):**

```json

{
  "timestamp": "2025-10-25 13:30:00,123",
  "level": "INFO",
  "message": "Processing task for user.",
  "message_id": "12345",
  "topic_name": "in_topic",
  "user_id": "u_abc",
  "trace_id": "bf9a7b312a..._0",
  "span_id": "bf9a7b312a..._1"
}
```

### A Point of Attention: Message Size

This propagation works by adding `traceparent` and `tracestate` values to the message attributes. This increases the overall size of your message. While the added data is very small (typically under 1KB), be aware of this if you are already publishing messages that are very close to the Google Pub/Sub 10MB size limit.

# Recap


* **Logging:** A pre-configured logger is provided. Just `from fastpubsub.logger import logger` and use it.
* **Context:** The logger is context-aware. The framework automatically adds `message_id`, `topic_name`, etc., to all logs.
* **JSON Logs:** Enable structured logging for production via `--log-serialize`.
* **APM:** Enable APM tracing (like New Relic) by installing the extra (`pip install fastpubsub[newrelic]`) and setting one flag (`--apm`).
* **Auto-Correlation:** When APM is enabled, the framework automatically adds the trace context to every log message, linking your logs and traces together with zero effort.