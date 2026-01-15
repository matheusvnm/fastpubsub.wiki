# Advanced Configuration

This guide covers advanced FastPubSub configuration options that help you build robust, production-ready applications. You'll learn about dead-letter topics, message filtering, exactly-once delivery, message ordering, and performance tuning.

## Dead Letter Topics (DLT)

Dead-letter topics handle messages that fail processing after a specified number of attempts. This prevents "poison pill" messages from blocking your queue indefinitely.

### How Dead-Letter Topics Work

When a message fails (nacked) repeatedly and reaches the `max_delivery_attempts` limit, Pub/Sub automatically moves it to the dead-letter topic instead of redelivering it again.

```mermaid
graph LR
    A[Message Published] --> B[Subscription]
    B --> C{Processing<br/>Successful?}
    C -->|Yes| D[Ack & Remove]
    C -->|No| E{Attempts <<br/>Max?}
    E -->|Yes| F[Move to DLT]
    E -->|No| G[Nack & Retry]
    G --> B
```

### Basic Dead-Letter Configuration

```python
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.exceptions import Retry

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="order-processor",
    topic_name="orders",
    subscription_name="orders-subscription",
    # Dead-letter configuration
    dead_letter_topic="orders-dlq",
    max_delivery_attempts=5,
    # By default autocreate is enabled,
    # but we set it here just in case you did not notice.
    autocreate=True, 
)
async def process_order(message: Message):
    # This might fail and trigger retries
    await process_payment(message.data)
```

### Handling Dead-Letter Messages

Create a separate subscriber for the dead-letter topic to handle failed messages:

```python
@broker.subscriber(
    alias="dlq-handler",
    topic_name="orders-dlq",
    subscription_name="orders-dlq-subscription",
    autocreate=True,
)
async def handle_failed_orders(message: Message):
    # Log the failure for investigation
    logger.error(f"Message {message.id} failed permanently", extra={
        "message_data": message.data.decode("utf-8"),
        "attributes": message.attributes,
    })
    
    # Send alert
    await send_alert_to_ops_team(message)
    
    # Store in database for manual review
    await store_failed_message(message)
```

### Advanced DLT Pattern: Retry with Backoff

```python
import asyncio
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.exceptions import Retry

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="api-caller",
    topic_name="external-api-calls",
    subscription_name="external-api-calls-subscription",
    dead_letter_topic="api-calls-dlq",
    max_delivery_attempts=10,
    # Exponential backoff configuration
    min_backoff_delay_secs=10,      # Start with 10 seconds
    max_backoff_delay_secs=600,     # Max 10 minutes between retries
    ack_deadline_seconds=120,       # Allow 2 minutes for processing
    autocreate=True,
)
async def call_external_api(message: Message):
    try:
        response = await external_api.post(message.data)
        
        if response.status_code == 500:
            raise Retry("External API server error")
        
        if response.status_code == 429:
            raise Retry("Rate limited")

        await save_response(response)
        
    except asyncio.TimeoutError:
        raise Retry("API timeout")
```

---

## Message Filtering

Server-side filtering reduces costs and improves performance by ensuring only relevant messages are delivered to your subscription.

### Filter Expression Syntax

Filters use Google Pub/Sub's filter expression language based on message attributes.

```python
from fastpubsub import FastPubSub, PubSubBroker, Message

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

# Only receive messages where event_type = "user_created"
@broker.subscriber(
    alias="user-created-handler",
    topic_name="events",
    subscription_name="user-created-subscription",
    filter_expression='attributes.event_type = "user_created"',
    autocreate=True,
)
async def handle_user_created(message: Message):
    # This only processes user_created events
    user_data = message.data.decode("utf-8")
    await create_user_profile(user_data)

# Only receive high-priority orders
@broker.subscriber(
    alias="priority-orders-handler",
    topic_name="orders",
    subscription_name="priority-orders-subscription",
    filter_expression='attributes.priority = "high"',
    autocreate=True,
)
async def handle_priority_orders(message: Message):
    # Only high-priority orders reach this handler
    await expedite_order(message.data)
```

### Publishing with Attributes for Filtering

```python
# Publish with attributes
await broker.publish(
    topic_name="events",
    data={"user_id": "123", "name": "Alice"},
    attributes={"event_type": "user_created", "region": "us-west"}
)

await broker.publish(
    topic_name="orders",
    data={"order_id": "456", "amount": 1000},
    attributes={"priority": "high", "customer_tier": "premium"}
)
```

### Complex Filter Expressions

