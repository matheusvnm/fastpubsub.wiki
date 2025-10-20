## How the Message Lifecycle Works on FastPubSub

1--The message is fetched from the broker
2--The message is deserialized to a BaseModel (Message class)
3--The message is wrapped in a coroutine task
4--The message is sent through the middlewares (explained in a another page).
5--The chain of middlewares are executed till it reaches the handler
6--The handler successfully executes the message and it its acked

## How FastPubSub deals with errors

1--Specialized Drop error.
1.1--Usado para fazer o drop da mensagem forçado
2--Specialized Retry error.
3--Unhandled exceptions.


## Future Development

1. Especialized Exception Handlers. 
2. 


## Recap