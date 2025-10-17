# What is a Publisher in FastPubSub

In FastPubSub, a **Publisher** is a high-level object responsible for sending messages to a Google Cloud Pub/Sub topic. Its primary job is to simplify the publishing process by abstracting away the low-level details, allowing you to focus on your application's business logic.

## Core Responsibilities

- **Efficient Connection Management:** The publisher manages the underlying gRPC client used to communicate with Google Cloud. It intelligently opens/close the connections, which significantly reduces the risk of publishing operations keeping socket open, which would increase resource consumption, a critical factor for high-throughput applications.

- **Asynchronous Operations:** All publishing calls are `async` functions. This means when you publish a message, your application can yield control back to the `asyncio` event loop to handle other tasks (like serving an API request) while it waits for the publish operation to complete in the background. This non-blocking nature is essential for building responsive services.

- **Automatic Data Serialization:** The publisher intelligently converts your Python data into the byte strings that Pub/Sub requires. This built-in serialization logic removes boilerplate and ensures consistency:

    - The pydantic `BaseModel` and `dict` objects are automatically serialized into a JSON byte string (e.g., `{"key": "value"}` becomes `b'{"key": "value"}'`).
    - The `str` objects are encoded to UTF-8 bytes (e.g., "hello" becomes b'hello').
    - The `bytes` objects are sent as-is, giving you full control for custom serialization formats like **Protobuf** or **Avro**.

FastPubSub offers two patterns for publishing: using the central broker for maximum flexibility or creating dedicated publisher objects for improved readability and architectural clarity.

## Publishing Directly with the Broker

This is the most direct and flexible way to publish a message. You call the `broker.publish()` method on your central broker object, specifying the destination topic for each call.

This approach is best when you need to publish messages to many different topics from within the same function, or when your publishing needs are simple and infrequent, such as in a script or a small service.

### How it Works

You simply call `await broker.publish()`, providing the topic name and the data to be sent. It's a "fire-and-forget" style call that is quick and requires no pre-configuration.

```python
await broker.publish(topic="some-topic", data={"hello": "world"})
```

### Example

The example below shows how to publish a message directly from an after_startup event handler, a common pattern for triggering initial tasks or for simple integrations.

```python
from fastpubsub import FastPubSub, Message, PubSubBroker
from fastpubsub.logger import logger

broker = PubSubBroker(project_id="your-gcp-project-id")
app = FastPubSub(broker)

@broker.subscriber("test-alias", topic_name="test-topic", subscription_name="test-sub")
async def handle(message: Message) -> None:
    logger.info(f"Processed message: {message}")

@app.after_startup
async def test_publish() -> None:
    logger.info("Publishing a message directly via the broker...")
    await broker.publish("test-topic", {"hello": "world"})
```

#### Advantages and Pitfalls

It's extremely flexible and simple, allowing you to publish to any topic dynamically without any prior setup. This makes it great for debugging, writing quick scripts, or handling scenarios where the topic name is determined at runtime.

On the oposite side, it can become repetitive and error-prone if you frequently publish to the same topic. The topic is specified every single time, which can lead to errors that are only caught at runtime.


## Using a Dedicated Publisher Object

This approach involves creating a Publisher object that is pre-configured for a specific topic. This is the ideal pattern when a part of your application is dedicated to publishing messages to a single topic, as it leads to cleaner, more maintainable, and testable code.

### How it Works

You create a publisher instance from the broker using `broker.publisher("my-topic-name")`. This object is lightweight and simply holds the configuration for the topic. The underlying connection is still managed efficiently by the broker. This object can then be reused or, more importantly, injected as a dependency into other parts of your application.

```python
# Create a topic-specific publisher once
user_events_publisher: Publisher = broker.publisher("user-events-topic")

# Use it anywhere in your app without specifying the topic again
await user_events_publisher.publish(data={"event": "login"})
```

### Example: Dependency Injection in a Use Case

This pattern is perfectly suited for clean architecture and dependency injection. The example below shows a `MyAwesomeUseCase` class that accepts a Publisher instance. This decouples the business logic from the broker and even from fastpubsub itself, making it much easier to test.

```python
from typing import Any
from dataclasses import dataclass
from pydantic import BaseModel
from fastpubsub import FastPubSub, Message, Publisher, PubSubBroker
from fastpubsub.logger import logger

# A simple use case class that depends on a publisher
@dataclass
class MyAwesomeUseCase:
    publisher: Publisher

    async def execute(self, use_case_data: dict) -> Any:
        # Execute some complex business logic...
        # ...for example, save to a database.
        # Then, publish the result as an event.
        return await self.publisher.publish(data=use_case_data)

class User(BaseModel):
    name: str
    age: int

broker = PubSubBroker(project_id="your-gcp-project-id")
app = FastPubSub(broker)

# Create a dedicated publisher for user events, which can be reused
user_publisher: Publisher = broker.publisher("new-users-topic")

@app.post("/new-user")
async def receive_new_user(user: User) -> dict[str, str]:
    logger.info(f"Received a new user: {user.name}")
    
    # Inject the dedicated publisher into the use case.
    # This makes the use case testable in isolation, as you can
    # inject a mock publisher during tests.
    use_case = MyAwesomeUseCase(publisher=user_publisher)
    await use_case.execute(user.model_dump())

    return {"message": "We executed the use case successfully"}
```

#### Advantages and Pitfalls

This pattern leads to highly readable and reusable code (`user_publisher.publish(...)`). It is ideal for dependency injection, which simplifies unit testing (you can easily mock the publisher object). It also promotes the single-responsibility principle, as modules are given only the publishers they need.

On the other hand, it requires a minor, one-time setup for each dedicated topic. This might feel like boilerplate if you have dozens of topics being published from a single module, in which case the direct broker method might be more appropriate for that specific scenario.

# Recap

In this section, you've learned the different ways to publish messages with FastPubSub. Here are the key points:

- **Two Publishing Patterns:** You can publish messages either directly via the flexible `broker.publish()` method or by creating a reusable, topic-specific Publisher object with `broker.publisher("topic")`.
- **Automatic Serialization:** FastPubSub automatically handles data serialization for you, converting Pydantic models and dictionaries to JSON, strings to UTF-8, and sending bytes as-is.
- **Choose the Right Tool:** Use the direct `broker.publish()` for maximum flexibility, simple scripts, or when the destination topic is dynamic. Use a dedicated `Publisher` object when you need readable, reusable, and testable code for specific topics, especially when using dependency injection in a larger application.
- **Always Async:** All publishing operations are asynchronous and must be called with await to prevent blocking the event loop.