# Troubleshooting and FAQ

This guide helps you resolve common issues when working with FastPubSub. It covers authentication problems, message delivery issues, performance bottlenecks, and frequently asked questions.

## Common Issues and Solutions

### Authentication and Credentials

#### Issue: "Could not load the default credentials"

**Error message:**
```
google.auth.exceptions.DefaultCredentialsError: Could not automatically determine credentials.
```

**Cause:** FastPubSub cannot find your Google Cloud credentials.

**Solutions:**

1. **For local development with emulator:**
   ```bash
   export PUBSUB_EMULATOR_HOST="localhost:8085"
   ```
   This tells FastPubSub to use the emulator instead of real Google Cloud.

2. **For production/cloud environments:**
   ```bash
   export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"
   ```

3. **For Google Cloud environments (GKE, Cloud Run, Compute Engine):**
   - Attach a service account with Pub/Sub permissions to your workload
   - No environment variables needed (uses metadata server)

4. **Verify credentials are working:**
   ```python
   from google.auth import default
   
   credentials, project = default()
   print(f"Using project: {project}")
   ```

---

#### Issue: "Permission denied" errors

**Error message:**
```
google.api_core.exceptions.PermissionDenied: 403 User not authorized to perform this action.
```

**Cause:** Service account lacks required IAM permissions.

**Required permissions:**
- **For subscribers:** `pubsub.subscriptions.consume`, `pubsub.subscriptions.get`
- **For publishers:** `pubsub.topics.publish`
- **For autocreate:** `pubsub.topics.create`, `pubsub.subscriptions.create`

**Solution:**

Grant the appropriate role to your service account:
```bash
# For full Pub/Sub access
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:SERVICE_ACCOUNT@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/pubsub.editor"

# For subscriber-only access
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:SERVICE_ACCOUNT@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/pubsub.subscriber"

# For publisher-only access
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:SERVICE_ACCOUNT@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/pubsub.publisher"
```

---

### Message Delivery Issues

#### Issue: Messages not being consumed

**Symptoms:** Messages are published but subscribers don't receive them.

**Debugging steps:**

1. **Check if subscriber is running:**
   ```bash
   # Look for "handler is waiting for messages" in logs
   fastpubsub run app:app --log-level debug
   ```

2. **Verify topic and subscription exist:**
   ```bash
   # List topics
   gcloud pubsub topics list --project=PROJECT_ID
   
   # List subscriptions
   gcloud pubsub subscriptions list --project=PROJECT_ID
   ```

3. **Check subscription is attached to correct topic:**
   ```bash
   gcloud pubsub subscriptions describe SUBSCRIPTION_NAME --project=PROJECT_ID
   ```

4. **Test with manual publish:**
   ```bash
   gcloud pubsub topics publish TOPIC_NAME --message="test" --project=PROJECT_ID
   ```

5. **Enable autocreate in development:**
   ```python
   @broker.subscriber(
       alias="handler",
       topic_name="my-topic",
       subscription_name="my-subscription",
       autocreate=True,  # Creates topic/subscription if missing
   )
   async def handler(message: Message):
       pass
   ```

6. **Check for filter expressions:**
   If using `filter_expression`, ensure published messages have matching attributes:
   ```python
   # Subscription has filter
   filter_expression='attributes.type = "important"'
   
   # Publish must include matching attribute
   await broker.publish(
       "topic",
       data={"msg": "test"},
       attributes={"type": "important"}  # Required!
   )
   ```

---

#### Issue: Messages being nacked repeatedly

**Symptoms:** Same message ID appears in logs multiple times, eventually sent to DLT.

**Common causes:**

1. **Unhandled exceptions in handler:**
   ```python
   @broker.subscriber(...)
   async def handler(message: Message):
       # This will nack if validation fails
       data = SomeModel.model_validate_json(message.data)  # May raise
   ```
   
   **Solution:** Add error handling:
   ```python
   from fastpubsub.exceptions import Drop
   
   @broker.subscriber(...)
   async def handler(message: Message):
       try:
           data = SomeModel.model_validate_json(message.data)
       except ValidationError as e:
           logger.error(f"Invalid message: {e}")
           raise Drop("Invalid message format")  # Ack and drop
   ```

