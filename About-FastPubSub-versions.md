# FastPubSub Versions

The idea of FastPubSub framework is to allow the developers to push its systems to production as fast as possible. That is why it has several embedded features. On the other hand, this project also has a fast pace when it comes to new features. That is why, we try to keep the test coverage as high as possible (>90% is the goal). 


New features are added frequently, bugs are fixed regularly, and the code is still continuously improving.
That's why the current versions are still `0.x.x`, this reflects that each version could potentially have breaking changes. Just like FastAPI, FastPubSub follows the [Semantic Versioning](https://semver.org/) conventions.

You can (and should) create production application with FastPubSub considering its latest version. However, make sure to pay some extra attentions when it comes to the topics we describe below.


### Pin your FastPubSub version

The first thing you should do is to "pin" the version of FastPubSub you are using to the specific latest version that you know works correctly for your application. For example, let's say you are using version 0.4.0 in your app. You could statically pin the library version or use a safe range, so that you can get bug fixes and safety improvements.

```shell
# Static pin: Your project only accepts this exact version of the library.
fastpubsub==0.4.0

# Range pin: You project can use the versions 0.4.0 or above, but less than 0.5.0. 
fastpubsub>=0.4.0,<0.5.0 
# This will avoid breaking changes but will get all patches and fixes (e.g., 0.4.1, 0.4.2).
```

If you use any other tool to manage your installations, like `uv`, `poetry`, `pipenv`, or others, they all have a way that you can use to define specific versions for your packages. 

As we mentioned, following the Semantic Versioning conventions means that any version below `1.0.0` could potentially add breaking changes. Hence, while the framework is on version `0.x.x`, any minor change can add/change features that will break the public contracts. That is why you should pin you application as close to the version you are currently using as possible (e.g., `fastpubsub>=0.3.0,<0.4.0`). 


### Upgrading FastPubSub: Always test your code

We guess it is not needed to say how important it is to have a suite of automated unit and integration tests for your project, right? Well, this is especially important when it comes to upgrading the version of libraries. 

By having tests, you can safely upgrade the `fastpubsub` version to a more recent one, and make sure that all your code is working correctly by running your tests. If everything works smoothly then you can pin `fastpubsub` dependency version to a more recent one.

---

## Documentation Code Conventions

To maintain consistency across all FastPubSub documentation and examples, we follow these naming conventions:

### Standard Placeholders

- **Project ID:** `"your-project-id"` (for production examples)
- **Emulator Project ID:** `"fastpubsub-local"` (for local development/emulator examples)
- **Topic Names:** Use hyphen-case (e.g., `"user-events"`, `"order-created"`, `"payment-processed"`)
- **Subscription Names:** Follow the pattern `"{topic-name}-subscription"` (e.g., `"user-events-subscription"`)

### Standard Variable Names

- **Broker:** `broker`
- **App:** `app`
- **Message:** `message`
- **Publisher:** `{topic}_publisher` or simply `publisher` (e.g., `user_events_publisher`)

### Example

```python
from fastpubsub import FastPubSub, PubSubBroker, Message

# Standard naming
broker = PubSubBroker(project_id="your-project-id")
app = FastPubSub(broker)

@broker.subscriber(
    alias="user-handler",
    topic_name="user-events",
    subscription_name="user-events-subscription",
)
async def handle_message(message: Message):
    print(f"Processing message: {message.id}")
```

These conventions ensure that all code examples are clear, consistent, and easy to understand across the documentation.

