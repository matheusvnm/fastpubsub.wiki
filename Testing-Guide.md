# Testing Guide

Testing is crucial for building reliable Pub/Sub applications with FastPubSub. This guide covers different testing strategies, from unit tests to integration tests, and shows you how to use FastPubSub's built-in testing utilities.

## Testing Strategies Overview

FastPubSub applications can be tested at multiple levels:

1. **Unit Tests**: Test individual subscribers and publishers in isolation
2. **Integration Tests**: Test the full message flow with the Google Pub/Sub emulator
3. **End-to-End Tests**: Test the complete application with real infrastructure

Each level has its place in your testing strategy, and FastPubSub provides tools to support all of them.

---

## Unit Testing with PubSubTestClient

FastPubSub provides `PubSubTestClient`, an in-memory testing utility that allows you to test your message handlers without needing the Google Pub/Sub emulator. This makes unit tests fast and simple.

### Basic Unit Test Example

```python
import pytest
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.testing import PubSubTestClient

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="user-handler",
    topic_name="user-events",
    subscription_name="user-events-subscription",
)
async def handle_user_event(message: Message):
    data = message.data.decode("utf-8")
    return f"Processed: {data}"

@pytest.mark.asyncio
async def test_user_event_handler():
    # Create a test client
    async with PubSubTestClient(broker) as client:
        # Publish a test message
        await client.publish("user-events", data=b"test-data")
        
        # The subscriber automatically processes the message
        # You can add assertions on side effects here
        # (e.g., database checks, mock calls, etc.)
```

### Testing with Pydantic Models

```python
import pytest
from pydantic import BaseModel
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.testing import PubSubTestClient

class User(BaseModel):
    name: str
    email: str
    age: int

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

processed_users = []

@broker.subscriber(
    alias="user-processor",
    topic_name="user-created",
    subscription_name="user-created-subscription",
)
async def process_new_user(message: Message):
    user = User.model_validate_json(message.data)
    processed_users.append(user)

@pytest.mark.asyncio
async def test_process_new_user():
    processed_users.clear()
    
    async with PubSubTestClient(broker) as client:
        test_user = User(name="Alice", email="alice@example.com", age=30)
        
        # Publish using Pydantic model (auto-serialized to JSON)
        await client.publish("user-created", data=test_user)
        
        # Verify the user was processed
        assert len(processed_users) == 1
        assert processed_users[0].name == "Alice"
        assert processed_users[0].email == "alice@example.com"
```

### Testing Exception Handling

```python
import pytest
from fastpubsub import FastPubSub, PubSubBroker, Message
from fastpubsub.exceptions import Drop, Retry
from fastpubsub.testing import PubSubTestClient

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="validation-handler",
    topic_name="events",
    subscription_name="events-subscription",
)
async def validate_event(message: Message):
    data = message.data.decode("utf-8")
    
    if data == "invalid":
        raise Drop("Invalid message format")
    
    if data == "retry":
        raise Retry("Temporary failure")
    
    return "Success"

@pytest.mark.asyncio
async def test_drop_exception():
    async with PubSubTestClient(broker) as client:
        # This should not raise - Drop is handled gracefully
        await client.publish("events", data=b"invalid")

@pytest.mark.asyncio
async def test_retry_exception():
    async with PubSubTestClient(broker) as client:
        # Retry exceptions are also handled
        await client.publish("events", data=b"retry")
```

---

## Mocking and Isolation

### Mocking Publishers

When testing code that publishes messages, you can mock the publisher to avoid actual publishing:

```python
import pytest
from unittest.mock import AsyncMock, patch
from fastpubsub import PubSubBroker

broker = PubSubBroker(project_id="your-project-id")

class UserService:
    def __init__(self, broker):
        self.user_publisher = broker.publisher("user-events")
    
    async def create_user(self, name: str, email: str):
        # Save to database...
        user_data = {"name": name, "email": email}
        
        # Publish event
        await self.user_publisher.publish(data=user_data)
        
        return user_data

@pytest.mark.asyncio
async def test_user_service_publishes_event():
    # Mock the publisher
    mock_publisher = AsyncMock()
    
    with patch.object(broker, 'publisher', return_value=mock_publisher):
        service = UserService(broker)
        await service.create_user("Bob", "bob@example.com")
        
        # Verify publish was called with correct data
        mock_publisher.publish.assert_called_once()
        call_kwargs = mock_publisher.publish.call_args.kwargs
        assert call_kwargs["data"]["name"] == "Bob"
```

### Mocking External Dependencies

