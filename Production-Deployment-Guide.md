# Production Deployment Guide

FastPubSub applications are designed to be simple to run and scale in production. The `fastpubsub run` command is the standard way to run your application. It uses Uvicorn under the hood, a lightning-fast ASGI server, and is production-ready.

```shell
fastpubsub run my_app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

> **Note**: Unlike a standard ASGI framework like FastAPI, FastPubSub integrates its consumer lifecycle (startup, shutdown, and message polling) directly into its CLI. Because of this, you must use the `fastpubsub run` command to start your application. You cannot run it directly with an external process manager like Gunicorn or a plain Uvicorn command.

This guide covers the main concepts and strategies for running your consumers reliably and at scale.



## Deployment Concepts



### Replication
You scale a FastPubSub application by running multiple instances of it. FastPubSub consumers are designed to work with Google PubSub's pull subscriptions. This model is inherently designed for high-availability (HA) and horizontal scaling.

You can run multiple instances (e.g., containers, VMs) of the exact same `fastpubsub run` command. All instances will connect to the same PubSub subscription, and Google Cloud will automatically load-balance the messages between your running instances (according to the maximum pulled messages you set). This allows you to scale your processing power up or down simply by changing the number of running replicas.

### Auto-Healing and Restarts

Your FastPubSub consumers should be designed to be stateless. The state of which messages have been processed should be managed by Google PubSub (via acknowledgments) or in an external database.

Because they are stateless, your application instances can be shut down, restarted, or moved at any time without data loss. If an instance fails or crashes, your orchestration system (like Kubernetes or `systemd`) should be configured to simply restart the `fastpubsub run` process. Once restarted, the instance will reconnect to the PubSub subscription and automatically resume processing any available messages.

### Resource Usage and Limits

A single` fastpubsub run` command (with `--workers 1`) runs in a single Python process. To utilize multiple CPU cores, you must run **multiple worker processes**.

You can achieve this in two ways:
1. **Vertical Scaling (In-Place):** Use the `--workers` flag to start multiple worker processes on a single machine (e.g., `fastpubsub run ... --workers 4`).
2. **Horizontal Scaling (Out-Scaling):** Run multiple instances of `fastpubsub run ... --workers 1` across multiple machines or containers.


### Multiple Workers and Resources

When you use the `--workers` flag, the `fastpubsub` command starts one master process which manages several worker processes.

It's important to understand that each worker process is a **completely separate Python process**. This means:

* Each worker will load your entire application, including all modules, models, and clients, into its own memory.
* **Resource usage is duplicated.** If one worker process uses 100MB of RAM, 4 worker processes will use approximately 400MB of RAM (plus the memory for the master process).
* This model allows your application to bypass the Python Global Interpreter Lock (GIL) and utilize all available CPU cores on the machine.



### The Kubernetes Strategy: 1 Worker per Pod


For container-based orchestration like Kubernetes, the **strongly encouraged strategy** is to set `--workers 1` inside your container.

You should then let Kubernetes handle scaling by creating or destroying multiple copies of your container (called "**Pods**"). This is a more robust and standard cloud-native pattern.

This approach allows for:

* **Finer-grained scaling:** Scale up or down one Pod at a time.

* **Better resource management:** Kubernetes can schedule many small Pods more easily across different machines (nodes) in your cluster.

* **Isolation:** If one worker process crashes, Kubernetes just restarts that single Pod, minimizing impact on other workers.

You can then use a **Horizontal Pod Autoscaler (HPA)** to automatically scale the number of Pods based on metrics like CPU usage or a custom metric (like the PubSub subscription's `Oldest unacked message age`).

### Production Configuration and Logging

Your application code should **not** contain hardcoded production values like your `project_id` or credentials. The best practice is to load these from environment variables.

You can use Pydantic's `BaseSettings` management or simple `os.environ` calls.

**Example: Configuring the Broker**

Instead of this:

```python
# Unsafe: Hardcoded values
broker = PubSubBroker(project_id="my-prod-project")
app = FastPubSub(broker)
```

Do this:

```python
# main.py
import os
from fastpubsub import FastPubSub, PubSubBroker

# Load from environment variables
PROJECT_ID = os.environ.get("GCP_PROJECT_ID")
# GOOGLE_APPLICATION_CREDENTIALS is read automatically by the Google SDK and FastPubSub

