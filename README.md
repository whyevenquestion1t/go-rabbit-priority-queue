you'll need to run rabbitMQ on localhost:5672

```bash
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management
```

To run the sender:

```bash
go run send.go
```

To run the receiver:

```bash
go run receive.go
```