# 03 — Inter-service calls: Feign, WebClient, RestTemplate

## The 3 client styles in modern Spring
| Client | Style | When to use |
|--------|-------|-------------|
| **RestTemplate** | Synchronous, blocking | Legacy, simple sync calls; in maintenance mode |
| **WebClient** | Reactive, non-blocking; can also be used blocking | New code, especially high-throughput / reactive stacks |
| **Feign** (OpenFeign) | Declarative — define an interface | When you want clean, type-safe HTTP clients with minimal code |

## Feign — the declarative one
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```
Enable:
```java
@SpringBootApplication
@EnableFeignClients
public class App {}
```
Define a client interface:
```java
@FeignClient(name = "user-service", path = "/users")
public interface UserClient {

    @GetMapping("/{id}")
    UserDto get(@PathVariable("id") Long id);

    @PostMapping
    UserDto create(@RequestBody UserDto dto);

    @GetMapping
    List<UserDto> search(@RequestParam(value = "role", required = false) String role);
}
```
Inject and call:
```java
@Service
public class OrderService {
    private final UserClient users;
    public OrderService(UserClient users) { this.users = users; }

    public Order build(Long userId) {
        UserDto u = users.get(userId);     // becomes HTTP GET /users/{id}
        return new Order(u);
    }
}
```

### With Eureka
`name = "user-service"` is the **service name** in Eureka. No URL needed.
Without Eureka, set `url = "https://api.foo.com"`.

### Feign features
- Per-client logging (`feign.client.config.user-service.loggerLevel=BASIC`).
- Custom **error decoder** to map HTTP errors to typed exceptions.
- Built-in integration with Resilience4j (circuit breaker, retry — see topic 4).
- Request interceptors (`RequestInterceptor`) to add headers globally (e.g., auth token).

## WebClient — the reactive client
```java
@Bean
WebClient userClient(WebClient.Builder builder) {
    return builder.baseUrl("http://user-service").build();
}
```
```java
public Mono<UserDto> get(Long id) {
    return webClient.get()
        .uri("/users/{id}", id)
        .retrieve()
        .onStatus(HttpStatusCode::is4xxClientError, r -> Mono.error(new NotFound()))
        .bodyToMono(UserDto.class);
}
```
Block when needed in non-reactive code (avoid in WebFlux):
```java
UserDto u = webClient.get().uri("/users/{id}", 1).retrieve().bodyToMono(UserDto.class).block();
```

### Why WebClient over RestTemplate
- Non-blocking → better throughput on shared thread pool.
- Streaming support.
- Spring's recommended client going forward.

### `@LoadBalanced` for service discovery
```java
@Bean @LoadBalanced
WebClient.Builder loadBalanced() { return WebClient.builder(); }
```
Then `http://user-service/...` resolves via Eureka.

## RestTemplate — still everywhere
```java
@Bean
RestTemplate rest(RestTemplateBuilder b) { return b.build(); }
```
```java
UserDto u = rest.getForObject("http://user-service/users/{id}", UserDto.class, 1);
ResponseEntity<UserDto> resp = rest.exchange("/users/{id}", HttpMethod.GET, null, UserDto.class, 1);
```
- Blocking, but simple.
- Spring 6 marks it as **maintenance mode** — no new features. New code: prefer WebClient or RestClient.

## RestClient (Spring 6.1+)
A new synchronous client with a fluent API similar to WebClient:
```java
@Bean
RestClient userClient() { return RestClient.builder().baseUrl("http://user-service").build(); }
```
```java
UserDto u = client.get().uri("/users/{id}", 1).retrieve().body(UserDto.class);
```
This is what Spring recommends to **replace RestTemplate** in non-reactive code.

## Headers, auth, retries — common patterns

### Add an Authorization header globally (Feign)
```java
@Bean
public RequestInterceptor authInterceptor() {
    return template -> template.header("Authorization", "Bearer " + currentToken());
}
```

### Per-call header
```java
@GetMapping("/users/{id}")
UserDto get(@PathVariable Long id, @RequestHeader("X-Tenant") String tenant);
```

### Timeout
```properties
spring.cloud.openfeign.client.config.default.connect-timeout=2000
spring.cloud.openfeign.client.config.default.read-timeout=5000
```

## Gotchas
- Feign + Spring MVC annotations work, but Spring Cloud has its own contract — **don't reuse your controller interfaces** as Feign clients (subtle differences in `@RequestMapping` parsing).
- WebClient blocking inside a reactive flow defeats the purpose; use it async.
- RestTemplate's `getForObject` returns `null` on 404 in some cases — prefer `exchange`.
- All three clients respect the load-balanced URL pattern (`http://service-name/...`) only when set up with Eureka + the right LoadBalancer config.
