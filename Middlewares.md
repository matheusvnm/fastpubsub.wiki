# FastPubSub Middlewares

FastPubSub's middleware system is a powerful feature that allows you to intercept and process incoming messages before they reach your handler, as well as outgoing messages before they are sent. They are inspired by FastAPI's middleware and allow you to implement cross-cutting concerns without cluttering your business logic.

Middlewares are a "stack" of code that every event passes through. You can think of them as layers of an onion: for **incoming messages**, an event starts at the outermost layer and travels inwards, passing through each middleware until it reaches the core (your subscriber handler). Conversely, for outgoing events, the process starts at the core (your code) and travels outwards through the stack before being sent to Pub/Sub.

This model is perfect for tasks that need to happen before and after your main logic. Common use cases include:

1. Adding rich, contextual logging for every message.
2. Measuring processing time with metrics & tracing. 
3. Performing authentication by validating a token on incoming messages. 
4. Automatically adding a trace ID to outgoing attributes.
5. Implement a global error handling by wrapping all handlers in a universal `try...except` block.

## Creating Middlewares

The middlewares in FastPubSub are very granular and can be applied at different levels. Specifically, three different levels are possible: Broker-level, Router-level and Subscriber/Publisher-level, giving the developer a high level of control over the middleware scope. 

To create a middleware, you create a class that inherits from `BaseMiddleware` and implement one or both of the following methods:

1. `async def on_message(self, message: Message): `Intercepts incoming messages for subscribers.
2. `async def on_publish(self, data: bytes, ordering_key: str, attributes: dict[str, str] | None): `Intercepts outgoing messages from publishers.

You must call the `await super().on_message(...)` or `await super().on_publish(...)` method to pass control to the next middleware in the chain (or to the handler/publisher itself). In case you don't do that, FastPubSub will break the **Chain of Responsibility** and then the application will fail.

It is important to understand that FastPubSub middlewares are not the same as FastAPI/Starlette middlewares. FastPubSub is a FastAPI application, so both middleware systems can coexist, but they are not interchangeable.

* **FastAPI Middlewares:** Intercept HTTP requests and use an `async def __call__(self, request: Request, call_next)` signature.
* **FastPubSub Middlewares:** Intercept Pub/Sub messages and use an `async def on_message(self, message: Message)` signature.

You cannot use a FastAPI middleware to intercept Pub/Sub messages, or vice-versa. 

Said that, here's an example of a FastPubSub middleware that logs both incoming and outgoing events:


```python
import time
from fastpubsub import Message, BaseMiddleware
from fastpubsub.logger import logger

class FullLoggingMiddleware(BaseMiddleware):
    
    async def on_message(self, message: Message):
        start_time = time.monotonic()
        
        try:
            # This calls the next middleware or the handler
            response = await super().on_message(message)
            
            end_time = time.monotonic()
            processing_time = (end_time - start_time) * 1000  # in milliseconds
            
            logger.info(f"Message processed in {processing_time:.2f}ms")

            return response 
        except Exception as e:
            # This block catches errors from downstream middlewares or the handler
            logger.error(
                f"Message {message.id} failed with error: {e}",
                extra={"message_id": message.id}
            )
            # You must re-raise the exception to trigger the nack()
            raise

    async def on_publish(self, data: bytes, ordering_key: str, attributes: dict[str, str] | None):
        logger.info(f"Publishing message with {len(data)} bytes")
        
        if attributes is None:
            attributes = {}

        # Example
        attributes["x-trace-id"] = "some-trace-id" 
        
        # This calls the next middleware or the actual publisher
        await super().on_publish(data, ordering_key, attributes)
```



## Using Middlewares

### Broker Level (Global)

You can apply global middlewares in two ways: by passing them to the broker's constructor or by using the `broker.include_middleware()` method.

**Method A: Via Constructor**

This is useful for injecting middlewares when you first create the broker.

```python3
from fastpubsub import PubSubBroker

# Assuming you created this middleware somewhere
from my_app.middlewares import GlobalLoggingMiddleware

broker = PubSubBroker(
    project_id="your-project-id",
    middlewares=[GlobalLoggingMiddleware],
)
```

