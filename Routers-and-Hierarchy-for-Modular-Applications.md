# FastPubSub Routers

Routers are a powerful feature that allows you to divide your application into smaller, more manageable pieces. They are especially useful for large applications with many subscribers and publishers, allowing you to organize your code by domain and to avoid naming conflicts.

When you create a router, you can specify a prefix that will be applied to all the subscribers and publishers in that router. This prefix will be part of 
the subscriber's alias, which is used by the CLI to select which subscribers to run. 

With this organization you can: 

* Split an application into includable modules (like FastAPI APIRouters).
* Separate logic into smaller subscribers.
* Apply different like middlewares specific to a group of subscribers.

## How to Use FastPubSub Routers

The **FastPubSub** routers can be used to organize your subscribers and publishers. 
You can create a hierarchy of routers by including routers in other routers and them to the brokers.

Here's an example of how to create a router hierarchy for a project id named `fastpubsub-pubsub-local`:

```python
# basic.py

from fastpubsub import PubSubBroker, PubSubRouter, Message
from fastpubsub.logger import logger

users_router = PubSubRouter(prefix="users")
posts_router = PubSubRouter(prefix="posts")

@users_router.subscriber(
    alias="users-subscriber",
    topic_name="users-topic",
    subscription_name="users-subscription",
)
async def handle_user_message(message: Message):
    logger.info(f"We received the message {message.id} for user handler")

@posts_router.subscriber(
    alias="posts-subscriber",
    topic_name="posts-topic",
    subscription_name="posts-subscription",
)
async def handle_post_message(message: Message):
    logger.info(f"We received the message {message.id} for post handler")

broker = PubSubBroker("fastpubsub-pubsub-local")

broker.include_router(users_router)
broker.include_router(posts_router)

app = FastPubSub(broker)

@app.after_startup
async def publish_user_message():
    await users_router.publish("users-topic", data={"username": "YuGiOh"})

@app.after_startup
async def publish_post_message():
    await posts_router.publish("posts-topic", data={"message": "Hi! This is YuGiOh Post!"})
```

```shell
# Assuming that we are using the local pubsub emulator locally on port 8085
export PUBSUB_EMULATOR_HOST=localhost:8085

fastpubsub run basic:app -s users.users-subscriber,posts.posts-subscriber
```

```shell
2025-10-21 08:44:48,332 | INFO     | 16918:134010093586240 | runner:run:55 | FastPubSub app starting...
2025-10-21 08:44:48,380 | INFO     | 16918:134010093586240 | tasks:start:74 | The handle_user_message handler is waiting for messages.
2025-10-21 08:44:48,381 | INFO     | 16918:134010093586240 | tasks:start:74 | The handle_post_message handler is waiting for messages.
2025-10-21 08:44:48,402 | INFO     | 16918:134010093586240 | pubsub:publish:305 | Message published for topic projects/fastpubsub-pubsub-local/topics/users-topic with id 9
2025-10-21 08:44:48,421 | INFO     | 16918:134010093586240 | pubsub:publish:305 | Message published for topic projects/fastpubsub-pubsub-local/topics/posts-topic with id 10
2025-10-21 08:44:48,439 | INFO     | 16918:134010093586240 | basic:handle_post_message:23 | We received the message 10 for post handler | name=handle_post_message message_id=10 topic_name=posts-topic
2025-10-21 08:44:48,440 | INFO     | 16918:134010093586240 | basic:handle_user_message:15 | We received the message 9 for user handler | name=handle_user_message message_id=9 topic_name=users-topic
2025-10-21 08:44:48,448 | INFO     | 16918:134010093586240 | tasks:_consume:131 | Message successfully processed. | name=handle_post_message message_id=10 topic_name=posts-topic
2025-10-21 08:44:48,448 | INFO     | 16918:134010093586240 | tasks:_consume:131 | Message successfully processed. | name=handle_user_message message_id=9 topic_name=users-topic

```



In this example, the `users-subscriber` will have the alias `users.users-subscriber` and the subscription name `users.users-subscription`.
The `posts-subscriber` will have the alias `posts.posts-subscriber` and the subscription name `posts.posts-subscription`.



## Nested routers

You can also nest routers to create a tree-like hierarchy.
This is useful for organizing your application into even smaller pieces.

Here's an example of how to nest routers:

```python
from fastpubsub import FastPubSub PubSubBroker, PubSubRouter, Message

banking_router = PubSubRouter(prefix="banking")
finance_router = PubSubRouter(prefix="finance")

core_router = PubSubRouter(prefix="core")
core_router.include_router(banking_router)
core_router.include_router(finance_router)


@core_router.subscriber(
    alias="core_handler",
    topic_name="one_topic",
    subscription_name="one_sub",
)
async def handle_message_core(message: Message):
    print(message)


@banking_router.subscriber(
    alias="banking_handler",
    topic_name="one_topic",
    subscription_name="one_sub_banking",
)
async def handle_message_banking(message: Message):
    print(message)


@finance_router.subscriber(
    alias="finance_handler",
    topic_name="one_topic",
    subscription_name="one_sub_finance",
)
async def handle_message_finance(message: Message):
    print(message)



broker = PubSubBroker(project_id="your-project-id")
broker.include_router(core_router)

app = FastPubSub(broker)


```

In this example, the aliases and subscription names would be:

- `handle_message_core`:
  - alias: `core.core_handler`
  - subscription name: `core.one_sub`
- `handle_message_banking`:
  - alias: `core.banking.banking_handler`
  - subscription name: `core.banking.one_sub_banking`
- `handle_message_finance`:
  - alias: `core.finance.finance_handler`
  - subscription name: `core.finance.one_sub_finance`