if not PROJECT_ID:
    raise RuntimeError("GCP_PROJECT_ID environment variable not set.")

broker = PubSubBroker(project_id=PROJECT_ID)
app = FastPubSub(broker)

# ... your subscribers
```

In your Kubernetes `deployment.yaml`, you will inject these environment variables from `ConfigMaps` or `Secrets`.

When it comes to logging, FastPubSub logs data to `stdout` and `stderr` by default. This is the correct and desired behavior for a production containerized application. In a Kubernetes environment, the container runtime will capture the stdout and stderr streams. 

These logs can then be automatically collected, aggregated, and forwarded to your cluster's logging solution (e.g., Google Cloud Logging (Stackdriver), Datadog, or an ELK stack) by a daemonset like `fluentd`. This pattern allows you to have centralized logging for all your running Pods without any file-based log rotation or management within your application container.


## Kubernetes Deployment 101

The next steps describe the usual flow for creating a FastPubSub deployment in Kubernetes in the way, we tested and recomend.

### 1. Choose you application structure (Hybrid vs. Standalone)

Before writing your deployment.yaml, you must know if your app is **hybrid** or **consumer-only**.

* **Hybrid App:** Contains both `@broker.subscriber` handlers and FastAPI HTTP endpoints (e.g., `@app.get`, `@app.post`). These apps must expose the health check endpoints. 

* **Standalone App:** Contains only `@broker.subscriber` handlers. The `fastpubsub run` command still runs a web server (Uvicorn) to manage the lifecycle, but it will not have any user-defined routes.

By default FastPubSub only creates alive/ready routes for consumers. You should create your own for your Rest API in case of a hybrid application.


### 2. Create your Dockerfile

You must create a image to deploy in a Kubernetes cluster. We recomend using a multi-stage build as it creates a minimal production image by separating the build-time dependencies (like build) from the runtime dependencies. This results in a smaller, more secure image. 

> **Tip**: We use the `python:3.12-slim` image as our base. The `-slim` variants are significantly smaller than the default images because they omit common development tools, making them ideal for production.


```dockerfile
# --- Build Stage ---
# Use a full-featured image to build our dependencies
FROM python:3.12 as builder

WORKDIR /usr/src/app

# Install build-time dependencies
RUN pip install --upgrade pip
RUN pip install poetry

# Copy just the dependency manifests
COPY poetry.lock pyproject.toml ./

# Install *only* production dependencies into a virtual environment
# This caches our dependencies in a separate layer
RUN poetry config virtualenvs.in-project true && \
    poetry install --no-root --no-dev --no-interaction --no-ansi


FROM python:3.12-slim

WORKDIR /app

# Set non-privileged user
RUN groupadd -r appuser && useradd -r -g appuser appuser
USER appuser

# Copy the virtual environment from the build stage
COPY --from=builder --chown=appuser:appuser /usr/src/app/.venv ./.venv

# Copy our application code
COPY --chown=appuser:appuser . .

