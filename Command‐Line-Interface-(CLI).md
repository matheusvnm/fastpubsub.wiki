# FastPubSub Command-Line Interface (CLI)

The `fastpubsub` CLI is a powerful, production-ready tool for running and managing your fastpubsub applications. Built with [Typer](https://github.com/fastapi/typer) and powered by [Uvicorn](https://github.com/Kludex/uvicorn), it provides a seamless experience for both local development and production deployments. Its main purpose is to launch your application, start your subscriber workers, and serve the integrated FastAPI web server.

## How It Works

The CLI acts as an orchestrator for your application. When you execute the run command, the following happens:

* **Authentication Check:** It first verifies that your Google Cloud credentials are set up correctly (either via `GOOGLE_APPLICATION_CREDENTIALS` or `PUBSUB_EMULATOR_HOST`), preventing runtime authentication errors.
* **Configuration Loading:** It parses your command-line arguments (like `--workers` or `--reload`) and sets the corresponding internal enviroment variables for FastPubSub to work properly.
* **Application Import:** It imports your FastPubSub application instance using the specified path string (e.g., `my_app.main:app`).
* **Uvicorn Execution:** Finally, it hands over control to Uvicorn, a lightning-fast ASGI server, which runs your application according to the provided configuration. Your subscribers are started as background tasks within the Uvicorn event loop.


### Prerequisites

Before running the CLI, ensure you have authenticated with Google Cloud or have a PubSub emulator running locally:

```bash
# For cloud environments
gcloud auth application-default login

# OR for local development with the emulator
export PUBSUB_EMULATOR_HOST=localhost:8085
```

### How to use it

The primary command is run, which takes one required argument: the path to your FastPubSub application instance in the format `path.to.module:variable_name`.

Let's assume you have a file `my_project/main.py` with the following content:

```python
# my_project/main.py
from fastpubsub import FastPubSub, PubSubBroker

broker = PubSubBroker("your-project-id")
app = FastPubSub(broker)

@broker.subscriber("process-orders", ...)
async def handle_orders(message): ...

@broker.subscriber("send-notifications", ...)
async def handle_notifications(message): ...
```

**1. Basic Usage**

To run the application with default settings (1 worker, all subscribers active):

```shell
fastpubsub run my_project.main:app
```


**2. Development with Hot-Reloading**

For local development, the `--reload` flag will automatically restart the application whenever you save a file.

```shell
fastpubsub run my_project.main:app --reload
```


**Note:** When using `--reload`, the `--workers` option is ignored, and the application runs in a single process.

**3. Running Specific Subscribers**

In larger applications, you might want to run only a subset of your subscribers. Use the `-s` or `--subscribers` flag, which can be specified multiple times.

```shell
# This will only start the 'process-orders' subscriber
fastpubsub run my_project.main:app --subscribers process-orders

# You can also run multiple specific subscribers
fastpubsub run my_project.main:app -s process-orders -s send-notifications
```

**4. Production with Multiple Workers**

For production, you can run multiple worker processes to take advantage of multiple CPU cores.

```shell
# This will start 4 independent worker processes
fastpubsub run my_project.main:app --workers 4
```


**5. Advanced Logging**

You can control the verbosity of the application and server logs, and enable structured (JSON) logging for production environments.

```shell
# Run with debug-level logging and serialize the output to JSON
fastpubsub run my_project.main:app --log-level debug --log-serialize
```


### Observability with APM Providers

Gaining insight into your message-based application is critical. For that `fastpubsub` includes built-in support for Application Performance Monitoring (APM) providers to trace the journey of each message through your system. 

Use the `--apm` flag to enable an APM provider. When enabled, fastpubsub will automatically start and end a trace for each message processed by a subscriber, making it easy to monitor processing times and track down errors.


**Example: Running with New Relic**

To run your application with New Relic tracing enabled, first install the optional package for compatibility. :

```shell
pip install fastpubsub[newrelic]
```

After that you simply has to pass the provider to the run command:

```shell
fastpubsub run my_project.main:app --workers 4 --apm newrelic
```

With this command `fastpubsub` will then automatically create a transaction for each message, linking it to upstream traces if context is provided in the message attributes. Also the framework will add the trace context to the message attribute for other application to consume downstream. This is specially useful for linking different consumers on the same trace but on different projects. 

### Under the Hood: Integration with Uvicorn

The `fastpubsub` CLI is a convenient and powerful wrapper around Uvicorn, the industry-standard ASGI server. This integration means you get the benefits of a production-grade server without needing to manage separate processes for your web server and your Pub/Sub workers.

The following CLI options are passed directly to the underlying Uvicorn process:

* `--host`: Corresponds to Uvicorn's host parameter.
* `--port`: Corresponds to Uvicorn's port parameter.
* `--workers`: Corresponds to Uvicorn's workers parameter, spawning multiple server processes.
* `--reload`: Corresponds to Uvicorn's reload parameter for development.
* `--server-log-level`: Corresponds to Uvicorn's log_level parameter.

This unified approach simplifies your run commands and provides a single, consistent interface for configuring both the web and messaging aspects of your application.


## Recap
In this section, you've learned how to use the fastpubsub CLI. Here are the key points:

* **Core Command:** The run command is the main entry point for starting your application, requiring the path to your FastPubSub instance (e.g., main:app).
* **Development vs. Production:** Use `--reload` for an efficient local development workflow and `--workers` to scale your application across multiple CPU cores in production.
* **Granular Control:** You have fine-grained control over which subscribers to run (`--subscribers`) and how logging is configured.
* **Configuration Flexibility:** All options can be configured via command-line flags or environment variables, making it easy to integrate with different deployment environments.