```python
# Multiple conditions with AND
@broker.subscriber(
    alias="premium-high-priority",
    topic_name="orders",
    subscription_name="premium-high-priority-subscription",
    filter_expression=(
        'attributes.priority = "high" AND '
        'attributes.customer_tier = "premium"'
    ),
    autocreate=True,
)
async def handle_premium_priority_orders(message: Message):
    pass

# OR conditions
@broker.subscriber(
    alias="urgent-handler",
    topic_name="events",
    subscription_name="urgent-subscription",
    filter_expression=(
        'attributes.severity = "critical" OR '
        'attributes.severity = "high"'
    ),
    autocreate=True,
)
async def handle_urgent_events(message: Message):
    pass

# Numeric comparisons (hasPrefix, IN operators also supported)
@broker.subscriber(
    alias="large-orders",
    topic_name="orders",
    subscription_name="large-orders-subscription",
    filter_expression='attributes.amount > "1000"',
    autocreate=True,
)
async def handle_large_orders(message: Message):
    pass
```

---

## Exactly-Once Delivery

Exactly-once delivery guarantees that each message is processed exactly one time, even in failure scenarios. This prevents duplicate processing but comes with additional latency.

### Enabling Exactly-Once Delivery

```python
from fastpubsub import FastPubSub, PubSubBroker, Message

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="payment-processor",
    topic_name="payments",
    subscription_name="payments-subscription",
    # Enable exactly-once delivery
    enable_exactly_once_delivery=True,
    autocreate=True,
)
async def process_payment(message: Message):
    # This will be processed exactly once
    # Critical for financial transactions
    await charge_customer(message.data)
    await update_order_status(message.data)
```

### When to Use Exactly-Once Delivery

**Use when:**
- Processing financial transactions
- Updating critical records (inventory, balances)
- Sending emails/notifications where duplicates are unacceptable
- Idempotency is difficult to implement

**Avoid when:**
- Your handler is already idempotent
- Low latency is critical
- Processing high message volumes
- Cost is a concern (exactly-once has additional charges)

### Idempotent Handler Alternative

If possible, making your handlers idempotent is often better than relying on exactly-once delivery:

```python
@broker.subscriber(
    alias="idempotent-handler",
    topic_name="events",
    subscription_name="events-subscription",
)
async def idempotent_handler(message: Message):
    event_id = message.attributes.get("event_id")
    
    # Check if already processed
    if await is_already_processed(event_id):
        logger.info(f"Event {event_id} already processed, skipping")
        return
    
    # Process and mark as processed
    await process_event(message.data)
    await mark_as_processed(event_id)
```

---

## Message Ordering

Message ordering ensures that messages with the same ordering key are processed in the order they were published.

### Enabling Message Ordering

```python
from fastpubsub import FastPubSub, PubSubBroker, Message

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="user-events-ordered",
    topic_name="user-events",
    subscription_name="user-events-ordered-subscription",
    # Enable message ordering
    enable_message_ordering=True,
    autocreate=True,
)
async def process_user_events_in_order(message: Message):
    # Messages with the same ordering_key arrive in order
    user_id = message.ordering_key
    await update_user_state(user_id, message.data)
```

### Publishing Ordered Messages

```python
# Publisher must be created with ordering enabled
ordered_publisher = broker.publisher(
    "user-events",
    enable_message_ordering=True
)

# Publish with ordering key
await ordered_publisher.publish(
    data={"action": "login", "user_id": "user-123"},
    ordering_key="user-123"  # All messages with this key are ordered
)

await ordered_publisher.publish(
    data={"action": "update_profile", "user_id": "user-123"},
    ordering_key="user-123"  # Will be processed after "login"
)

await ordered_publisher.publish(
    data={"action": "logout", "user_id": "user-123"},
    ordering_key="user-123"  # Will be processed last
)
```

### Use Cases for Ordering

**Good use cases:**
- User session events (login → actions → logout)
- Inventory updates for the same SKU
- Bank account transactions for the same account
- State machine transitions

**Performance considerations:**
- Ordering reduces parallelism (messages with same key processed sequentially)
- Only use when order truly matters
- Choose good ordering keys (user_id, account_id, resource_id)

---

## Performance Tuning

### max_messages: Concurrency Control

The `max_messages` parameter controls how many messages can be processed concurrently.

```python
@broker.subscriber(
    alias="high-throughput",
    topic_name="events",
    subscription_name="events-subscription",
    max_messages=1000,  # Process up to 1000 messages concurrently
)
async def high_throughput_handler(message: Message):
    await fast_async_operation(message.data)
```

**Tuning guidelines:**
- **CPU-bound tasks**: Use multiple workers (`--workers N`) instead of high `max_messages`
- **I/O-bound tasks**: Set higher (100-1000) for maximum throughput
- **Rate-limited APIs**: Set lower to avoid hitting limits
- **Memory constraints**: Lower values reduce memory usage

### ack_deadline_seconds: Processing Time Limit

Sets how long a message can be processed before Pub/Sub considers it failed.

```python
@broker.subscriber(
    alias="slow-processor",
    topic_name="heavy-tasks",
    subscription_name="heavy-tasks-subscription",
    ack_deadline_seconds=600,  # 10 minutes to process
    max_messages=10,  # Limit concurrency for heavy tasks
)
async def slow_processing_handler(message: Message):
    # This can take up to 10 minutes
    await complex_ml_inference(message.data)
```