CMD [".venv/bin/fastpubsub", "run", "my_project.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

After creating this image you should push it to a container registry (like Google Artifact Registry, Docker Hub, or GitHub Container Registry). In this way your Kubernetes Control-Plane can pull it for further deployments.

### 3. Create Your Kubernetes Deployment Manifest

After setting the image and push it to a registry now we need to create our `deployment.yaml`. It is a file that defines how Kubernetes should run and manage your application.

It includes:

* The image you created.
* The amount of replicas.
* The environment variables and secrets.
* The liveness and readiness health checks.
* The instructions of how long to wait for a graceful shutdown.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastpubsub-worker
spec:
  replicas: 3  # <-- Scale this number based on your PubSub backlog
  selector:
    matchLabels:
      app: fastpubsub-worker
  template:
    metadata:
      labels:
        app: fastpubsub-worker
    spec:
      containers:
      - name: app
        image: my-registry/my-fastpubsub-app:latest
        ports:
        - containerPort: 8000
        env:
        - name: "GCP_PROJECT_ID"
          value: "your-project-id"
        - name: "GOOGLE_APPLICATION_CREDENTIALS"
          value: "/path/to/creds/in/container"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "1"
        livenessProbe:
          httpGet:
            path: /consumers/alive
            port: 8000
          initialDelaySeconds: 15
          periodSeconds: 20
        readinessProbe:
          httpGet:
            path: /consumers/ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 10
      terminationGracePeriodSeconds: 60
```

### How The Health Probes Work

It is crucial to understand what these two probes are testing:

* **Liveness Probe (**`/consumers/alive`**):** This is a simple check. It confirms that the Uvicorn web server managed by the `fastpubsub run` command is running and responding to HTTP requests. If this endpoint fails, Kubernetes knows the container's main process has frozen or crashed and will restart it. We also check if the StreamingPull requests are active (even if is not running yet).

* **Readiness Probe (**`/consumers/ready`**):** This is a more specific and important check. It confirms that the `PubSubBroker` has successfully started all its background consumer tasks and that they are actively polling for messages.
  * If this endpoint returns `200 OK`, it means the application is ready to start processing messages. Kubernetes will mark the Pod as "Ready."
  * If this endpoint returns `530 Service Unavailable`, it means the app is still starting up or has encountered an error. Kubernetes will wait and not consider the Pod ready, which prevents a rolling deploy from proceeding until the consumers are healthy.


### Graceful Shutdown

When you roll out a new deployment, Kubernetes sends a `SIGTERM` signal to the old Pods. The `fastpubsub run` process is designed to catch this signal and perform a graceful shutdown:
1. It immediately signals all `PubSubBroker` consumer tasks to stop polling for new messages.
2. It waits for any in-flight messages (those already being processed by your handlers) to be cancelled.
3. Once all active tasks are cancelled, the process exits cleanly.

The `terminationGracePeriodSeconds: 60` setting in your `deployment.yaml` tells Kubernetes to **wait up to 60 seconds** for this process to complete. If your message handlers sometimes take longer than the K8s default (30s), you should increase this value to prevent messages from being forcefully terminated mid-process.


## Virtual Machines Deployment 101

When deploying on a single Virtual Machine, your strategy is different. Instead of scaling the number of _machines_ (or Pods), you will scale the number of **worker processes** on that one machine.


**Running with Multiple Workers**

The `fastpubsub run` command lets you do this directly with the `--workers` option. This command will start one master process that manages four separate worker processes, allowing your app to use multiple CPU cores.

```shell
fastpubsub run my_app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

> **Note**: A common recommendation for the number of workers is `(2 * CPU_CORES) + 1`. For a 4-core VM, this would be `(2 * 4) + 1 = 9` workers. You should monitor your application's CPU and memory usage and adjust this number to fit your specific needs.

### Manage as a Service (systemd)

You should not run the `fastpubsub run` command directly in your terminal. To run your application as a persistent service, you should use a process manager like `systemd`, which is standard on most modern Linux distributions.

This strategy involves creating a `.service` configuration file that tells the OS how to start, stop, and restart your application. 
This file would:

* Define the full `ExecStart` command (e.g., `/path/to/your/venv/bin/fastpubsub run ...`).
* Specify the user and working directory for the process.
* Load any needed environment variables (like `GCP_PROJECT_ID`).
* Set a `Restart=always` policy to automatically restart the service if it crashes.

You would then use `systemctl enable fastpubsub` to make it start on boot and `systemctl start fastpubsub` to run it.





## Recap
Here's the summary of the deployment strategies:

* Entrypoint: Always use `fastpubsub run my_app.main:app` to start your application.
* Configuration: Load sensitive config from environment variables, not hardcoded.
* Logging: Log to `stdout` and `stderr` and let your orchestrator handle aggregation.
* **Kubernetes:**
* Use a **multi-stage** build for a small, secure Docker image.
  * Set `--workers 1` in your `Dockerfile` `CMD`.
  * Scale by increasing the `replicas` count in your K8s `Deployment`.
  * Use `env` or `secretKeyRef` to inject configuration.
  * Use the built-in `/consumers/alive` and `/consumers/ready` endpoints for `livenessProbe` and `readinessProbe`.
  * Set `terminationGracePeriodSeconds` to allow for graceful shutdowns.
* **Virtual Machine:**
  * Set `--workers N` based on your VM's CPU cores (e.g., `(2 * CPU_CORES) + 1`).
  * Use `systemd` to manage the process as a long-running service.