**Method B: Via** `include_middleware()`

This is useful for adding middlewares to the broker `after` it has been created.

```python
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.logger import logger

# Assuming FullLoggingMiddleware is in my_app.middlewares
from my_app.middlewares import FullLoggingMiddleware

broker = PubSubBroker(project_id="some-project-id")
broker.include_middleware(FullLoggingMiddleware)

@broker.subscriber(
    alias="my_handler",
    topic_name="in_topic",
    subscription_name="sub_name",
)
async def handle_message(message: Message):
   logger.info(f"The message {message.id} arrived after passing through all middlewares.")

app = FastPubSub(broker)
```

### At Router Level

Middlewares defined on a PubSubRouter will be applied to all subscribers and publishers defined within that router. The router has the exact same capabilities of the broker, which includes the addition of middlewares at constructor and `include_middleware()` function. Furthermore, the middlewares applied at the router will be applied to all its router childrens (an their subscribers/publishers). 

If do not know what its a router and a router hierarchy, please check the [Routers and Hierarchy for Modular Applications](https://github.com/matheusvnm/fastpubsub/wiki/Routers-and-Hierarchy-for-Modular-Applications) page. We can define a router middleware as follows:


```python
from fastpubsub import PubSubRouter
from my_app.middlewares import UserAuthMiddleware

# This middleware only runs for subscribers/publishers in 'users_router'
users_router = PubSubRouter(
    prefix="users",
    middlewares=[UserAuthMiddleware],
)

```


### At Subscriber and Publisher Level

You can apply middlewares to a single subscriber or a single publisher instance.

**For a Subscriber:**

```python
from fastpubsub import FastPubSub, PubSubBroker, Message
from my_app.middlewares import SpecificDebugMiddleware

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="my-subscriber",
    topic_name="my-topic",
    subscription_name="my-subscription",
    middlewares=[SpecificDebugMiddleware],
)
async def handle_message(message: Message):
    print(message)
```

**For a Publisher:**

```python
from fastpubsub import FastPubSub, PubSubBroker
from my_app.middlewares import AddTraceMiddleware

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

# Create a publisher instance with specific middleware
my_publisher = broker.publisher(
    "my-topic",
    middlewares=[AddTraceMiddleware]
)

@app.after_startup
async def run_publish():
    await my_publisher.publish(data={"hello": "world"})
```


### Middleware Hierarchy and Flow

The key concept to remember is that the execution order for incoming and outgoing messages. The middlewares are executed in a "stack" or "onion" model. The order of execution is hierarchical and reversed depending on the message direction. The diagram below shows how this would happen for each direction:

```mermaid
graph TD
    subgraph "Incoming Flow"
        direction TB
        A[Message from Pub/Sub] --> B(Broker Middleware)
        B --> C(Router Middleware)
        C --> D(Subscriber Middleware)
        D --> E[Your Subscriber Handler]
    end

    subgraph "Outgoing Flow"
        direction TB
        F[Your code calls publish] --> G("Publisher Middleware")
        G --> H(Router Middleware)
        H --> I(Broker Middleware)
        I --> J[Send to Pub/Sub]
    end


```


# Recap

* **Purpose:** Middlewares are used to implement cross-cutting concerns (like logging, auth, metrics) that apply to multiple subscribers and publishers.
* **Dual Function:** Middlewares can intercept incoming messages via `on_message` (for subscribers) and outgoing messages via `on_publish` (for publishers).
* **How to Create:** Inherit from `BaseMiddleware` and implement `on_message` and/or `on_publish`.
* **The** `super()` **call:** You must call `await super().on_message(...)` or `await super().on_publish(...)` to pass control to the next item in the chain.
* **Multiple Ways to Apply:** Middlewares can be applied globally at the Broker (via constructor or `include_middleware`), at the domain level on a Router, or to a single Subscriber/Publisher.
* **Execution Order:** The hierarchy is stacked and reversed.
  * **Incoming:** `Broker` -> `Router` -> `Subscriber` -> `Handler`
  * **Outgoing:** `Publisher` -> `Router`-> `Broker` -> `Pub/Sub`