**Tuning guidelines:**
- Default: 60 seconds (good for most cases)
- Short tasks (< 10s): 30 seconds
- Long tasks: 300-600 seconds
- **Important**: Must be longer than your longest expected processing time

### Retry Policy Tuning

```python
@broker.subscriber(
    alias="api-with-backoff",
    topic_name="api-calls",
    subscription_name="api-calls-subscription",
    # Retry configuration
    min_backoff_delay_secs=10,      # First retry after 10s
    max_backoff_delay_secs=600,     # Cap at 10 minutes
    max_delivery_attempts=10,       # Try 10 times
    ack_deadline_seconds=120,       # 2 minutes per attempt
    dead_letter_topic="api-calls-dlq",
)
async def call_api_with_retry(message: Message):
    await external_api.call(message.data)
```

**Exponential backoff schedule:**
- Attempt 1: Immediate
- Attempt 2: ~10 seconds
- Attempt 3: ~20 seconds  
- Attempt 4: ~40 seconds
- Attempt 5: ~80 seconds
- Attempt 6-10: ~600 seconds (capped at max)

---

## Cross-Project Configuration

FastPubSub supports publishing and subscribing across different GCP projects.

### Cross-Project Subscriber

```python
from fastpubsub import FastPubSub, PubSubBroker, Message

# Main broker for project-a
broker = PubSubBroker(project_id="project-a")
app = FastPubSub(broker)

# Subscribe to topic in project-b
@broker.subscriber(
    alias="cross-project-handler",
    topic_name="shared-events",
    subscription_name="project-a-subscription",
    project_id="project-b",  # Different project
    autocreate=True,
)
async def handle_cross_project_message(message: Message):
    await process_shared_event(message.data)
```

### Cross-Project Publisher

```python
# Publish to project-b from project-a
cross_project_publisher = broker.publisher(
    "shared-events",
    project_id="project-b"
)

await cross_project_publisher.publish(data={"event": "cross_project_event"})
```

### Router-Level Cross-Project

```python
from fastpubsub import PubSubBroker, PubSubRouter

broker = PubSubBroker(project_id="project-a")

# All subscribers in this router use project-b
project_b_router = PubSubRouter(
    prefix="external",
    project_id="project-b"
)

@project_b_router.subscriber(
    alias="handler",
    topic_name="events",
    subscription_name="events-subscription",
)
async def handle_external_event(message: Message):
    pass

broker.include_router(project_b_router)
```

---

## Complete Advanced Example

Here's a production-ready configuration combining multiple advanced features:

```python
from fastpubsub import FastPubSub, PubSubBroker, Message, Middleware
from fastpubsub import GZipMiddleware
from fastpubsub.exceptions import Retry, Drop

broker = PubSubBroker(
    project_id="your-project-id",
    shutdown_timeout=30.0,
    middlewares=[
        Middleware(GZipMiddleware, compresslevel=6)
    ]
)
app = FastPubSub(broker)

@broker.subscriber(
    alias="production-order-processor",
    topic_name="orders",
    subscription_name="orders-production-subscription",
    # Dead-letter configuration
    dead_letter_topic="orders-dlq",
    max_delivery_attempts=5,
    # Retry policy
    min_backoff_delay_secs=10,
    max_backoff_delay_secs=300,
    # Processing configuration
    ack_deadline_seconds=180,
    max_messages=100,
    # Delivery guarantees
    enable_exactly_once_delivery=True,
    # Filtering
    filter_expression='attributes.status = "pending"',
    # Auto-create and update infrastructure
    autocreate=True,
    autoupdate=True,
)
async def process_production_order(message: Message):
    try:
        order_id = message.attributes.get("order_id")
        
        # Idempotency check
        if await is_order_processed(order_id):
            logger.info(f"Order {order_id} already processed")
            return
        
        # Process the order
        await charge_payment(message.data)
        await update_inventory(message.data)
        await send_confirmation(message.data)
        
        # Mark as processed
        await mark_order_processed(order_id)
        
    except PaymentServiceDown:
        # Transient error - retry
        raise Retry("Payment service unavailable")
    
    except InvalidOrderData as e:
        # Permanent error - drop
        logger.error(f"Invalid order data: {e}")
        raise Drop("Invalid order format")
```

---

## Recap

- **Dead-Letter Topics**: Handle messages that fail after max attempts, preventing poison pills
- **Message Filtering**: Use server-side filters to reduce costs and improve performance
- **Exactly-Once Delivery**: Guarantee no duplicate processing for critical operations
- **Message Ordering**: Ensure ordered processing for messages with the same ordering key
- **Performance Tuning**: Adjust `max_messages`, `ack_deadline_seconds`, and retry policies for your workload
- **Cross-Project**: Subscribe and publish across different GCP projects seamlessly

These advanced configurations enable you to build robust, production-ready applications with FastPubSub!