```python
import pytest
from unittest.mock import AsyncMock, patch
from fastpubsub import PubSubBroker, Message
from fastpubsub.testing import PubSubTestClient

broker = PubSubBroker(project_id="your-project-id")

@broker.subscriber(
    alias="email-handler",
    topic_name="user-created",
    subscription_name="user-created-subscription",
)
async def send_welcome_email(message: Message):
    user_data = message.data.decode("utf-8")
    
    # External email service
    from my_app.email_service import EmailService
    email_service = EmailService()
    await email_service.send_email(user_data)

@pytest.mark.asyncio
async def test_send_welcome_email():
    # Mock the email service
    with patch('my_app.email_service.EmailService') as MockEmailService:
        mock_email = AsyncMock()
        MockEmailService.return_value = mock_email
        
        async with PubSubTestClient(broker) as client:
            await client.publish("user-created", data=b"user@example.com")
            
            # Verify email service was called
            mock_email.send_email.assert_called_once()
```

---

## Testing Middlewares

Middlewares can be tested in isolation or as part of the subscriber chain.

### Testing Middleware in Isolation

```python
import pytest
from fastpubsub import Message, BaseMiddleware

class LoggingMiddleware(BaseMiddleware):
    def __init__(self):
        super().__init__()
        self.logged_messages = []
    
    async def on_message(self, message: Message):
        self.logged_messages.append(message.id)
        return await super().on_message(message)

@pytest.mark.asyncio
async def test_logging_middleware():
    middleware = LoggingMiddleware()
    
    # Create a test message
    test_message = Message(
        id="test-123",
        data=b"test-data",
        attributes={},
        ordering_key="",
        publish_time=None,
        ack_id="ack-123",
    )
    
    # Process through middleware
    await middleware.on_message(test_message)
    
    # Verify logging
    assert "test-123" in middleware.logged_messages
```

### Testing Middleware with Subscribers

```python
import pytest
from fastpubsub import FastPubSub, PubSubBroker, Message, Middleware, BaseMiddleware
from fastpubsub.testing import PubSubTestClient

class CounterMiddleware(BaseMiddleware):
    def __init__(self):
        super().__init__()
        self.count = 0
    
    async def on_message(self, message: Message):
        self.count += 1
        return await super().on_message(message)

broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

counter_middleware = CounterMiddleware()

@broker.subscriber(
    alias="counter-handler",
    topic_name="events",
    subscription_name="events-subscription",
    middlewares=[Middleware(lambda: counter_middleware)],
)
async def handle_event(message: Message):
    pass

@pytest.mark.asyncio
async def test_middleware_counts_messages():
    counter_middleware.count = 0
    
    async with PubSubTestClient(broker) as client:
        # Publish 3 messages
        for i in range(3):
            await client.publish("events", data=f"message-{i}".encode())
        
        # Verify middleware counted all messages
        assert counter_middleware.count == 3
```

---

## Testing Routers

Routers can be tested the same way as the main broker:

```python
import pytest
from fastpubsub import PubSubBroker, PubSubRouter, Message
from fastpubsub.testing import PubSubTestClient

broker = PubSubBroker(project_id="your-project-id")
users_router = PubSubRouter(prefix="users")

processed_events = []

@users_router.subscriber(
    alias="created",
    topic_name="user-created",
    subscription_name="user-created-subscription",
)
async def handle_user_created(message: Message):
    processed_events.append("created")

broker.include_router(users_router)

@pytest.mark.asyncio
async def test_router_subscriber():
    processed_events.clear()
    
    async with PubSubTestClient(broker) as client:
        await client.publish("user-created", data=b"test")
        
        assert "created" in processed_events
```

---

## Integration Testing with Emulator

For integration tests, use the Google Pub/Sub emulator to test the full message flow including topic creation, subscription management, and message delivery.

### Setting Up the Emulator

Using Docker Compose:

```yaml
services:
  pubsub-emulator:
    image: google/cloud-sdk:emulators
    command: gcloud beta emulators pubsub start --project=test-project --host-port=0.0.0.0:8085
    ports:
      - "8085:8085"
    environment:
      - CLOUDSDK_CORE_PROJECT=test-project
```

Start the emulator:
```bash
docker compose up -d pubsub-emulator
export PUBSUB_EMULATOR_HOST="localhost:8085"
```

### Integration Test Example

```python
import pytest
import asyncio
from fastpubsub import FastPubSub, PubSubBroker, Message

# Integration tests use the real emulator
broker = PubSubBroker(project_id="test-project")
app = FastPubSub(broker)

received_messages = []

@broker.subscriber(
    alias="integration-handler",
    topic_name="integration-test-topic",
    subscription_name="integration-test-subscription",
    autocreate=True,  # Let FastPubSub create topic/subscription
)
async def handle_integration_message(message: Message):
    received_messages.append(message.data.decode("utf-8"))

@pytest.mark.asyncio
async def test_end_to_end_message_flow():
    received_messages.clear()
    
    # Start the broker
    await broker.start()
    
    try:
        # Publish a message
        await broker.publish("integration-test-topic", data=b"integration-test-data")
        
        # Wait for message to be processed
        await asyncio.sleep(1)
        
        # Verify message was received
        assert "integration-test-data" in received_messages
    finally:
        # Clean shutdown
        await broker.shutdown()
```

