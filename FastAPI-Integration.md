# FastPubSub is FastAPI

The most important concept to understand is that the FastPubSub object is a FastAPI application. It inherits directly from `fastapi.FastAPI`, which means you get all the features of a modern web framework right out of the box.

This design allows you to build applications that both consume Pub/Sub messages and serve a REST API in the same process. You can use FastAPI's dependency injection, routers, path operations, and more, just as you normally would.

A common pattern is to have a subscriber that processes data and an API endpoint that triggers a task, all in the same file:

```python
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.logger import logger
from pydantic import BaseModel

broker = PubSubBroker(project_id="my-gcp-project-id")
app = FastPubSub(broker)

class UserTask(BaseModel):
    user_id: int
    task_name: str

# 1. This is a standard FastAPI POST endpoint
@app.post("/tasks/")
async def create_task(task: UserTask):
    """
    Receives an HTTP POST request and publishes
    a message to the 'in_topic' topic.
    """
    await broker.publish(topic_name="in_topic", data=task)
    return {"message": "Task accepted"}


# 2. This is a standard FastPubSub subscriber
@broker.subscriber(alias="some_alias", 
                   topic_name="in_topic",
                   subscription_name="some_sub")
async def handle_task(message: Message):
    """
    Consumes messages from 'in_topic' and
    processes them.
    """
    task = UserTask.model_validate_json(message.data)
    logger.info(f"Processing task for user {task.user_id}...")
```
---

### The Importance of Asyncio

The PubSubBroker is designed to be fully asynchronous. Methods like `broker.publish()` are async functions and must be `await`-ed.

Because of this, if you want to call a broker method from within a FastAPI endpoint, that endpoint must be defined with `async def`. Trying to call `await broker.publish()` from a standard synchronous endpoint function (`def`) will not work.

✅ **DO THIS:**

```python
@app.post("/submit")
async def submit_data(data: MyData):
    # This works!
    await broker.publish(topic_name="my-topic", data=data)
    return {"status": "ok"}
```

❌ **DON'T DO THIS:**

```python
@app.post("/submit")
def submit_data_sync(data: MyData):
    # This will fail! You cannot 'await' in a sync function.
    await broker.publish(topic_name="my-topic", data=data)
    return {"status": "failed"}
```
---


### Boundaries: FastAPI vs. FastPubSub

This hybrid design means that two different systems (FastAPI for HTTP, FastPubSub for Pub/Sub) are running in parallel. It is crucial to understand their boundaries.

**Middlewares and Exception Handlers**

The two systems have separate middleware and exception-handling pipelines.

* **FastAPI / Starlette Middlewares & Handlers:** These intercept HTTP requests and responses. You use them to handle things like `Authorization` headers, logging HTTP requests, or catching `RequestValidationError`.

* **FastPubSub Middlewares:** These intercept **Pub/Sub messages** as they are being consumed and/or published to other topics. You use them to handle things like message-level validation, instrumentation or custom exception handling for consumer tasks.

You **cannot** use a FastAPI middleware to intercept a Pub/Sub message, and you cannot use a FastPubSub middleware to intercept an HTTP request. Errors that happen inside a `@broker.subscriber` function will not be caught by FastAPI's `@app.exception_handler`.

**Dependency Injection**

FastAPI's powerful Dependency Injection system (using `Depends`) is an HTTP-only feature.

* It works perfectly for your API endpoints (`@app.get()`, `@app.post()`, etc.).

* It does not apply to `@broker.subscriber` handlers. The message-handling system does not use FastAPI's DI, so you cannot inject dependencies into your consumer functions this way.

---

### Customizing Health Check Endpoints

By default, FastPubSub automatically adds two HTTP endpoints that you can use for liveness and readiness probes in containerized environments (like Kubernetes):

* `/consumers/alive`**:** Liveness probe.
* `/consumers/ready`**:** Readiness probe.

You just like other routers they will obey FastAPI's prefixes structure. It means that you can set a root_prefix for all routes which will include these ones. You can also customize the routes by passing arguments to the FastPubSub constructor:

```python
app = FastPubSub(
    broker,
    liveness_path="/healthz",
    readiness_path="/readyz",
)
```
---

### Current Limitations

There are two main limitations to be aware of in the current version:

**API-Only Mode:** FastPubSub currently requires at least one **@broker.subscriber** to be defined to run. An "API-only" mode (where the application only serves HTTP endpoints) is planned but not yet supported. (Tracked in [GitHub Issue #13](https://github.com/matheusvnm/fastpubsub/issues/13)).

**Handler Parameter Annotations:** The framework does not yet support FastAPI-style parameter annotations in subscriber handlers for validation of incoming messages. The only parameter supported is the `message: Message` object. This feature is planned for a future release. (Tracked in [GitHub Issue #14](https://github.com/matheusvnm/fastpubsub/issues/14)).

-- 

# Recap

* FastPubSub is a FastAPI application and supports all its features, like routers and API endpoints.
* API endpoints that call broker methods (e.g., `broker.publish(...)`) **must** be defined with `async def`.
* FastAPI's core features—like Middlewares, Exception Handlers, and Dependency Injection (Depends) only apply to your HTTP endpoints, not to your Pub/Sub handlers.
* You can customize the `liveness_path` and `readiness_path` in the FastPubSub constructor.
* FastAPI-style parameter annotations are not yet supported in subscriber functions.