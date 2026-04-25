# 04 — Resilience4j: Circuit Breaker / Retry / Rate Limiter / Bulkhead

## Why fault tolerance?
Microservices fail. A slow downstream service can cascade failures upstream
(thread starvation, queue buildup, OOM). Resilience patterns bound the blast radius.

Hystrix is dead — **Resilience4j** is the modern replacement.

## Setup
```xml
<dependency>
  <groupId>io.github.resilience4j</groupId>
  <artifactId>resilience4j-spring-boot3</artifactId>
  <version>2.2.0</version>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-aop</artifactId>     <!-- annotations need AOP -->
</dependency>
```

## 1. Circuit Breaker
Tracks recent failure rate. When it crosses a threshold → **opens** the circuit
→ fast-fails (no downstream call). After a wait time → **half-open** → tries
a few calls → closes again if they succeed.

```
       fail rate ≥ threshold       wait period elapsed
CLOSED ─────────────────────► OPEN ──────────────────► HALF-OPEN
   ▲                                                       │
   │                  successful trial calls               │
   └───────────────────────────────────────────────────────┘
```

### Annotation
```java
@Service
public class UserClient {

    @CircuitBreaker(name = "userService", fallbackMethod = "getFallback")
    public UserDto get(Long id) {
        return restTemplate.getForObject("http://user-service/users/" + id, UserDto.class);
    }

    private UserDto getFallback(Long id, Throwable t) {
        return new UserDto(id, "fallback", null);    // safe default
    }
}
```

### Config
```yaml
resilience4j:
  circuitbreaker:
    instances:
      userService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50          # %
        waitDurationInOpenState: 5s
        permittedNumberOfCallsInHalfOpenState: 2
        automaticTransitionFromOpenToHalfOpenEnabled: true
```

## 2. Retry
Auto-retry transient failures (timeouts, 5xx).

```java
@Retry(name = "userService", fallbackMethod = "getFallback")
public UserDto get(Long id) { ... }
```
```yaml
resilience4j:
  retry:
    instances:
      userService:
        maxAttempts: 3
        waitDuration: 200ms
        retryExceptions:
          - org.springframework.web.client.HttpServerErrorException
        ignoreExceptions:
          - com.example.NotFoundException
```

> **Always combine retry with circuit breaker** — naked retry can hammer a struggling service.

## 3. Rate Limiter
Limits the rate at which a method can be called.

```java
@RateLimiter(name = "userService", fallbackMethod = "throttled")
public UserDto get(Long id) { ... }
```
```yaml
resilience4j:
  ratelimiter:
    instances:
      userService:
        limitForPeriod: 100             # 100 calls
        limitRefreshPeriod: 1s          # per second
        timeoutDuration: 0              # how long to wait for a permit
```

## 4. Bulkhead
Isolates resource usage — prevents one slow service from exhausting the
caller's threads.

Two implementations:
- **Semaphore bulkhead** — caps concurrent calls.
- **Thread-pool bulkhead** — runs calls on a dedicated pool.

```java
@Bulkhead(name = "userService", type = Bulkhead.Type.SEMAPHORE)
public UserDto get(Long id) { ... }
```
```yaml
resilience4j:
  bulkhead:
    instances:
      userService:
        maxConcurrentCalls: 20
        maxWaitDuration: 100ms
```

## 5. TimeLimiter (bonus)
Cancels calls that exceed a deadline. Works with `CompletableFuture` /
reactive return types.

```java
@TimeLimiter(name = "userService")
@CircuitBreaker(name = "userService")
public CompletableFuture<UserDto> get(Long id) { ... }
```

## Combining annotations (the order matters!)
Inside-out: `Retry` → `CircuitBreaker` → `Bulkhead` → `RateLimiter` → method.

```java
@RateLimiter(name = "us")
@Bulkhead(name = "us")
@CircuitBreaker(name = "us", fallbackMethod = "fb")
@Retry(name = "us")
public UserDto get(Long id) { ... }
```

This means: rate limiter first → bulkhead → circuit breaker (fast-fail if open) → retry the call → fallback if all fails.

## Actuator integration
```properties
management.endpoints.web.exposure.include=health,circuitbreakers,retries,ratelimiters,bulkheads
```

`/actuator/circuitbreakers` shows state (CLOSED/OPEN/HALF_OPEN), failure rate, etc.

## Gotchas
- `@CircuitBreaker` etc. are AOP-based → only work on **public methods of Spring beans**, no self-invocation.
- Fallback method must have **identical signature plus a `Throwable` parameter**.
- A long-running call inside a thread-pool bulkhead is still long-running — use `@TimeLimiter` for hard deadlines.
- Don't mix Hystrix and Resilience4j configs in the same project.
- Common interview Q: "What's the difference between retry and circuit breaker?" — Retry repeats; CB stops calling entirely once threshold hit.
