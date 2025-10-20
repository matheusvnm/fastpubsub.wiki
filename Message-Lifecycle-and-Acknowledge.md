## How the Message Lifecycle Works on FastPubSub

In FastPubSub, every message goes through a well-defined, robust lifecycle from the moment it's received until it's acknowledged. This process is designed to be automatic and safe, with clear points for you to hook in your logic. The message journey follows the path described below:

1. **Polling and Fetching:** The broker's background task continuously polls the Google Pub/Sub subscription in an loop, fetching a batch of messages.
2. **Deserialization:** Each raw message received from Google is deserialized into a FastPubSub `Message` object. This provides a clean, Pythonic interface for you to access its data, attributes, and other metadata.
3. **Entering the Middleware Chain:** The Message object is then passed into a chain of middlewares. Each middleware can inspect or modify the message before passing it to the next one. We will talk more about those in the [Middlewares and Hierarchy Page](https://github.com/matheusvnm/fastpubsub/wiki/Middlewares-and-Hierarchy).
4. **Executing the Handler:** After passing through all middlewares, the message finally reaches your decorated handler function (e.g., `@broker.subscriber(...)`). This is where your core business logic is executed.

5. **Acknowledgment (The Final Step):** The outcome of your handler determines the fate of the message:
    - **On Success**: If your handler function completes without raising an exception, the broker automatically sends an `ack()` back to Google Pub/Sub. The message is considered successfully processed and is permanently removed from the subscription.
    - **On Failure**: If your handler raises an exception, the broker catches it and determines whether to `ack()` or `nack()` the message based on the exception type. This is explained in detail below.


```mermaid
sequenceDiagram
    participant Google Pub/Sub

    Broker->>Google Pub/Sub: Polls a batch of messages
    Broker->>Broker: Deserializes to `Message` object
    loop For each message
        Broker->>Middleware: Message enters the chain
        Middleware->>Middleware: Passes through each middleware
        Middleware->>Handler: Executes your handler function
        alt Handler Succeeds
            Handler-->>Broker: Returns successfully
            Broker-->>Google Pub/Sub: ack()
        else Handler Fails
            Handler-->>Broker: Raises an exception
            Broker-->>Google Pub/Sub: nack() or ack() (based on exception type)
        end
    end

```


## How FastPubSub deals with errors

1--Specialized Drop error.
1.1--Usado para fazer o drop da mensagem forçado
2--Specialized Retry error.
3--Unhandled exceptions.


## Future Development

1. Adição de Exception Handlers parecidos com FastAPI
2. Adição de politicas de acknowledge (Ao chegar a mensagem, ao finalizar a mensagem)
3. Exception Policies for Serialization Errors (Se falhar a serialização ack ou nack ou direto para dlq). Será feito quando tivermos serialização da mensagem recebida via pydantic com annotations.


## Recap