### Testing Graceful Shutdown

```python
import pytest
import asyncio
from fastpubsub import FastPubSub, PubSubBroker, Message

broker = PubSubBroker(project_id="test-project", shutdown_timeout=5.0)
app = FastPubSub(broker)

processing_completed = []

@broker.subscriber(
    alias="slow-handler",
    topic_name="slow-topic",
    subscription_name="slow-subscription",
    autocreate=True,
)
async def slow_handler(message: Message):
    await asyncio.sleep(2)  # Simulate slow processing
    processing_completed.append(message.id)

@pytest.mark.asyncio
async def test_graceful_shutdown_waits_for_messages():
    processing_completed.clear()
    
    await broker.start()
    
    # Publish a message
    await broker.publish("slow-topic", data=b"test")
    
    # Immediately trigger shutdown
    await broker.shutdown()
    
    # Message should have been processed despite shutdown
    assert len(processing_completed) == 1
```

---

## Testing Best Practices

### 1. Use Fixtures for Common Setup

```python
import pytest
from fastpubsub import PubSubBroker
from fastpubsub.testing import PubSubTestClient

@pytest.fixture
async def test_broker():
    broker = PubSubBroker(project_id="test-project")
    yield broker
    # Cleanup if needed
    await broker.shutdown()

@pytest.fixture
async def test_client(test_broker):
    async with PubSubTestClient(test_broker) as client:
        yield client

@pytest.mark.asyncio
async def test_with_fixtures(test_client):
    await test_client.publish("topic", data=b"test")
```

### 2. Clear State Between Tests

```python
# Global state for testing
processed_messages = []

@pytest.fixture(autouse=True)
def clear_state():
    """Automatically clear state before each test"""
    processed_messages.clear()
    yield
    processed_messages.clear()
```

### 3. Test Both Success and Failure Cases

```python
@pytest.mark.asyncio
async def test_successful_processing(test_client):
    await test_client.publish("events", data=b"valid-data")
    # Assert success

@pytest.mark.asyncio
async def test_handles_invalid_data(test_client):
    await test_client.publish("events", data=b"invalid-data")
    # Assert proper error handling
```

### 4. Use Parametrized Tests

```python
@pytest.mark.parametrize("message_data,expected_result", [
    (b"valid", "processed"),
    (b"invalid", "dropped"),
    (b"retry", "retried"),
])
@pytest.mark.asyncio
async def test_message_processing(test_client, message_data, expected_result):
    await test_client.publish("events", data=message_data)
    # Assert expected_result
```

### 5. Test Concurrent Message Processing

```python
@pytest.mark.asyncio
async def test_concurrent_processing(test_client):
    # Publish multiple messages concurrently
    await asyncio.gather(*[
        test_client.publish("events", data=f"message-{i}".encode())
        for i in range(10)
    ])
    
    # Assert all were processed correctly
```

---

## Continuous Integration Setup

### pytest Configuration

Create a `pytest.ini` file:

```ini
[pytest]
asyncio_mode = auto
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=fastpubsub --cov-report=html

# Run only unit tests
pytest tests/unit/

# Run only integration tests
pytest tests/integration/

# Run specific test file
pytest tests/unit/test_subscribers.py
```

### GitHub Actions Example

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      pubsub-emulator:
        image: google/cloud-sdk:emulators
        ports:
          - 8085:8085
        options: >-
          --health-cmd "curl -f http://localhost:8085 || exit 1"
          --health-interval 10s
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -e .
          pip install pytest pytest-asyncio pytest-cov
      
      - name: Run tests
        env:
          PUBSUB_EMULATOR_HOST: localhost:8085
        run: pytest --cov=fastpubsub --cov-report=xml
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

---

## Recap

- **PubSubTestClient**: Use for fast, in-memory unit tests without the emulator
- **Mocking**: Mock publishers and external dependencies for isolated testing
- **Middleware Testing**: Test middlewares both in isolation and integrated with subscribers
- **Integration Tests**: Use the Pub/Sub emulator for end-to-end testing
- **Best Practices**: Use fixtures, clear state between tests, and test both success and failure paths
- **CI/CD**: Set up automated testing with proper emulator configuration

With these testing strategies, you can build confidence in your FastPubSub applications and catch issues before they reach production!