2. **Processing timeout (ack deadline exceeded):**
   ```python
   @broker.subscriber(
       alias="slow-handler",
       topic_name="topic",
       subscription_name="subscription",
       ack_deadline_seconds=30,  # Too short!
   )
   async def slow_handler(message: Message):
       await asyncio.sleep(60)  # Takes longer than deadline
   ```
   
   **Solution:** Increase ack deadline:
   ```python
   @broker.subscriber(
       alias="slow-handler",
       topic_name="topic",
       subscription_name="subscription",
       ack_deadline_seconds=120,  # Give it enough time
   )
   async def slow_handler(message: Message):
       await asyncio.sleep(60)
   ```

3. **Blocking operations:**
   ```python
   @broker.subscriber(...)
   async def handler(message: Message):
       time.sleep(5)  # Blocks entire event loop!
   ```
   
   **Solution:** Use async operations:
   ```python
   @broker.subscriber(...)
   async def handler(message: Message):
       await asyncio.sleep(5)  # Non-blocking
   ```

---

#### Issue: Duplicate message processing

**Symptoms:** Same message processed multiple times.

**Causes and solutions:**

1. **At-least-once delivery guarantee (default):**
   Pub/Sub can deliver the same message more than once. Make handlers idempotent:
   ```python
   @broker.subscriber(...)
   async def idempotent_handler(message: Message):
       event_id = message.attributes.get("event_id")
       
       # Check if already processed
       if await redis.exists(f"processed:{event_id}"):
           return  # Already handled
       
       # Process
       await do_work(message.data)
       
       # Mark as processed
       await redis.set(f"processed:{event_id}", "1", ex=86400)
   ```

2. **Enable exactly-once delivery (if needed):**
   ```python
   @broker.subscriber(
       alias="handler",
       topic_name="topic",
       subscription_name="subscription",
       enable_exactly_once_delivery=True,  # Prevents duplicates
   )
   async def handler(message: Message):
       # Guaranteed to process exactly once
       pass
   ```

---

### Performance Issues

#### Issue: High latency / slow message processing

**Debugging steps:**

1. **Check max_messages setting:**
   ```python
   @broker.subscriber(
       alias="handler",
       topic_name="topic",
       subscription_name="subscription",
       max_messages=10,  # Too low for high throughput
   )
   async def handler(message: Message):
       await fast_operation(message.data)
   ```
   
   **Solution:** Increase for I/O-bound tasks:
   ```python
   max_messages=500,  # Process many messages concurrently
   ```

2. **Identify blocking operations:**
   ```python
   import time
   
   @broker.subscriber(...)
   async def handler(message: Message):
       start = time.monotonic()
       await process(message.data)
       duration = time.monotonic() - start
       
       if duration > 1.0:
           logger.warning(f"Slow processing: {duration}s")
   ```

3. **Profile with middleware:**
   ```python
   import time
   from fastpubsub import BaseMiddleware, Message
   
   class ProfilingMiddleware(BaseMiddleware):
       async def on_message(self, message: Message):
           start = time.monotonic()
           result = await super().on_message(message)
           duration = (time.monotonic() - start) * 1000
           
           logger.info(f"Message {message.id} took {duration:.2f}ms")
           return result
   ```

---

#### Issue: High memory usage

**Symptoms:** Application memory grows over time or crashes with OOM.

**Causes and solutions:**

1. **Too many concurrent messages:**
   ```python
   @broker.subscriber(
       alias="handler",
       topic_name="topic",
       subscription_name="subscription",
       max_messages=10,  # Limit concurrent processing
   )
   async def handler(message: Message):
       # Each message uses memory
       large_data = await load_large_dataset(message.data)
   ```

2. **Memory leaks in handler:**
   ```python
   # Bad: Global state that grows
   all_messages = []  # Never cleared!
   
   @broker.subscriber(...)
   async def handler(message: Message):
       all_messages.append(message)  # Memory leak
   ```
   
   **Solution:** Avoid global mutable state or clear it periodically.

