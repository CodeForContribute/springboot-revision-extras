# 05 — Spring Cloud Gateway

## What is an API Gateway?
A single entry point in front of all microservices. Handles cross-cutting
concerns so individual services don't have to:
- Routing (which service handles which path)
- Auth (verify JWT once, pass user info downstream)
- Rate limiting
- Request/response transformation
- Aggregation (compose multiple service calls into one response)
- Logging, metrics, tracing

```
          ┌──────────────────────┐
client → │  API Gateway          │ → user-service / order-service / payment-service
          └──────────────────────┘
```

## Why Spring Cloud Gateway over alternatives?
- Built on **WebFlux** (reactive) → high throughput per thread.
- Java/Spring native → full programmatic + property-based config.
- Replaces Zuul 1 (servlet, blocking, deprecated for Boot 3).

## Setup
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```
> ⚠ Don't add `spring-boot-starter-web` to a Gateway app — Gateway is reactive (WebFlux), and Spring MVC + WebFlux on the same classpath fails.

## Routing — property style
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-route
          uri: http://localhost:8081
          predicates:
            - Path=/users/**

        - id: order-route
          uri: lb://order-service          # uses Eureka
          predicates:
            - Path=/orders/**
          filters:
            - StripPrefix=0
            - AddRequestHeader=X-Source, gateway

        - id: legacy
          uri: http://legacy:8082
          predicates:
            - Path=/legacy/**
          filters:
            - RewritePath=/legacy/(?<segment>.*), /api/v1/${segment}
```

## Routing — Java style (more control)
```java
@Bean
RouteLocator routes(RouteLocatorBuilder b) {
    return b.routes()
        .route("users", r -> r.path("/users/**")
                              .uri("lb://user-service"))
        .route("orders", r -> r.path("/orders/**")
                               .filters(f -> f.addRequestHeader("X-Source", "gw"))
                               .uri("lb://order-service"))
        .build();
}
```

## Predicates (when does this route match?)
Built-in: `Path`, `Method`, `Header`, `Query`, `Host`, `Cookie`, `RemoteAddr`, `After`, `Before`, `Between`, `Weight`.

```yaml
predicates:
  - Path=/api/**
  - Method=GET,POST
  - Header=X-Tenant, demo
  - Query=role, admin
```

## Filters (modify request/response)
Built-in: `AddRequestHeader`, `AddResponseHeader`, `RemoveRequestHeader`, `RewritePath`, `StripPrefix`, `Retry`, `RequestRateLimiter`, `CircuitBreaker`, `SetStatus`, etc.

```yaml
filters:
  - AddRequestHeader=X-Trace, ${random.uuid}
  - StripPrefix=1                    # /api/users → /users
  - CircuitBreaker=name=fallbackCmd, fallbackUri=forward:/fallback
```

## Custom global filter
```java
@Component
public class AuthGlobalFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getHeaders().getFirst("Authorization");
        if (token == null) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        return chain.filter(exchange);
    }
    @Override public int getOrder() { return -1; }
}
```

## Combining with Eureka
```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true              # auto-create a route per registered service
          lower-case-service-id: true
```

`http://gateway/user-service/users/1` → forwards to `user-service`.

## Built-in rate limiter (Redis-backed)
```yaml
filters:
  - name: RequestRateLimiter
    args:
      redis-rate-limiter.replenishRate: 10
      redis-rate-limiter.burstCapacity: 20
```
Needs Redis on classpath.

## Gotchas
- Don't mix `spring-boot-starter-web` (servlet) with Gateway (reactive) — it crashes at startup.
- `StripPrefix=N` strips N path segments — easy to misconfigure (off-by-one).
- Auth in the gateway: extract user from JWT once, forward as `X-User-Id` header → downstream services trust the gateway.
- Be careful with **request body buffering** (gateway is streaming) — to read the body in a filter, you must wrap the request.
- Common interview Q: "What's the difference between an API gateway and a load balancer?" — Gateway is L7 (path/header-aware), can transform; LB is usually L4 routing.
