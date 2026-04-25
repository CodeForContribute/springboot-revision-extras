# Spring Boot Revision — Extras

The 10 highest-ROI Spring Boot interview topics that aren't in Shrayansh
Jain's *Spring Boot from Basics to Advanced* playlist. Companion to
[springboot-revision](https://github.com/CodeForContribute/springboot-revision).

Each topic has a `NOTES.md` with concepts, code samples, and gotchas.

## Topic index

### Testing (the universal gap)
1. [Testing slices — `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, MockMvc, Testcontainers](src/main/java/extras/_01_testing/NOTES.md)

### Microservices fundamentals (most-asked at SDE-2+)
2. [Service Discovery — Spring Cloud Eureka](src/main/java/extras/_02_eureka/NOTES.md)
3. [Inter-service calls — Feign / WebClient / RestTemplate](src/main/java/extras/_03_clients/NOTES.md)
4. [Resilience4j — Circuit Breaker / Retry / Rate Limiter / Bulkhead](src/main/java/extras/_04_resilience4j/NOTES.md)
5. [Spring Cloud Gateway — API Gateway pattern](src/main/java/extras/_05_gateway/NOTES.md)
6. [Distributed tracing — Micrometer Tracing + Zipkin + MDC correlation IDs](src/main/java/extras/_06_tracing/NOTES.md)

### Persistence operations
7. [Database migrations — Flyway (vs Liquibase)](src/main/java/extras/_07_flyway/NOTES.md)

### Performance & caching
8. [Caching — `@Cacheable` + Redis](src/main/java/extras/_08_caching/NOTES.md)

### API tooling
9. [OpenAPI / Swagger — springdoc-openapi](src/main/java/extras/_09_openapi/NOTES.md)

### Event-driven
10. [Spring Kafka — producer, consumer, error handling](src/main/java/extras/_10_kafka/NOTES.md)

## How to use

```bash
# Read notes for a topic
cat src/main/java/extras/_04_resilience4j/NOTES.md

# Compile (requires Maven + internet first run)
mvn compile
```

The `pom.xml` already includes every dependency referenced in the notes —
Spring Cloud (Eureka, OpenFeign, Gateway), Resilience4j, Micrometer Tracing,
Flyway, Spring Data Redis, springdoc-openapi, Spring Kafka, Testcontainers.
Code blocks in any NOTES.md can be pasted into a `@SpringBootApplication`
to experiment.