3. **Monitor memory with logging:**
   ```python
   import psutil
   
   @app.on_startup
   async def log_memory():
       while True:
           await asyncio.sleep(60)
           process = psutil.Process()
           memory_mb = process.memory_info().rss / 1024 / 1024
           logger.info(f"Memory usage: {memory_mb:.2f} MB")
   ```

---

### Graceful Shutdown Issues

#### Issue: Messages lost during shutdown

**Symptoms:** Application stops but in-flight messages aren't processed.

**Cause:** Shutdown timeout too short or not waiting for broker shutdown.

**Solution:**

1. **Increase shutdown timeout:**
   ```python
   broker = PubSubBroker(
       project_id="your-project-id",
       shutdown_timeout=30.0,  # Wait 30s for in-flight messages
   )
   ```

2. **Ensure proper shutdown in scripts:**
   ```python
   import signal
   import asyncio
   
   async def main():
       await broker.start()
       
       # Wait for shutdown signal
       shutdown_event = asyncio.Event()
       
       def signal_handler(sig, frame):
           shutdown_event.set()
       
       signal.signal(signal.SIGINT, signal_handler)
       signal.signal(signal.SIGTERM, signal_handler)
       
       await shutdown_event.wait()
       
       # Proper shutdown
       await broker.shutdown()
   
   asyncio.run(main())
   ```

3. **Check logs for shutdown behavior:**
   ```
   INFO | Graceful shutdown initiated
   INFO | Waiting for in-flight messages...
   INFO | Message successfully processed | message_id=123
   INFO | All subscriptions stopped
   ```

---

### Development and Testing Issues

#### Issue: Emulator not connecting

**Error message:**
```
Failed to connect to localhost:8085
```

**Solutions:**

1. **Start the emulator:**
   ```bash
   docker compose up -d pubsub-emulator
   ```

2. **Verify emulator is running:**
   ```bash
   curl http://localhost:8085
   # Should return 200 OK
   ```

3. **Set environment variable:**
   ```bash
   export PUBSUB_EMULATOR_HOST="localhost:8085"
   ```

4. **Check port conflicts:**
   ```bash
   lsof -i :8085
   # If another process is using port 8085, stop it or use a different port
   ```

---

## Frequently Asked Questions

### General Questions

**Q: What's the difference between a topic and a subscription?**

A: 
- **Topic**: A named channel where messages are published
- **Subscription**: A named consumer of messages from a specific topic
- One topic can have multiple subscriptions (fan-out pattern)
- Each subscription receives a copy of every message

```python
# One topic, two subscriptions
@broker.subscriber(alias="handler1", topic_name="events", subscription_name="sub1")
async def handler1(message: Message): pass

@broker.subscriber(alias="handler2", topic_name="events", subscription_name="sub2")
async def handler2(message: Message): pass

# Both receive the same messages
await broker.publish("events", data={"msg": "test"})
```

---

**Q: What happens if my handler raises an exception?**

A:
- **Unhandled exception**: Message is nacked and redelivered (up to `max_delivery_attempts`)
- **`Drop` exception**: Message is acked (acknowledged) and removed from queue
- **`Retry` exception**: Message is nacked for redelivery with exponential backoff

```python
from fastpubsub.exceptions import Drop, Retry

@broker.subscriber(...)
async def handler(message: Message):
    if invalid_format(message.data):
        raise Drop("Bad format")  # Don't retry
    
    if service_down():
        raise Retry("Service unavailable")  # Retry later
    
    # Unhandled exceptions also nack
    result = risky_operation()  # May raise
```

---

**Q: How do I process messages in a specific order?**

A: Enable message ordering:

```python
# 1. Enable on subscription
@broker.subscriber(
    alias="ordered-handler",
    topic_name="events",
    subscription_name="events-subscription",
    enable_message_ordering=True,
)
async def handler(message: Message):
    user_id = message.ordering_key
    await process_in_order(user_id, message.data)

# 2. Publish with ordering key
publisher = broker.publisher("events", enable_message_ordering=True)
await publisher.publish(data={"action": "login"}, ordering_key="user-123")
await publisher.publish(data={"action": "logout"}, ordering_key="user-123")
```

