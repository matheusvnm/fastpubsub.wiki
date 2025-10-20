## How the Message Lifecycle Works on FastPubSub

In FastPubSub, every message goes through a well-defined, robust lifecycle from the moment it's received until it's acknowledged. This process is designed to be automatic and safe, with clear points for you to hook in your logic. The message journey follows the path described below:

1. **Polling and Fetching:** The broker's background task continuously polls the Google Pub/Sub subscription in an loop, fetching a batch of messages.
2. **Deserialization:** Each raw message received from Google is deserialized into a FastPubSub `Message` object. This provides a clean, Pythonic interface for you to access its data, attributes, and other metadata.
3. **Entering the Middleware Chain:** The Message object is then passed into a chain of middlewares. Each middleware can inspect or modify the message before passing it to the next one. We will talk more about those in the [Middlewares and Hierarchy Page](https://github.com/matheusvnm/fastpubsub/wiki/Middlewares-and-Hierarchy).
4. **Executing the Handler:** After passing through all middlewares, the message finally reaches your decorated handler function (e.g., `@broker.subscriber(...)`). This is where your core business logic is executed.

5. **Acknowledgement (The Final Step):** The outcome of your handler determines the fate of the message:
    - **On Success**: If your handler function completes without raising an exception, the broker automatically sends an `ack()` back to Google Pub/Sub. The message is considered successfully processed and is permanently removed from the subscription.
    - **On Failure**: If your handler raises an exception, the broker catches it and determines whether to `ack()` or `nack()` the message based on the exception type. This is explained in detail below.


```mermaid
sequenceDiagram
    participant Google Pub/Sub

    Broker->>Google Pub/Sub: Polls a batch of messages
    Broker->>Broker: Deserializes to `Message` object
    loop For each message
        Broker->>Middleware: Message enters the chain
        Middleware->>Middleware: Passes through each middleware
        Middleware->>Handler: Executes your handler function
        alt Handler Succeeds
            Handler-->>Broker: Returns successfully
            Broker-->>Google Pub/Sub: ack()
        else Handler Fails
            Handler-->>Broker: Raises an exception
            Broker-->>Google Pub/Sub: nack() or ack() (based on exception type)
        end
    end

```

### How FastPubSub deals with errors

Error handling is a critical part of any message-based system. FastPubSub provides a powerful and explicit model for managing both expected and unexpected failures.

#### Controlled Acknowledgement with `Drop`

Sometimes, you receive a message that you cannot process, but you don't want it to be retried. This could be a "poison pill" message with malformed data or an event that is no longer relevant. For these cases, FastPubSub provides the `Drop` exception.

* **What it does:** Raising Drop tells the broker to `ack()` the message. This permanently removes it from the queue, preventing it from being redelivered or sent to a Dead-Letter Topic (DLT).
* **When to use it:** Use this when a message is valid from Pub/Sub's perspective but invalid for your business logic, and you know it will never be processable.

```python3
from fastpubsub.exceptions import Drop

# Assume that the broker and app is configured

@broker.subscriber(...)
async def handle_events(message: Message):
    event_attributes = message.attributes
    if event_attributes.get("schema_version") == "v1":
        # We no longer support v1 events, so we drop them.
        raise Drop("Schema version v1 is deprecated.")

    # Process v2+ events...
```

#### Controlled Retries with `Retry`

For temporary, recoverable errors (e.g., a database is temporarily unavailable, a downstream API times out), you want Pub/Sub to redeliver the message later. The `Retry` exception makes this intent clear. By default FastPubSub will configure you subscription to make a [Exponential Backoff Retry](https://cloud.google.com/pubsub/docs/subscription-retry-policy) so there is no risk of flooding you consumer in a loop of temporarily failed messages.

* **What it does:** Raising Retry tells the broker to `nack()` the message. Google Pub/Sub will hold the message and attempt to redeliver it after a backoff period.
* **When to use it:** Use this for any transient error where you expect a future attempt to succeed.

```python3
from fastpubsub.exceptions import Retry
import httpx

# Assume that the broker and app is configured

@broker.subscriber(...)
async def handle_order(message: Message):
    order_id = json.loads(message.data)["order_id"]
    try:
        async with httpx.AsyncClient() as client:
            await client.post(f"https://downstream.service/process/{order_id}")
    except httpx.TimeoutException:
        # The service is slow, let's retry later.
        raise Retry("Downstream service timed out.")
```

#### The Safety Net: Unhandled Exceptions

Any exception that is not `Drop` or `Retry` is considered an unhandled, unexpected error. FastPubSub default behavior acts as a safety net.

* **What it does:** If your handler raises any other exception (e.g., `ValueError`, `KeyError`, `DatabaseError`), the broker will automatically catch it, log the full traceback, and `nack()` the message.
* **When it happens:** This covers all unexpected bugs and failures in your code, ensuring that no message is accidentally lost due to an unforeseen error.

## Future Development (Roadmap)

The framework is actively developed with the following features planned for future releases:

* **FastAPI-Style Exception Handlers:** To allow for global, reusable error handling logic. Instead of writing `try...except` blocks in every handler, you will be able to register a global handler for specific exceptions (e.g., a database connection timeout handler) that can apply custom logic and decide whether to `ack` or `nack`.

* **Configurable Acknowledge Policies:** To provide more control over the acknowledgement automatically. We will include policies like "ack on receive" which would be useful for fire-and-forget tasks where the processing itself is allowed to fail without causing a message redelivery.

* **Serialization Error Policies:** To give users explicit control over what happens when an incoming message cannot be deserialized by a Pydantic model. You will be able to configure whether a serialization failure results in an automatic `ack`, `nack`, or if the raw message should be shunted directly to a Dead-Letter Topic. This will only be possible when we implement the deserialization via annotated types on function handlers (like you do with FastAPI request schema).

## Recap

* **Lifecycle is a Pipeline:** Every message is polled, deserialized, and passed through a middleware chain before reaching your handler.
* **Success means** `ack`**:** A handler that completes without error will always result in the message being acknowledged.
* **You Have Control Over Errors:**
  * `raise Drop()` to permanently discard a message (`ack`).
  * `raise Retry()` to explicitly ask for a redelivery (`nack`).
  * Any other exception is treated as an unexpected failure and results in a `nack` to ensure the message is not lost.