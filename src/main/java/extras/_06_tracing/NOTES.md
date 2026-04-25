# 06 — Distributed tracing: Micrometer Tracing + Zipkin + MDC

## The problem
A single user request fans out to many services. When something is slow or
fails, log files in five different services don't tell you the same story.

**Distributed tracing** assigns IDs to each request and propagates them
across services so you can reconstruct the full flow.

## The vocabulary
- **Trace** — the whole journey of one request (one trace ID).
- **Span** — a unit of work inside a trace (e.g., one service's processing).
- **Trace ID** — UUID/16-hex-char ID that identifies the whole trace.
- **Span ID** — identifies one segment.
- **Parent Span ID** — links a child span to its parent.
- **Baggage** — additional key-value pairs propagated with the trace (user id, tenant).

## The standard
**OpenTelemetry (OTel)** — the cross-language standard. Spring's tracing built
on **Micrometer Tracing** which can publish to OTel-compatible backends:
Zipkin, Jaeger, Tempo, Datadog, etc.

> Spring Cloud Sleuth (the old name) is now **Micrometer Tracing** in Spring Boot 3.

## Setup
```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
  <groupId>io.zipkin.reporter2</groupId>
  <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```properties
management.tracing.sampling.probability=1.0          # 100% (use 0.1 in prod)
management.zipkin.tracing.endpoint=http://localhost:9411/api/v2/spans
```

Run Zipkin locally:
```bash
docker run -d -p 9411:9411 openzipkin/zipkin
```

## What you get for free
- Trace IDs auto-added to incoming HTTP requests.
- IDs propagated via `traceparent` / `b3` headers on outgoing calls (RestTemplate, WebClient, Feign).
- IDs inserted into the SLF4J **MDC** → log lines look like:
  ```
  2026-04-25 10:00:00.123  [order-service,a3b2c1d4...,spanf12...] INFO  ...
  ```

## Custom span
```java
@Service
public class CheckoutService {

    private final Tracer tracer;
    public CheckoutService(Tracer tracer) { this.tracer = tracer; }

    public void process(Order o) {
        Span span = tracer.nextSpan().name("checkout").start();
        try (var ignored = tracer.withSpan(span)) {
            span.tag("order.id", o.getId().toString());
            // do work
        } catch (Exception e) {
            span.error(e); throw e;
        } finally {
            span.end();
        }
    }
}
```

## Reading IDs in code
```java
@Autowired Tracer tracer;
String traceId = tracer.currentSpan() != null
        ? tracer.currentSpan().context().traceId() : null;
```

## MDC correlation IDs (the basic-but-common interview Q)
Even without distributed tracing, you should put a correlation id in **MDC**
so every log line for a request can be grepped together.

```java
@Component
public class CorrelationIdFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        String cid = ((HttpServletRequest) req).getHeader("X-Correlation-Id");
        if (cid == null) cid = UUID.randomUUID().toString();
        MDC.put("correlationId", cid);
        ((HttpServletResponse) res).setHeader("X-Correlation-Id", cid);
        try { chain.doFilter(req, res); } finally { MDC.clear(); }
    }
}
```

```xml
<!-- logback.xml -->
<pattern>%d{HH:mm:ss.SSS} [%thread] [%X{correlationId}] %-5level %logger - %msg%n</pattern>
```

## Sampling
`management.tracing.sampling.probability` — what fraction of traces to record.
- `1.0` for dev (everything).
- `0.1`–`0.01` in prod (cost / signal balance).

## What spans get auto-instrumented
- Incoming HTTP (Spring MVC, WebFlux).
- Outgoing HTTP (RestTemplate, WebClient, Feign).
- JDBC (with extra dep — `datasource-micrometer-spring-boot`).
- Kafka (Spring Kafka).
- Scheduled tasks.

## Gotchas
- New thread = new context. `@Async` etc. need a `TaskDecorator` to copy MDC; Micrometer's `ContextSnapshot` API helps.
- Don't log entire request bodies — sensitive data leaks into traces.
- Sampling should be deterministic (head-based) so you don't cut a trace in half across services.
- Don't put PII in span tags — the trace store is often less hardened than your DB.
