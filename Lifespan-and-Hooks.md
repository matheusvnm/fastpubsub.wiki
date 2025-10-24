# Application Lifespan and Event Hooks

In FastPubSub, the application lifecycle is managed using its own built-in lifespan event handler. This implementation is directly based on the standard [FastAPI lifespan context manager](https://fastapi.tiangolo.com/advanced/events/) and is designed to run your broker and subscribers within the same event loop as your web server.

When your FastPubSub application starts, its internal lifespan function is executed. This function handles the process of starting and stopping the broker, and within this sequence, it provides four specific hook decorators for you to add your own custom logic.

## The Four Event Hooks

FastPubSub provides four decorators to hook into the application's lifecycle. These are the recommended way to manage resources for most use cases, as they are called at precise moments relative to the broker's state.

`@app.on_startup`

This hook runs after the application process has started but before the `broker.start()` method is called.

* **When to use it:** Ideal for setting up essential, long-lived resources that your subscribers will need before they start pulling messages.
* **Example:** Creating a database connection pool or initializing an HTTP client session.

```python
import asyncpg
from fastpubsub import FastPubSub, PubSubBroker

broker = PubSubBroker("your_project_id")
app = FastPubSub(broker)

@app.on_startup
async def setup_database():
    print("Connecting to the database...")
    app.state.db_pool = await asyncpg.create_pool(
        user="user", password="password", database="db", host="127.0.0.1"
    )
    print("Database connection pool created.")

```


`@app.after_startup`

This hook runs immediately after the `broker.start()` method has successfully completed and your subscribers are actively running and polling for messages.

* **When to use it:** Perfect for running logic that needs to interact with the (now active) broker or subscribers.
* **Example:** Publishing a "service online" message or triggering an initial health check.

```python
@app.after_startup
async def announce_startup():
    print("Subscribers are running. Publishing startup message.")
    await broker.publish("system_logs", data={"status": "online"})
```

`@app.on_shutdown`

This hook runs as soon as the application receives a shutdown signal (e.g., `SIGTERM`), but before the `broker.shutdown()` method is called. Your subscribers are still running at this point.

* **When to use it:** Ideal for initiating a graceful shutdown. You can set a flag to tell long-running handlers to stop accepting new work or to finish up quickly.
* **Example:** Setting a global shutdown flag.

```python
app.state.is_shut_down = False

@app.on_shutdown
async def prepare_for_shutdown():
    print("Shutdown signal received. Preparing to stop...")
    app.state.is_shut_down = True
```

`@app.after_shutdown`

This hook runs after the `broker.shutdown()` method has completed and all subscriber tasks have been gracefully stopped. It is the last piece of FastPubSub logic to run.

* **When to use it:** Ideal for final cleanup and releasing the resources you created in `on_startup`.
* **Example:** Closing the database connection pool.

```python
@app.after_shutdown
async def cleanup_database():
    if hasattr(app.state, "db_pool"):
        print("Closing database connection pool...")
        await app.state.db_pool.close()
        print("Database pool closed.")
```

## The Complete Order of Execution

The FastPubSub application lifecycle follows a single, strict order managed by its internal lifespan context. The `on_*` hooks run before the broker action, and the `after_*` hooks run after.

```mermaid
sequenceDiagram
    participant CLI
    participant Broker

    CLI->>App: fastpubsub run ...
    
    Note over App: Enters `lifespan` (before yield)
    App->>App: Executes @app.on_startup hooks
    App->>Broker: broker.start()
    Broker-->>App: Subscribers are running
    App->>App: Executes @app.after_startup hooks
    Note over App, Broker: Application is now running and processing messages...
    
    CLI->>App: (Shutdown signal received)
    
    Note over App: Resumes `lifespan` (after yield)
    App->>App: Executes @app.on_shutdown hooks
    App->>Broker: broker.shutdown()
    Broker-->>App: Subscribers are stopped
    App->>App: Executes @app.after_shutdown hooks
    App-->>CLI: Process exits
```


## Advanced: Using a Custom Lifespan

For advanced use cases, FastPubSub also supports passing a custom lifespan context manager during its initialization, just like in FastAPI.

When you do this, FastPubSub executes its entire built-in lifecycle (including all four event hooks and the broker start/stop) within the `yield` block of your custom function. This allows you to manage global resources (like an HTTP client) in the outer `lifespan` and use them inside the FastPubSub hooks.

```python
from contextlib import asynccontextmanager
import httpx
from fastpubsub import FastPubSub, PubSubBroker

# --- 1. Define the Custom Lifespan ---
# This manages "global" resources for the entire application.
@asynccontextmanager
async def global_lifespan(app: FastPubSub):
    print("GLOBAL LIFESPAN: Starting up...")
    # Create a single, shared HTTP client
    async with httpx.AsyncClient() as client:
        app.state.http_client = client
        print("GLOBAL LIFESPAN: HTTP client created.")
        
        # --- This is where FastPubSub's entire lifecycle runs ---
        yield
        # --- FastPubSub's lifecycle is now finished ---
        
    print("GLOBAL LIFESPAN: HTTP client closed.")
    print("GLOBAL LIFESPAN: Shutting down...")

# --- 2. Create the App and Pass the Lifespan ---
broker = PubSubBroker("your_project_id")
app = FastPubSub(broker, lifespan=global_lifespan)

# --- 3. Define FastPubSub's Hooks ---
# These hooks run *inside* the 'yield' block of the global_lifespan.

@app.on_startup
async def on_startup_hook():
    # This runs *after* the http_client is created.
    print("  FastPubSub Hook: @app.on_startup")
    # We can now use the client to register with a service registry.
    try:
        await app.state.http_client.post("http://service-registry/register")
        print("  FastPubSub Hook: Registered with service registry.")
    except Exception as e:
        print(f"  FastPubSub Hook: Failed to register: {e}")

@app.after_startup
async def after_startup_hook():
    print("  FastPubSub Hook: @app.after_startup (Broker is running)")

@app.on_shutdown
async def on_shutdown_hook():
    print("  FastPubSub Hook: @app.on_shutdown")
    # We can use the client to deregister.
    try:
        await app.state.http_client.post("http://service-registry/deregister")
        print("  FastPubSub Hook: Deregistered from service registry.")
    except Exception as e:
        print(f"  FastPubSub Hook: Failed to deregister: {e}")

@app.after_shutdown
async def after_shutdown_hook():
    print("  FastPubSub Hook: @app.after_shutdown (Broker is stopped)")
```

This gives you a powerful way to separate your application's global resources from the broker-specific logic.

# Recap

* **Built on FastAPI's Lifespan:** FastPubSub manages its lifecycle using a built-in function that follows the standard lifespan context manager pattern.
* **Four Specific Hooks:** FastPubSub provides four decorators for fine-grained control: on_startup, after_startup, on_shutdown, and after_shutdown.
* `on_*` **vs.** `after_*`**:** `on_*` hooks run before the corresponding broker action (start/stop), while `after_*` hooks run after it.
* **Custom Lifespan Support:** You can pass your own lifespan function to the FastPubSub constructor for advanced resource management.
* **Precise Control:** This model gives you the exact points you need to safely set up resources, run logic after subscribers are active, and tear down everything gracefully.