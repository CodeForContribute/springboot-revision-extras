# 10 — Spring Kafka: producer, consumer, error handling

## The why
Async, durable, replayable messaging. Decouple producer from consumer in time
and failure mode. Common Spring Boot use cases:
- Event sourcing / event-driven architecture
- Log/audit pipelines
- Cache invalidation across services
- Async task processing without losing messages on consumer crash

## Concepts (just enough)
- **Topic** — named channel of events.
- **Partition** — topic is split into N partitions for parallelism. Order is guaranteed **per partition**, not across.
- **Producer** — writes records to a topic.
- **Consumer** — reads records from one or more partitions.
- **Consumer group** — set of consumers sharing the work; each partition assigned to exactly one consumer in the group.
- **Offset** — consumer's position in a partition.

## Setup
```xml
<dependency>
  <groupId>org.springframework.kafka</groupId>
  <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
      retries: 3
    consumer:
      group-id: order-service
      auto-offset-reset: earliest         # or latest
      enable-auto-commit: false
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.events"
    listener:
      ack-mode: manual
```

## Producer
```java
@Service
public class OrderEventPublisher {
    private final KafkaTemplate<String, OrderEvent> kafka;

    public OrderEventPublisher(KafkaTemplate<String, OrderEvent> kafka) { this.kafka = kafka; }

    public void publish(OrderEvent event) {
        // key = order id (consistent partitioning by order)
        kafka.send("orders", event.orderId(), event);
    }

    // With async callback
    public void publishWithAck(OrderEvent event) {
        kafka.send("orders", event.orderId(), event)
             .whenComplete((result, ex) -> {
                 if (ex != null) log.error("send failed", ex);
                 else log.info("offset {}", result.getRecordMetadata().offset());
             });
    }
}
```

## Consumer
```java
@Service
public class OrderEventConsumer {

    @KafkaListener(topics = "orders", groupId = "order-service")
    public void onMessage(@Payload OrderEvent event,
                          @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                          @Header(KafkaHeaders.OFFSET) long offset,
                          Acknowledgment ack) {
        try {
            log.info("got event {} from p={} off={}", event, partition, offset);
            // process
            ack.acknowledge();                    // manual commit only after success
        } catch (Exception e) {
            log.error("processing failed", e);
            // do not ack → message will be redelivered
            throw e;
        }
    }
}
```

## Topics — auto-create or pre-declare
```java
@Configuration
public class KafkaTopics {
    @Bean NewTopic orders() {
        return TopicBuilder.name("orders").partitions(6).replicas(3).build();
    }
}
```

## Error handling

### Default — DefaultErrorHandler
- Retries N times (default 10), then logs.
- Configure a `DefaultErrorHandler` bean to override.

### Dead-letter topic (DLT)
Failed messages get sent to `<topic>.DLT`:
```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> tpl) {
    return new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(tpl),
        new FixedBackOff(1_000L, 3));            // retry 3x with 1s backoff
}
```

### `@RetryableTopic` (Spring Kafka 2.7+)
Declarative retry with backoff and DLT:
```java
@RetryableTopic(attempts = "3", backoff = @Backoff(delay = 2000), include = TransientException.class)
@KafkaListener(topics = "orders")
public void onMessage(OrderEvent e) { ... }
```
Spring auto-creates `orders-retry-0`, `orders-retry-1`, `orders-dlt`.

## Common patterns
- **Idempotent consumers** — same event delivered ≥ once; design handlers to be safe to repeat (use event id as dedup key in DB).
- **Manual offsets** — only ack after side effect succeeded (`enable-auto-commit=false`).
- **Transactional producer** — use `KafkaTransactionManager` to enable exactly-once-style semantics.

## Choosing keys
Same key → same partition → ordered processing for that key.
- Want order per `customerId`? Key by `customerId`.
- No ordering needed? Use null key for round-robin partitioning.

## Gotchas Shrayansh-style
- Kafka guarantees order **per partition**, not per topic. Plan partitions accordingly.
- `auto-offset-reset=earliest` replays from the beginning on first start; `latest` ignores history.
- A consumer that's slower than its partition's incoming rate **lags forever**; monitor with `kafka-consumer-groups.sh`.
- Don't use Kafka as a database — use it as a log; persist what you need elsewhere.
- Common interview Q: "Why partitions?" → parallelism + ordering guarantees.
- "What's a consumer group?" → load-balancing unit; each message goes to one consumer per group.
