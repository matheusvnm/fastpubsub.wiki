# FastPubSub Routers
As your application grows, managing all your subscribers and publishers in a single file can become cumbersome. Routers are a powerful feature, inspired by FastAPI's APIRouter, designed to help you organize and scale your application by dividing it into smaller, more manageable modules.

## Why Use Routers?
Using routers provides several key architectural benefits:

* **Logical Separation:** Organize your subscribers and publishers by domain or feature (e.g., `users`, `orders`, `notifications`). This makes your codebase easier to navigate and understand.
* **Code Modularity:** Split your application into multiple Python files and directories. Each module can define its own self-contained router, which is then included in the main application.
* **Avoid Naming Conflicts:** Routers use a `prefix` to namespace the aliases of their subscribers. This prevents two subscribers from different domains from having the same alias (e.g., `users.create` and `orders.create`).
* **Scoped Configurations:** Apply configurations, such as a specific set of middlewares, to an entire group of subscribers at once.





## Core Concepts: Prefix and Aliasing
The key to understanding routers is the prefix. When you create a router, you give it a string prefix that will be prepended to the `alias` and the `subscription_name` of every subscriber defined within it. The final alias, used by the CLI, is constructed as prefix.alias.

**Example:**

* A router defined as `users_router = PubSubRouter(prefix="users")`
* With a subscriber defined as `@users_router.subscriber(alias="new-user", subscription_name="new-accounts", ...)`
* Will result in the final, fully-qualified alias and subscription name: `users.new-user` and `users.new-accounts`).

## How to Use Routers

Using routers is a simple, three-step process: create, define, and include.

1. **Create a Router:** Instantiate **PubSubRouter** in a separate module, providing a unique **prefix**.
2. **Define Subscribers:** Use the router's `@router.subscriber()` decorator, just as you would with a broker.
3. **Include the Router:** In your main application file, import the router instance and include it in your central broker using `broker.include_router()`.


**Example: A Multi-File Application**

Let's structure a simple application with two domains, `users` and `posts`, for project id named `fastpubsub-pubsub-local`: 


**Project Structure:**

```
some_app/
├── users_domain/
│   └── router.py
├── posts_domain/
│   └── router.py
└── main.py
```

**File:** `some_app/users_domain/router.py`


```python3
from fastpubsub import PubSubRouter, Message
from fastpubsub.logger import logger

# 1. Create a router with a 'users' prefix
users_router = PubSubRouter(prefix="users")

@users_router.subscriber(
    alias="created",
    topic_name="users-topic",
    subscription_name="users-subscription",
)
async def handle_user_message(message: Message):
    logger.info(f"Processing message {message.id} in the users domain.")

```


**File:** `some_app/posts_domain/router.py`

```python3
from fastpubsub import PubSubRouter, Message
from fastpubsub.logger import logger

# 1. Create a router with a 'posts' prefix
posts_router = PubSubRouter(prefix="posts")

@posts_router.subscriber(
    alias="published",
    topic_name="posts-topic",
    subscription_name="posts-subscription",
)
async def handle_post_message(message: Message):
    logger.info(f"Processing message {message.id} in the posts domain.")
```


**File:** `some_app/main.py`


```python
from fastpubsub import FastPubSub, PubSubBroker

# Import the router instances from your modules
from some_app.users_domain.router import users_router
from some_app.posts_domain.router import posts_router

# The central broker for your application
broker = PubSubBroker("fastpubsub-pubsub-local")

# 3. Include the routers in the broker
broker.include_router(users_router)
broker.include_router(posts_router)

# The main application instance
app = FastPubSub(broker)

@app.after_startup
async def test_publish():
    # Routers can also publish messages
    await users_router.publish("users-topic", data={"username": "Yugi"})
    await posts_router.publish("posts-topic", data={"title": "My New Post"})
```

You can now run subscribers from specific routers using their fully-qualified alias (`prefix.alias`) with the `-s` flag.

```shell
# Set up your environment (e.g., for the local emulator)
export PUBSUB_EMULATOR_HOST=localhost:8085

# Run only the subscriber from the users router
fastpubsub run my_app.main:app -s users.created

# Run subscribers from both routers
fastpubsub run my_app.main:app -s users.created -s posts.published
```

After running the command, you will see logs indicating that the correct handlers are processing their messages, demonstrating that the modular structure is working.


## How to Use Represent a Complex Router Hierarchy

TODO:


## Recap

* **Purpose:** Routers are the primary tool for organizing a large FastPubSub application into smaller, domain-specific modules.
* **Prefix is Key:** Each router is defined with a prefix that namespaces its subscribers' aliases.
* **Modular Structure:** You define routers in separate files and then use `broker.include_router()` to plug them into your main application.
* **CLI Integration:** You can select which subscribers to run on the CLI by using their fully-qualified alias: `prefix.alias`.
* **Broker-like Interface:** Routers have a similar interface to the broker, allowing you to define subscribers and publish messages directly from them (`router.publish(...)`).
