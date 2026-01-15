# Observability and Logging
FastPubSub is designed for production environments, where just `running` code isn't enough—you need to understand what it's doing. To support this, the framework includes a powerful, "batteries-included" logging system that requires minimal setup.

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

---

## Health Check Endpoints

FastPubSub applications provide built-in health check endpoints when using the `FastPubSub` class (FastAPI integration).

### Liveness Probe

Checks if the application is running:

```bash
curl http://localhost:8000/consumers/alive
# Response: 200 OK
```

Use in Kubernetes:

```yaml
livenessProbe:
  httpGet:
    path: /consumers/alive
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Readiness Probe

Checks if the application is ready to process messages:

```bash
curl http://localhost:8000/consumers/ready
# Response: 200 OK if subscribers are running
```

Use in Kubernetes:

```yaml
readinessProbe:
  httpGet:
    path: /consumers/ready
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 3
```

---

## Log Aggregation Best Practices

### Structured Logging Format

Always use structured logging in production:

```bash
# Enable JSON logging
fastpubsub run app:app --log-serialize
```

### Log Levels

Use appropriate log levels:

```python
from fastpubsub.logger import logger

@broker.subscriber(...)
async def handler(message: Message):
    logger.debug("Received message details", extra={"raw_data": message.data})
    logger.info("Processing order", extra={"order_id": get_order_id(message)})
    logger.warning("Inventory low", extra={"sku": sku, "quantity": qty})
    logger.error("Payment failed", extra={"reason": reason, "user_id": user_id})
    logger.critical("Database unreachable", extra={"attempts": attempts})
```

**Production log level:**
```bash
fastpubsub run app:app --log-level info --log-serialize
```

### Cloud Logging Integration

For Google Cloud Logging:

```python
import google.cloud.logging
from fastpubsub.logger import logger

# Set up Cloud Logging
client = google.cloud.logging.Client()
client.setup_logging()

# Your existing code works unchanged
@broker.subscriber(...)
async def handler(message: Message):
    logger.info("Message processed")  # Automatically sent to Cloud Logging
```

---

## Alerting Patterns

### Error Rate Alerts

```python
from fastpubsub import BaseMiddleware, Message, Middleware
import asyncio

class AlertingMiddleware(BaseMiddleware):
    def __init__(self, error_threshold: int = 10, window_seconds: int = 60):
        super().__init__()
        self.error_threshold = error_threshold
        self.window_seconds = window_seconds
        self.error_count = 0
        self.alert_sent = False
    
    async def on_message(self, message: Message):
        try:
            result = await super().on_message(message)
            return result
        except Exception as e:
            self.error_count += 1
            
            # Check if threshold exceeded
            if self.error_count >= self.error_threshold and not self.alert_sent:
                await self.send_alert(f"High error rate: {self.error_count} errors")
                self.alert_sent = True
            
            raise
    
    async def send_alert(self, message: str):
        # Send to PagerDuty, Slack, etc.
        logger.critical(f"ALERT: {message}")

broker = PubSubBroker(
    project_id="your-project-id",
    middlewares=[Middleware(AlertingMiddleware, error_threshold=10)]
)
```

### Dead Letter Queue Monitoring

```python
@broker.subscriber(
    alias="dlq-monitor",
    topic_name="orders-dlq",
    subscription_name="dlq-monitor-subscription",
)
async def monitor_dead_letters(message: Message):
    # Alert on DLQ messages
    logger.critical("Message sent to DLQ", extra={
        "message_id": message.id,
        "original_topic": message.attributes.get("original_topic"),
        "failure_count": message.attributes.get("delivery_attempt"),
    })
    
    # Send to alerting system
    await send_alert_to_ops(
        severity="high",
        message=f"DLQ message: {message.id}",
        context=message.attributes
    )
```

---

## Performance Monitoring

### Latency Tracking

```python
import time
from fastpubsub import BaseMiddleware, Message

class LatencyMiddleware(BaseMiddleware):
    async def on_message(self, message: Message):
        # Calculate age of message
        if message.publish_time:
            age_seconds = (datetime.now(timezone.utc) - message.publish_time).total_seconds()
            logger.info(f"Message age: {age_seconds:.2f}s")
            
            if age_seconds > 300:  # 5 minutes
                logger.warning(f"Old message detected: {age_seconds:.2f}s old")
        
        # Track processing time
        start_time = time.monotonic()
        result = await super().on_message(message)
        processing_time = (time.monotonic() - start_time) * 1000
        
        logger.info(f"Processing took {processing_time:.2f}ms")
        
        return result
```

---

## Debugging Tips

### Enable Debug Logging

```bash
fastpubsub run app:app --log-level debug --log-colorize
```

### Trace Specific Messages

```python
from fastpubsub.logger import logger

@broker.subscriber(...)
async def handler(message: Message):
    # Log full message details for debugging
    logger.debug("Full message", extra={
        "message_id": message.id,
        "data": message.data.decode("utf-8"),
        "attributes": message.attributes,
        "ordering_key": message.ordering_key,
        "publish_time": message.publish_time.isoformat() if message.publish_time else None,
    })
```

---

# Recap

* **Logging:** A pre-configured logger is provided. Just `from fastpubsub.logger import logger` and use it.
* **Context:** The logger is context-aware. The framework automatically adds `message_id`, `topic_name`, etc., to all logs.
* **JSON Logs:** Enable structured logging for production via `--log-serialize`.
* **Health Checks:** Built-in `/consumers/alive` and `/consumers/ready` endpoints for orchestration
* **Alerting:** Monitor error rates, DLQs, and performance metrics with custom middleware
* **Log Levels:** Use appropriate log levels (debug, info, warning, error, critical) for different scenarios

With these logging and observability tools, you can confidently monitor and debug your FastPubSub applications in production!