---

**Q: Can I use FastPubSub without FastAPI?**

A: Currently, FastPubSub has a tight coupling with FastAPI. While the core `PubSubBroker` functionality doesn't strictly require FastAPI, the framework is designed to work with it. Support for standalone usage (without FastAPI) is planned for future releases.

---

**Q: How do I test my subscribers without the emulator?**

A: Use `PubSubTestClient`:

```python
from fastpubsub.testing import PubSubTestClient

async def test_handler():
    async with PubSubTestClient(broker) as client:
        await client.publish("topic", data=b"test")
        # Handler is automatically invoked
```

See the [Testing Guide](Testing-Guide) for more details.

---

### Performance Questions

**Q: How many messages can FastPubSub process per second?**

A: It depends on:
- **Handler complexity**: Simple handlers can process 1000+/sec
- **max_messages**: Higher = more concurrency
- **Network latency**: Emulator is faster than cloud
- **System resources**: CPU, memory, network bandwidth

Benchmark your specific workload to determine optimal settings.

---

**Q: Should I use one subscriber or multiple workers?**

A: 
- **One process with high `max_messages`**: Good for I/O-bound tasks
- **Multiple workers with `--workers N`**: Good for CPU-bound tasks

```bash
# Single process, high concurrency (I/O-bound)
fastpubsub run app:app  # max_messages=500 in code

# Multiple workers (CPU-bound)
fastpubsub run app:app --workers 4
```

---

**Q: What's the maximum message size?**

A: Google Pub/Sub has a 10MB limit per message. For larger data:
1. Store data in Cloud Storage and publish the URL
2. Split into multiple messages
3. Use compression (GZipMiddleware)

```python
from fastpubsub import Middleware, GZipMiddleware

broker = PubSubBroker(
    project_id="your-project-id",
    middlewares=[Middleware(GZipMiddleware, compresslevel=6)]
)
```

---

### Production Questions

**Q: How do I handle deployments without losing messages?**

A: Use graceful shutdown:

```python
# 1. Set adequate shutdown timeout
broker = PubSubBroker(
    project_id="your-project-id",
    shutdown_timeout=30.0,  # Wait for in-flight messages
)

# 2. Use proper signals in Kubernetes
# deployment.yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 45  # > shutdown_timeout
```

---

**Q: Should I use exactly-once delivery?**

A: Use it when:
- Financial transactions
- Inventory updates
- Idempotency is hard to implement

Avoid when:
- Your handler is already idempotent
- High throughput is critical (exactly-once adds latency)
- Cost is a concern

---

**Q: How do I monitor my FastPubSub application?**

A: Multiple approaches:

1. **Structured logging:**
   ```bash
   fastpubsub run app:app --log-serialize
   ```

2. **Health check endpoints:**
   ```python
   # Built-in endpoints
   GET /consumers/alive   # Liveness probe
   GET /consumers/ready   # Readiness probe
   ```

3. **Metrics and APM:**
   See [Observability and Logging](Observability-and-Logging) guide.

---

## Getting Help

If you encounter an issue not covered here:

1. **Check the logs** with `--log-level debug`:
   ```bash
   fastpubsub run app:app --log-level debug
   ```

2. **Search existing issues**: [GitHub Issues](https://github.com/matheusvnm/fastpubsub/issues)

3. **Create a minimal reproduction** and file an issue

4. **Include**:
   - FastPubSub version (`pip show fastpubsub`)
   - Python version
   - Error messages and stack traces
   - Relevant code snippets

---

## Recap

- **Authentication**: Set `PUBSUB_EMULATOR_HOST` for local, `GOOGLE_APPLICATION_CREDENTIALS` for cloud
- **Message delivery**: Check autocreate, filters, and ack deadlines
- **Performance**: Tune `max_messages` based on workload (I/O vs CPU)
- **Graceful shutdown**: Set adequate `shutdown_timeout`
- **Testing**: Use `PubSubTestClient` for fast unit tests
- **Production**: Use idempotent handlers, monitoring, and proper IAM permissions

With these troubleshooting techniques, you can quickly diagnose and resolve most issues with FastPubSub!
